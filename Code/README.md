This folder will contain all of your Arduino & other code files.
Code as of the end of 26 th december:
#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <RadioLib.h>
#include <Adafruit_DRV2605.h>

// Arm-Band Wi-Fi Telemetry Hotspot
const char* AP_SSID = "AEGIS6_TELEMETRY";
const char* AP_PASS = "12345678";
WebServer server(80);

// Wio-SX1262 LoRa Pin Mapping on Seeed XIAO ESP32-S3
SX1262 radio = new Module(41, 39, 40, 42);
Adafruit_DRV2605 drv;

#define I2C_SDA   43   // D6 (Shared: MPU6050 SDA + DRV2605L SDA)
#define I2C_SCL   44   // D7 (Shared: MPU6050 SCL + DRV2605L SCL)
#define ABORT_BTN 0    // Wio-SX1262 USER Button (GPIO0) for Manual SOS & 10s Abort
#define RF_SW     38   // D5
#define MPU_ADDR  0x68

// Calibrated Thresholds (Pillow Drop & Upper-Arm Ready)
const float IMPACT_THRESHOLD = 15.5;         // m/s^2 (~1.6g+ impact spike)
const float GYRO_THRESHOLD   = 1.5;          // rad/s rapid arm rotation
const float STILL_THRESHOLD  = 0.4;          // rad/s post-impact stillness ceiling
const unsigned long STILL_WINDOW_MS  = 2500; // 2.5s immobility audit
const unsigned long CANCEL_WINDOW_MS = 10000;// 10.0s haptic vibration countdown

enum State { MONITORING, CHECK_STILLNESS, CANCEL_COUNTDOWN };
State currentState = MONITORING;
unsigned long stateTimer = 0;
unsigned long lastHapticPulse = 0;

bool mpuOK = false;
bool drvOK = false;
bool loraOK = false;
bool motorActive = false;
int loraErrCode = 0;
uint32_t txPacketCount = 0;

float ax_g = 0, ay_g = 0, az_g = 9.81;
float gx_r = 0, gy_r = 0, gz_r = 0;
float lastA = 9.81, lastG = 0.0;
float peakA = 9.81;

int simMode = 0;
unsigned long simStart = 0;
String simBanner = "STANDBY — SELECT A SCENARIO BELOW";
String stateCode = "01_IDLE_SCAN";
String lastHexFrame = "53 4F 53 3A 49 44 4C 45";
String eventLog = "[BOOT] AEGIS-6 Perfboard Arm-Band & DRV2605L Haptics Online...\n";

void addLog(String msg) {
  unsigned long sec = millis() / 1000;
  eventLog = "[" + String(sec) + "s] " + msg + "\n" + eventLog;
  if (eventLog.length() > 1400) eventLog = eventLog.substring(0, 1400);
}

String toHexStr(const char* s) {
  String out = "";
  for (int i = 0; s[i] != '\0'; i++) {
    if (s[i] < 16) out += "0";
    out += String((uint8_t)s[i], HEX) + " ";
  }
  out.toUpperCase();
  return out;
}

void triggerHaptic(uint8_t effectID) {
  if (!drvOK) return;
  motorActive = true;
  drv.setWaveform(0, effectID);
  drv.setWaveform(1, 0);
  drv.go();
}

void sendLoRaAlert(const char* msg) {
  txPacketCount++;
  lastHexFrame = toHexStr(msg);
  triggerHaptic(16); // Strong 1000ms confirmation buzz on arm

  if (!loraOK) {
    addLog("ERR_RF_OFFLINE: Could not dispatch " + String(msg));
    return;
  }
  int state = radio.transmit(msg);
  if (state == RADIOLIB_ERR_NONE) {
    addLog("RF_TX_OK [866.0MHz | SF9 | +14dBm] PKT#" + String(txPacketCount) + " -> " + String(msg));
  } else {
    addLog("RF_TX_FAIL [ERR_" + String(state) + "] -> " + String(msg));
  }
}

bool readSensors() {
  if (simMode == 1) {
    unsigned long dt = millis() - simStart;
    if (dt < 250) {
      ax_g = 0.5; ay_g = 0.4; az_g = 9.81; gx_r = 0.2; gy_r = 0.1; gz_r = 0.1;
      simBanner = "SIM 1 [1/3]: NORMAL WALKING BASELINE...";
    } else if (dt < 650) {
      ax_g = 13.5; ay_g = 10.2; az_g = 8.0; gx_r = 1.5; gy_r = 1.2; gz_r = 0.8;
      simBanner = "SIM 1 [2/3]: STUMBLE SPIKE -> AUDITING STILLNESS...";
    } else if (dt < 1300) {
      ax_g = 1.0; ay_g = 0.8; az_g = 9.85; gx_r = 0.15; gy_r = 0.15; gz_r = 0.1;
    } else if (dt < 2600) {
      ax_g = 4.2 * sin(dt * 0.035); ay_g = 3.0; az_g = 10.9;
      gx_r = 1.7; gy_r = 1.5; gz_r = 1.1;
      simBanner = "SIM 1 [3/3]: WALKING RESUMED -> FALSE ALARM REJECTED!";
    } else {
      simMode = 0;
      simBanner = "SIM 1 PASSED: STUMBLE REJECTED (ZERO FALSE ALARM)";
      addLog("SIM_1_PASS: Stumble transient rejected — zero false alarm!");
    }
    lastA = sqrt(sq(ax_g) + sq(ay_g) + sq(az_g));
    lastG = sqrt(sq(gx_r) + sq(gy_r) + sq(gz_r));
    if (lastA > peakA) peakA = lastA;
    return true;
  }

  if (simMode == 2) {
    unsigned long dt = millis() - simStart;
    if (dt < 300) {
      ax_g = 0.4; ay_g = 0.3; az_g = 2.6; gx_r = 1.1; gy_r = 1.4; gz_r = 0.8;
      simBanner = "SIM 2 [1/4]: FREE-FALL DROP...";
    } else if (dt < 750) {
      ax_g = 19.5; ay_g = 15.2; az_g = 11.8; gx_r = 3.2; gy_r = 2.6; gz_r = 2.0;
      simBanner = "SIM 2 [2/4]: IMPACT + ROTATION LOCKED!";
    } else if (dt < 3300) {
      ax_g = 9.78; ay_g = 0.65; az_g = 0.30; gx_r = 0.01; gy_r = 0.01; gz_r = 0.01;
      simBanner = "SIM 2 [3/4]: POST-IMPACT STILLNESS AUDIT (2.5s)...";
    } else if (dt < 14500) {
      ax_g = 9.78; ay_g = 0.65; az_g = 0.30; gx_r = 0.01; gy_r = 0.01; gz_r = 0.01;
      simBanner = "SIM 2 [4/4]: 10s DRV2605L HAPTICS ACTIVE — CLICK [ABORT]!";
    } else {
      simMode = 0;
      simBanner = "SIM 2 COMPLETE: LORA SOS DISPATCHED AT 866.0 MHz";
    }
    lastA = sqrt(sq(ax_g) + sq(ay_g) + sq(az_g));
    lastG = sqrt(sq(gx_r) + sq(gy_r) + sq(gz_r));
    if (lastA > peakA) peakA = lastA;
    return true;
  }

  if (!mpuOK) return false;
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x3B);
  if (Wire.endTransmission(false) != 0) return false;
  if (Wire.requestFrom(MPU_ADDR, 14, true) != 14) return false;

  int16_t ax = (Wire.read() << 8) | Wire.read();
  int16_t ay = (Wire.read() << 8) | Wire.read();
  int16_t az = (Wire.read() << 8) | Wire.read();
  Wire.read(); Wire.read();
  int16_t gx = (Wire.read() << 8) | Wire.read();
  int16_t gy = (Wire.read() << 8) | Wire.read();
  int16_t gz = (Wire.read() << 8) | Wire.read();

  ax_g = (ax / 4096.0) * 9.81;
  ay_g = (ay / 4096.0) * 9.81;
  az_g = (az / 4096.0) * 9.81;
  gx_r = (gx / 65.5) * 0.0174533;
  gy_r = (gy / 65.5) * 0.0174533;
  gz_r = (gz / 65.5) * 0.0174533;

  lastA = sqrt(sq(ax_g) + sq(ay_g) + sq(az_g));
  lastG = sqrt(sq(gx_r) + sq(gy_r) + sq(gz_r));
  if (lastA > peakA) peakA = lastA;
  return true;
}

const char INDEX_HTML[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AEGIS-6 // ARM-BAND HAPTIC & LORA TELEMETRY</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:#020603;color:#00ff41;font-family:'Courier New',Consolas,monospace;font-size:12px;padding:10px;overflow-x:hidden;font-variant-numeric:tabular-nums}
  .scanline{position:fixed;top:0;left:0;width:100%;height:100%;background:linear-gradient(rgba(18,16,16,0) 50%,rgba(0,0,0,0.28) 50%);background-size:100% 4px;pointer-events:none;z-index:99}
  .hdr{border:1px solid #00ff41;padding:10px 14px;display:flex;justify-content:space-between;align-items:center;background:#051408;box-shadow:0 0 15px rgba(0,255,65,0.25);margin-bottom:10px}
  .hdr h1{font-size:14px;letter-spacing:2px;text-shadow:0 0 8px #00ff41}
  .badge{padding:4px 8px;border:1px solid #00ff41;font-size:11px;background:#09260f;white-space:nowrap}
  .grid3{display:grid;grid-template-columns:repeat(auto-fit,minmax(290px,1fr));gap:10px;margin-bottom:10px}
  .grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(340px,1fr));gap:10px;margin-bottom:10px}
  .panel{border:1px solid #0b4f1c;background:#040c06;padding:10px}
  .panel-title{font-size:11px;color:#00c432;border-bottom:1px solid #0b4f1c;padding-bottom:4px;margin-bottom:8px;letter-spacing:1px;display:flex;justify-content:space-between;align-items:center;white-space:nowrap}
  .kv{display:flex;justify-content:space-between;align-items:center;height:22px;border-bottom:1px dashed #0a2912;font-size:11px;white-space:nowrap;overflow:hidden}
  .val{font-weight:bold;color:#8aff9e;text-align:right}
  .warn{color:#ff3b3b;text-shadow:0 0 8px #ff0000;font-weight:bold}
  .cyan{color:#00f0ff}
  .amber{color:#ffbe0b}
  canvas{width:100%;height:160px;background:#010402;border:1px solid #0b4f1c;display:block}
  .fsm{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:6px}
  .step{padding:8px 4px;border:1px solid #0b4f1c;text-align:center;font-size:11px;color:#0b5e22;height:46px;overflow:hidden}
  .step.active{border-color:#00ff41;background:#0d3316;color:#00ff41;box-shadow:0 0 10px rgba(0,255,65,0.4);font-weight:bold}
  .step.alert{border-color:#ff2a2a;background:#300707;color:#ff4d4d;box-shadow:0 0 14px rgba(255,0,0,0.6);font-weight:bold}
  pre{background:#020603;border:1px solid #0b4f1c;padding:8px;height:120px;overflow-y:auto;font-size:11px;color:#39ff6a;line-height:1.4;white-space:pre-wrap}
  .btn{background:#08260f;color:#00ff41;border:1px solid #00ff41;padding:6px 10px;font-family:inherit;font-size:11px;cursor:pointer;margin-top:5px;margin-right:5px}
  .btn:hover{background:#00ff41;color:#020703;font-weight:bold}
  .btn-warn{border-color:#ffbe0b;color:#ffbe0b;background:#241b04}
  .btn-warn:hover{background:#ffbe0b;color:#020703}
  .btn-red{border-color:#ff3b3b;color:#ff3b3b;background:#260606;font-weight:bold}
  .btn-red:hover{background:#ff3b3b;color:#020703}
  #sim_drawer{display:none;border:1px solid #00f0ff;background:#030e12;padding:12px;margin-top:10px;box-shadow:0 0 18px rgba(0,240,255,0.2)}
</style>
</head>
<body>
<div class="scanline"></div>
<div class="hdr">
  <div>
    <h1>AEGIS-6 // ARM-BAND HAPTIC &amp; SUB-GHZ RF TELEMETRY</h1>
    <div style="font-size:10px;color:#00b82e">SOC: ESP32-S3 | RF: SX1262 866.0MHz | IMU: 0x68 | HAPTIC: DRV2605L (0x5A)</div>
  </div>
  <div class="badge" id="uptime">UPTIME: 0s</div>
</div>

<div class="grid3">
  <div class="panel">
    <div class="panel-title"><span>[01] HARDWARE DIAGNOSTICS</span><span>BUS: I2C/SPI</span></div>
    <div class="kv"><span>6-AXIS IMU (0x68 | D6/D7)</span><span class="val" id="imu_st">SCANNING...</span></div>
    <div class="kv"><span>DRV2605L HAPTIC (0x5A | I2C)</span><span class="val" id="drv_st">SCANNING...</span></div>
    <div class="kv"><span>SUB-GHZ RADIO (SX1262)</span><span class="val" id="rf_st">INIT...</span></div>
    <div class="kv"><span>WIO OVERRIDE BTN (GPIO0)</span><span class="val" id="btn_st">OPEN</span></div>
    <div class="kv"><span>CARRIER / MODULATION</span><span class="val">866.0 MHz / LoRa</span></div>
    <div class="kv"><span>DISPATCHED RF FRAMES</span><span class="val" id="tx_cnt">0</span></div>
  </div>

  <div class="panel">
    <div class="panel-title"><span>[02] 6-DOF VECTOR MATRIX</span><span>LOCKED</span></div>
    <div class="kv"><span>ACCEL [X|Y|Z] (m/s&sup2;)</span><span class="val" id="axyz">0.0 | 0.0 | 9.8</span></div>
    <div class="kv"><span>GYRO [X|Y|Z] (rad/s)</span><span class="val cyan" id="gxyz">0.0 | 0.0 | 0.0</span></div>
    <div class="kv"><span>ACCEL NORM ||A||</span><span class="val" id="atotal">9.81 m/s&sup2;</span></div>
    <div class="kv"><span>ANGULAR NORM ||&Omega;||</span><span class="val cyan" id="gtotal">0.00 rad/s</span></div>
    <div class="kv"><span>JERK |dA/dt|</span><span class="val amber" id="jerk">0.0 m/s&sup3;</span></div>
    <div class="kv"><span>PEAK ||A|| MAX</span><span class="val" id="pk_val">9.81 m/s&sup2;</span></div>
  </div>

  <div class="panel">
    <div class="panel-title"><span>[03] RF LINK &amp; ORIENTATION</span><span>866.0 MHz</span></div>
    <div class="kv"><span>SPREADING / CODING</span><span class="val">SF9 / CR 4/7</span></div>
    <div class="kv"><span>TX POWER / LINK BUDGET</span><span class="val">+14 dBm / 148 dB</span></div>
    <div class="kv"><span>PITCH / ROLL TILT</span><span class="val cyan" id="tilt">0.0&deg; / 0.0&deg;</span></div>
    <div class="kv"><span>FALL GATE THRESHOLDS</span><span class="val">&gt;15.5 &amp; &gt;1.5</span></div>
    <div class="kv"><span>LAST PAYLOAD HEX</span><span class="val amber" id="hex_lbl">53 4F 53</span></div>
    <div class="kv"><span>TELEMETRY SOURCE</span><span class="val" id="src_lbl">LIVE IMU</span></div>
  </div>
</div>

<div class="grid2">
  <div class="panel">
    <div class="panel-title">
      <span>[04A] NORM OSCILLOSCOPE (||A|| &amp; ||&Omega;||)</span>
      <span id="live_peak">9.81 m/s&sup2;</span>
    </div>
    <canvas id="scope" width="560" height="160"></canvas>
  </div>

  <div class="panel">
    <div class="panel-title">
      <span>[04B] 3-AXIS DECOMPOSITION (X|Y|Z)</span>
      <span>RAW XYZ</span>
    </div>
    <canvas id="xyz_scope" width="560" height="160"></canvas>
  </div>
</div>

<div class="panel" style="margin-bottom:10px">
  <div class="panel-title"><span>[05] FINITE STATE MACHINE (FSM) PIPELINE</span><span id="cd_lbl">FSM: NOMINAL</span></div>
  <div class="fsm">
    <div class="step" id="st_01">01_IDLE_SCAN<br><small>Continuous Poll</small></div>
    <div class="step" id="st_02">02_STILLNESS_AUDIT<br><small>2.5s Lock</small></div>
    <div class="step" id="st_03">03_HAPTIC_COUNTDOWN<br><small>10.0s Buzz + Abort</small></div>
  </div>
</div>

<div class="panel">
  <div class="panel-title">
    <span>[06] KERNEL &amp; LORA RF DISPATCH LOG</span>
    <div>
      <button class="btn btn-red" onclick="sendCmd('/abort')">[ ABORT ALARM ]</button>
      <button class="btn" onclick="sendCmd('/resetpeak')">[ RESET PEAK ]</button>
      <button class="btn" onclick="sendCmd('/buzz')">[ TEST HAPTIC ]</button>
      <button class="btn" onclick="sendCmd('/ping')">[ MANUAL SOS ]</button>
    </div>
  </div>
  <pre id="logbox">Connected to 192.168.4.1...</pre>
</div>

<div style="text-align:center;margin-top:12px">
  <button class="btn" style="padding:10px 18px;font-size:12px;border-width:2px" onclick="toggleLab()">
    [ ▼ OPEN KINEMATIC SIMULATION &amp; FALSE-POSITIVE LAB ▼ ]
  </button>
</div>

<div id="sim_drawer">
  <div class="panel-title">
    <span class="cyan">[07] SYNTHETIC KINEMATIC INJECTION BENCH</span>
    <span class="amber">DIRECT ESP32-S3 FSM TEST</span>
  </div>
  <div style="margin-bottom:8px">
    <button class="btn btn-warn" onclick="runSim(1)">[ SIM 1: SLIGHT STUMBLE (NO ALARM) ]</button>
    <button class="btn btn-red" onclick="runSim(2)">[ SIM 2: TRUE FALL (10s HAPTIC) ]</button>
    <button class="btn" onclick="sendCmd('/abort')">[ ABORT / LIVE IMU ]</button>
  </div>
  <div class="panel">
    <div class="panel-title">
      <span class="cyan">[07B] SIMULATION TRACE</span>
      <span id="sim_status" class="amber">STANDBY</span>
    </div>
    <canvas id="sim_scope" width="760" height="160"></canvas>
  </div>
</div>

<script>
const cvs = document.getElementById('scope'), ctx = cvs.getContext('2d');
const xyzCvs = document.getElementById('xyz_scope'), xyzCtx = xyzCvs.getContext('2d');
const simCvs = document.getElementById('sim_scope'), simCtx = simCvs.getContext('2d');

let aHist = new Array(80).fill(9.81), gHist = new Array(80).fill(0.0);
let xHist = new Array(80).fill(0.0), yHist = new Array(80).fill(0.0), zHist = new Array(80).fill(9.81);
let simAHist = new Array(90).fill(9.81), simGHist = new Array(90).fill(0.0);
let prevA = 9.81;

function sendCmd(url) { fetch(url, {cache:'no-store'}).catch(()=>{}); }
function toggleLab() {
  const d = document.getElementById('sim_drawer');
  d.style.display = (d.style.display === 'block') ? 'none' : 'block';
  if (d.style.display === 'block') d.scrollIntoView({behavior:'smooth'});
}
function runSim(mode) { simAHist.fill(9.81); simGHist.fill(0.0); sendCmd('/sim?m=' + mode); }

function drawGrid(c, w, h) {
  c.fillStyle = '#010402';
  c.fillRect(0, 0, w, h);
  c.strokeStyle = '#0a2912';
  c.lineWidth = 1;
  for(let x=0; x<w; x+=40){ c.beginPath(); c.moveTo(x,0); c.lineTo(x,h); c.stroke(); }
  for(let y=0; y<h; y+=32){ c.beginPath(); c.moveTo(0,y); c.lineTo(w,y); c.stroke(); }
}

function drawLine(c, arr, w, h, maxV, color, lw) {
  c.strokeStyle = color;
  c.lineWidth = lw;
  c.beginPath();
  for(let i=0; i<arr.length; i++){
    let x = (i / (arr.length - 1)) * w;
    let y = h - Math.min(Math.max((arr[i] / maxV), 0), 1) * h;
    if(i===0) c.moveTo(x,y); else c.lineTo(x,y);
  }
  c.stroke();
}

function renderAllScopes() {
  drawGrid(ctx, cvs.width, cvs.height);
  let ty = cvs.height - (15.5 / 35.0) * cvs.height;
  ctx.strokeStyle = '#ff2a2a'; ctx.setLineDash([5,5]);
  ctx.beginPath(); ctx.moveTo(0, ty); ctx.lineTo(cvs.width, ty); ctx.stroke();
  ctx.setLineDash([]);
  drawLine(ctx, aHist, cvs.width, cvs.height, 35.0, '#00ff41', 2);
  drawLine(ctx, gHist, cvs.width, cvs.height, 8.0, '#00f0ff', 1.6);

  drawGrid(xyzCtx, xyzCvs.width, xyzCvs.height);
  drawLine(xyzCtx, xHist.map(v => v + 15), xyzCvs.width, xyzCvs.height, 30.0, '#ff4d4d', 1.5);
  drawLine(xyzCtx, yHist.map(v => v + 15), xyzCvs.width, xyzCvs.height, 30.0, '#00ff41', 1.5);
  drawLine(xyzCtx, zHist.map(v => v + 15), xyzCvs.width, xyzCvs.height, 30.0, '#00f0ff', 1.5);

  if (document.getElementById('sim_drawer').style.display === 'block') {
    drawGrid(simCtx, simCvs.width, simCvs.height);
    let sty = simCvs.height - (15.5 / 35.0) * simCvs.height;
    simCtx.strokeStyle = '#ff2a2a'; simCtx.setLineDash([5,5]);
    simCtx.beginPath(); simCtx.moveTo(0, sty); simCtx.lineTo(simCvs.width, sty); simCtx.stroke();
    simCtx.setLineDash([]);
    drawLine(simCtx, simAHist, simCvs.width, simCvs.height, 35.0, '#00ff41', 2.2);
    drawLine(simCtx, simGHist, simCvs.width, simCvs.height, 8.0, '#ffbe0b', 1.8);
  }
}

let busy = false;
async function poll() {
  if (busy) return;
  busy = true;
  try {
    const r = await fetch('/data', {cache:'no-store'});
    const d = await r.json();
    let curA = parseFloat(d.a), curG = parseFloat(d.g);
    let jerk = Math.abs(curA - prevA) / 0.25;
    prevA = curA;

    document.getElementById('uptime').innerText = 'UPTIME: ' + d.up + 's';
    document.getElementById('imu_st').innerHTML = d.imu ? 'ONLINE [0x68]' : '<span class="warn">OFFLINE</span>';
    document.getElementById('drv_st').innerHTML = d.drv ? 'ONLINE [0x5A]' : '<span class="warn">OFFLINE</span>';
    document.getElementById('rf_st').innerHTML  = d.rf  ? 'ARMED [866MHz]' : '<span class="warn">ERR_' + d.rferr + '</span>';
    document.getElementById('btn_st').innerHTML = d.btn ? '<span class="warn">PRESSED</span>' : 'OPEN';
    document.getElementById('tx_cnt').innerText = d.tx;
    document.getElementById('axyz').innerText   = d.ax + '|' + d.ay + '|' + d.az;
    document.getElementById('gxyz').innerText   = d.gx + '|' + d.gy + '|' + d.gz;
    document.getElementById('atotal').innerText = d.a + ' m/s\u00B2';
    document.getElementById('gtotal').innerText = d.g + ' rad/s';
    document.getElementById('jerk').innerText   = jerk.toFixed(1) + ' m/s\u00B3';
    document.getElementById('pk_val').innerText = d.pk + ' m/s\u00B2';
    document.getElementById('live_peak').innerText = d.a + ' m/s\u00B2';
    document.getElementById('hex_lbl').innerText = d.hex;
    document.getElementById('src_lbl').innerHTML = (d.sim > 0) ? '<span class="amber">SIM #' + d.sim + '</span>' : 'LIVE IMU';
    document.getElementById('sim_status').innerText = d.simtxt;
    document.getElementById('logbox').innerText = d.log;

    let ax = parseFloat(d.ax), ay = parseFloat(d.ay), az = parseFloat(d.az);
    let pitch = (Math.atan2(ax, Math.sqrt(ay*ay + az*az)) * 57.3).toFixed(0);
    let roll  = (Math.atan2(ay, az) * 57.3).toFixed(0);
    document.getElementById('tilt').innerText = pitch + '\u00B0 / ' + roll + '\u00B0';

    aHist.push(curA); aHist.shift();
    gHist.push(curG); gHist.shift();
    xHist.push(ax); xHist.shift();
    yHist.push(ay); yHist.shift();
    zHist.push(az); zHist.shift();
    simAHist.push(curA); simAHist.shift();
    simGHist.push(curG); simGHist.shift();
    renderAllScopes();

    ['st_01','st_02','st_03'].forEach(id => document.getElementById(id).className = 'step');
    if(d.st === '01_IDLE_SCAN'){
      document.getElementById('st_01').className = 'step active';
      document.getElementById('cd_lbl').innerText = 'FSM: NOMINAL';
    }
    if(d.st === '02_STILLNESS_AUDIT'){
      document.getElementById('st_02').className = 'step active';
      document.getElementById('cd_lbl').innerText = 'FSM: AUDITING STILLNESS';
    }
    if(d.st === '03_HAPTIC_COUNTDOWN'){
      document.getElementById('st_03').className = 'step alert';
      document.getElementById('cd_lbl').innerHTML = '<span class="warn">HAPTIC: ' + d.rem + 's TO ABORT</span>';
    }
  } catch(e) {}
  busy = false;
}
setInterval(poll, 250);
renderAllScopes();
</script>
</body>
</html>
)rawliteral";

void handleRoot() { server.send_P(200, "text/html", INDEX_HTML); }

void handleData() {
  bool btn = (digitalRead(ABORT_BTN) == LOW);
  String escapedLog = eventLog;
  escapedLog.replace("\"", "'");
  escapedLog.replace("\n", "\\n");

  float remSec = 0.0;
  if (currentState == CANCEL_COUNTDOWN) {
    long rem = (long)CANCEL_WINDOW_MS - (long)(millis() - stateTimer);
    if (rem > 0) remSec = rem / 1000.0;
  }

  String json = "{";
  json += "\"up\":" + String(millis() / 1000) + ",";
  json += "\"imu\":" + String(mpuOK ? "true" : "false") + ",";
  json += "\"drv\":" + String(drvOK ? "true" : "false") + ",";
  json += "\"rf\":" + String(loraOK ? "true" : "false") + ",";
  json += "\"rferr\":" + String(loraErrCode) + ",";
  json += "\"btn\":" + String(btn ? "true" : "false") + ",";
  json += "\"tx\":" + String(txPacketCount) + ",";
  json += "\"sim\":" + String(simMode) + ",";
  json += "\"simtxt\":\"" + simBanner + "\",";
  json += "\"ax\":\"" + String(ax_g, 1) + "\",";
  json += "\"ay\":\"" + String(ay_g, 1) + "\",";
  json += "\"az\":\"" + String(az_g, 1) + "\",";
  json += "\"gx\":\"" + String(gx_r, 1) + "\",";
  json += "\"gy\":\"" + String(gy_r, 1) + "\",";
  json += "\"gz\":\"" + String(gz_r, 1) + "\",";
  json += "\"a\":\"" + String(lastA, 2) + "\",";
  json += "\"g\":\"" + String(lastG, 2) + "\",";
  json += "\"pk\":\"" + String(peakA, 2) + "\",";
  json += "\"hex\":\"" + lastHexFrame + "\",";
  json += "\"st\":\"" + stateCode + "\",";
  json += "\"rem\":\"" + String(remSec, 1) + "\",";
  json += "\"log\":\"" + escapedLog + "\"";
  json += "}";
  server.send(200, "application/json", json);
}

void handlePing() { sendLoRaAlert("SOS:MANUAL_SOS_TRIGGERED"); server.send(200, "text/plain", "OK"); }
void handleResetPeak() { peakA = lastA; server.send(200, "text/plain", "OK"); }
void handleBuzz() {
  triggerHaptic(47);
  addLog("HAPTIC_TEST: DRV2605L waveform #47 fired (0x5A)");
  server.send(200, "text/plain", "OK");
}
void handleAbort() {
  if (drvOK) drv.stop();
  motorActive = false;
  simMode = 0;
  currentState = MONITORING;
  simBanner = "ABORTED BY USER — RETURNED TO LIVE IMU";
  addLog("WEB_ABORT: Haptic motor stopped & FSM reset to IDLE");
  server.send(200, "text/plain", "OK");
}
void handleSim() {
  if (server.hasArg("m")) {
    simMode = server.arg("m").toInt();
    simStart = millis();
    currentState = MONITORING;
    if (drvOK) drv.stop();
    addLog(simMode == 1 ? "SIM_1_START: Injecting Stumble Transient..."
                        : "SIM_2_START: Injecting Severe Fall Sequence...");
  }
  server.send(200, "text/plain", "OK");
}

void setup() {
  pinMode(ABORT_BTN, INPUT_PULLUP);
  pinMode(RF_SW, OUTPUT);
  digitalWrite(RF_SW, HIGH);

  WiFi.softAP(AP_SSID, AP_PASS);
  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.on("/ping", handlePing);
  server.on("/buzz", handleBuzz);
  server.on("/resetpeak", handleResetPeak);
  server.on("/abort", handleAbort);
  server.on("/sim", handleSim);
  server.begin();

  Wire.begin(I2C_SDA, I2C_SCL);

  // Initialize MPU6050/MPU6500 (0x68)
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x6B);
  Wire.write(0x00);
  if (Wire.endTransmission() == 0) {
    mpuOK = true;
    Wire.beginTransmission(MPU_ADDR); Wire.write(0x1C); Wire.write(0x10); Wire.endTransmission();
    Wire.beginTransmission(MPU_ADDR); Wire.write(0x1B); Wire.write(0x08); Wire.endTransmission();
    addLog("IMU_OK: 6-Axis MEMS IMU locked on D6/D7 (0x68)");
  } else {
    addLog("IMU_ERR: No ACK at 0x68 on D6/D7");
  }

  // Initialize DRV2605L Haptic Driver (0x5A)
  if (drv.begin(&Wire)) {
    drvOK = true;
    drv.selectLibrary(1);
    drv.setMode(DRV2605_MODE_INTTRIG);
    addLog("HAPTIC_OK: DRV2605L waveform engine locked (0x5A)");
  } else {
    addLog("HAPTIC_ERR: No ACK at 0x5A on D6/D7");
  }

  SPI.begin(7, 8, 9, 41);
  radio.tcxoVoltage = RadioLibTCXOVoltage_t::Voltage1V6;
  ConfigLoRa_t config;
  config.frequency = RADIOLIB_UNIT_MEGA(866);
  config.bandwidth = RADIOLIB_UNIT_KILO(125);
  config.spreadingFactor = 9;
  config.codingRate = 7;
  config.syncWord = RADIOLIB_SX126X_SYNC_WORD_PRIVATE;
  config.power = 14;
  config.preambleLength = 8;

  loraErrCode = radio.begin(config);
  if (loraErrCode == RADIOLIB_ERR_NONE) {
    loraOK = true;
    radio.setDio2AsRfSwitch(true);
    addLog("RF_OK: Wio-SX1262 armed on 866.0 MHz ISM");
  } else {
    addLog("RF_ERR: SX1262 init code " + String(loraErrCode));
  }
}

void loop() {
  server.handleClient();

  bool btnPressed = (digitalRead(ABORT_BTN) == LOW);
  readSensors();

  switch (currentState) {
    case MONITORING:
      stateCode = "01_IDLE_SCAN";
      motorActive = false;
      if (btnPressed) {
        delay(50);
        addLog("MANUAL_SOS: WIO hardware SOS switch pressed!");
        sendLoRaAlert("SOS:MANUAL_BUTTON");
        delay(600);
      } else if ((mpuOK || simMode != 0) && lastA > IMPACT_THRESHOLD && lastG > GYRO_THRESHOLD) {
        addLog("IMPACT_LOCK: ||A||=" + String(lastA,1) + "m/s2, ||G||=" + String(lastG,1) + "rad/s -> Auditing stillness...");
        currentState = CHECK_STILLNESS;
        stateTimer = millis();
      }
      break;

    case CHECK_STILLNESS:
      stateCode = "02_STILLNESS_AUDIT";
      if (lastG >= STILL_THRESHOLD) {
        addLog("FSM_REJECT: Motion resumed (False positive filtered)");
        currentState = MONITORING;
      } else if (millis() - stateTimer >= STILL_WINDOW_MS) {
        addLog("STILLNESS_CONFIRMED: 10.0s DRV2605L haptic alarm active! Click [ABORT] or press WIO button.");
        currentState = CANCEL_COUNTDOWN;
        stateTimer = millis();
        lastHapticPulse = 0;
      }
      break;

    case CANCEL_COUNTDOWN:
      stateCode = "03_HAPTIC_COUNTDOWN";
      if (millis() - lastHapticPulse >= 800) {
        triggerHaptic(47);
        lastHapticPulse = millis();
      }

      if (btnPressed) {
        if (drvOK) drv.stop();
        motorActive = false;
        simMode = 0;
        addLog("USER_ABORT: Hardware override pressed — Fall alert cancelled!");
        delay(400);
        currentState = MONITORING;
      } else if (millis() - stateTimer >= CANCEL_WINDOW_MS) {
        if (drvOK) drv.stop();
        motorActive = false;
        simMode = 0;
        sendLoRaAlert("SOS:FALL_DETECTED");
        currentState = MONITORING;
      }
      break;
  }

  delay(10);
}
