This folder will contain all of your Arduino & other code files

/*
  AEGIS-6 - Arm-Band Haptic & LoRa Telemetry
  Target: Seeed Studio XIAO ESP32S3

  Libraries required:
    - RadioLib
    - Adafruit DRV2605 Library

  Hardware pin assignments below are inherited from the supplied project notes.
  Verify the SX1262 wiring and GPIO availability for your exact XIAO carrier
  before powering the radio. The XIAO ESP32S3 alone does not contain an SX1262.
*/

#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <SPI.h>
#include <RadioLib.h>
#include <Adafruit_DRV2605.h>
#include <math.h>

// -----------------------------------------------------------------------------
// Wi-Fi access point
// -----------------------------------------------------------------------------
const char *AP_SSID = "AEGIS6_TELEMETRY";
const char *AP_PASS = "12345678";
WebServer server(80);

// -----------------------------------------------------------------------------
// Hardware pin assignments (confirm against your exact carrier/wiring)
// -----------------------------------------------------------------------------
#define I2C_SDA   43   // XIAO ESP32S3 D6
#define I2C_SCL   44   // XIAO ESP32S3 D7
#define ABORT_BTN 0    // GPIO0; use only if your button is wired here
#define RF_SW     38   // External RF switch control, if fitted
#define MPU_ADDR  0x68

// SX1262: NSS, DIO1, RESET, BUSY.
// These values are carrier-specific; do not assume they match every XIAO setup.
#define LORA_NSS  41
#define LORA_DIO1 39
#define LORA_RST  40
#define LORA_BUSY 42

// SPI pins from the supplied project notes: SCK, MISO, MOSI, NSS.
#define LORA_SCK  7
#define LORA_MISO 8
#define LORA_MOSI 9

Module radioModule = Module(LORA_NSS, LORA_DIO1, LORA_RST, LORA_BUSY);
SX1262 radio = SX1262(&radioModule);
Adafruit_DRV2605 drv;

// -----------------------------------------------------------------------------
// Detection thresholds
// These are experimental thresholds, not a validated medical/safety system.
// -----------------------------------------------------------------------------
const float IMPACT_THRESHOLD = 15.5f; // m/s^2
const float GYRO_THRESHOLD   = 1.5f;  // rad/s
const float STILL_THRESHOLD  = 0.4f;  // rad/s
const unsigned long STILL_WINDOW_MS  = 2500;
const unsigned long CANCEL_WINDOW_MS = 10000;

// -----------------------------------------------------------------------------
// Runtime state
// -----------------------------------------------------------------------------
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

float ax_g = 0.0f, ay_g = 0.0f, az_g = 9.81f;
float gx_r = 0.0f, gy_r = 0.0f, gz_r = 0.0f;
float lastA = 9.81f, lastG = 0.0f, peakA = 9.81f;

int simMode = 0;
unsigned long simStart = 0;
String simBanner = "STANDBY - SELECT A SCENARIO BELOW";
String stateCode = "01_IDLE_SCAN";
String lastHexFrame = "53 4F 53 3A 49 44 4C 45";
String eventLog = "[BOOT] AEGIS-6 arm-band telemetry starting...\n";

// -----------------------------------------------------------------------------
// Utility functions
// -----------------------------------------------------------------------------
void addLog(const String &msg) {
  const unsigned long sec = millis() / 1000;
  eventLog = "[" + String(sec) + "s] " + msg + "\n" + eventLog;
  if (eventLog.length() > 1400) eventLog.remove(1400);
}

String toHexStr(const char *s) {
  String out;
  while (*s) {
    const uint8_t value = static_cast<uint8_t>(*s++);
    if (value < 16) out += '0';
    out += String(value, HEX);
    out += ' ';
  }
  out.toUpperCase();
  return out;
}

String jsonEscape(const String &input) {
  String out;
  out.reserve(input.length() + 8);
  for (size_t i = 0; i < input.length(); ++i) {
    const char c = input[i];
    if (c == '"' || c == '\\') {
      out += '\\';
      out += c;
    } else if (c == '\n') {
      out += "\\n";
    } else if (c == '\r') {
      out += "\\r";
    } else if (static_cast<uint8_t>(c) < 0x20) {
      out += ' ';
    } else {
      out += c;
    }
  }
  return out;
}

void triggerHaptic(uint8_t effectID) {
  if (!drvOK) return;
  motorActive = true;
  drv.setWaveform(0, effectID);
  drv.setWaveform(1, 0);
  drv.go();
}

void stopHaptic() {
  if (drvOK) drv.stop();
  motorActive = false;
}

void sendLoRaAlert(const char *msg) {
  ++txPacketCount;
  lastHexFrame = toHexStr(msg);

  if (!loraOK) {
    addLog("ERR_RF_OFFLINE: Could not dispatch " + String(msg));
    return;
  }

  const int state = radio.transmit(msg);
  if (state == RADIOLIB_ERR_NONE) {
    addLog("RF_TX_OK: packet #" + String(txPacketCount) + " -> " + String(msg));
    triggerHaptic(16);
  } else {
    addLog("RF_TX_FAIL: error " + String(state) + " -> " + String(msg));
  }
}

// -----------------------------------------------------------------------------
// Sensor acquisition and simulation
// -----------------------------------------------------------------------------
bool readSensors() {
  if (simMode == 1) {
    const unsigned long dt = millis() - simStart;
    if (dt < 250) {
      ax_g = 0.5f; ay_g = 0.4f; az_g = 9.81f;
      gx_r = 0.2f; gy_r = 0.1f; gz_r = 0.1f;
      simBanner = "SIM 1: NORMAL WALKING BASELINE";
    } else if (dt < 650) {
      ax_g = 13.5f; ay_g = 10.2f; az_g = 8.0f;
      gx_r = 1.5f; gy_r = 1.2f; gz_r = 0.8f;
      simBanner = "SIM 1: STUMBLE TRANSIENT";
    } else if (dt < 1300) {
      ax_g = 1.0f; ay_g = 0.8f; az_g = 9.85f;
      gx_r = 0.15f; gy_r = 0.15f; gz_r = 0.1f;
    } else if (dt < 2600) {
      ax_g = 4.2f * sinf(dt * 0.035f); ay_g = 3.0f; az_g = 10.9f;
      gx_r = 1.7f; gy_r = 1.5f; gz_r = 1.1f;
      simBanner = "SIM 1: MOVEMENT RESUMED";
    } else {
      simMode = 0;
      simBanner = "SIM 1 COMPLETE";
      addLog("SIM_1_COMPLETE: stumble scenario finished");
    }
  } else if (simMode == 2) {
    const unsigned long dt = millis() - simStart;
    if (dt < 300) {
      ax_g = 0.4f; ay_g = 0.3f; az_g = 2.6f;
      gx_r = 1.1f; gy_r = 1.4f; gz_r = 0.8f;
      simBanner = "SIM 2: DROP PHASE";
    } else if (dt < 750) {
      ax_g = 19.5f; ay_g = 15.2f; az_g = 11.8f;
      gx_r = 3.2f; gy_r = 2.6f; gz_r = 2.0f;
      simBanner = "SIM 2: IMPACT PHASE";
    } else if (dt < 3300) {
      ax_g = 9.78f; ay_g = 0.65f; az_g = 0.30f;
      gx_r = 0.01f; gy_r = 0.01f; gz_r = 0.01f;
      simBanner = "SIM 2: STILLNESS AUDIT";
    } else if (dt < 14500) {
      ax_g = 9.78f; ay_g = 0.65f; az_g = 0.30f;
      gx_r = 0.01f; gy_r = 0.01f; gz_r = 0.01f;
      simBanner = "SIM 2: ALERT COUNTDOWN - USE ABORT TO CANCEL";
    } else {
      simMode = 0;
      simBanner = "SIM 2 COMPLETE";
    }
  } else {
    if (!mpuOK) return false;

    Wire.beginTransmission(MPU_ADDR);
    Wire.write(0x3B);
    if (Wire.endTransmission(false) != 0) return false;
    if (Wire.requestFrom(MPU_ADDR, 14, true) != 14) return false;

    const int16_t ax = (Wire.read() << 8) | Wire.read();
    const int16_t ay = (Wire.read() << 8) | Wire.read();
    const int16_t az = (Wire.read() << 8) | Wire.read();
    Wire.read(); Wire.read(); // temperature
    const int16_t gx = (Wire.read() << 8) | Wire.read();
    const int16_t gy = (Wire.read() << 8) | Wire.read();
    const int16_t gz = (Wire.read() << 8) | Wire.read();

    // MPU6050 configured for +/-8g and +/-500 degrees/second.
    ax_g = (ax / 4096.0f) * 9.81f;
    ay_g = (ay / 4096.0f) * 9.81f;
    az_g = (az / 4096.0f) * 9.81f;
    gx_r = (gx / 65.5f) * 0.0174533f;
    gy_r = (gy / 65.5f) * 0.0174533f;
    gz_r = (gz / 65.5f) * 0.0174533f;
  }

  lastA = sqrtf(ax_g * ax_g + ay_g * ay_g + az_g * az_g);
  lastG = sqrtf(gx_r * gx_r + gy_r * gy_r + gz_r * gz_r);
  if (lastA > peakA) peakA = lastA;
  return true;
}

// -----------------------------------------------------------------------------
// Web dashboard
// -----------------------------------------------------------------------------
const char INDEX_HTML[] PROGMEM = R"rawliteral(
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>AEGIS-6 Telemetry</title>
<style>
*{box-sizing:border-box}body{margin:0;padding:16px;background:#020603;color:#00ff41;font:14px monospace}
header,.panel{border:1px solid #0b7a2a;background:#06100a;padding:14px;margin-bottom:12px}
h1{font-size:20px;margin:0 0 8px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:12px}
h2{font-size:14px;color:#00d83a;border-bottom:1px solid #145b27;padding-bottom:8px}
.value{color:#b0ffbd;font-weight:bold}.buttons{display:flex;flex-wrap:wrap;gap:8px}
button{background:#08260f;color:#00ff41;border:1px solid #00ff41;padding:10px;font:inherit;cursor:pointer}
button.danger{color:#ff6969;border-color:#ff6969}pre{white-space:pre-wrap;overflow-wrap:anywhere;max-height:260px;overflow:auto;color:#8aff9e}
small{color:#9ab9a0}
</style>
</head>
<body>
<header><h1>AEGIS-6 // ARM-BAND TELEMETRY</h1><div>ESP32-S3 | SX1262 | MPU6050 | DRV2605L</div><p id="uptime">UPTIME: --</p></header>
<div class="grid">
<section class="panel"><h2>HARDWARE STATUS</h2>
<p>IMU: <span class="value" id="imu">--</span></p><p>HAPTIC: <span class="value" id="drv">--</span></p>
<p>LoRa: <span class="value" id="rf">--</span></p><p>Abort button: <span class="value" id="btn">--</span></p>
<p>RF packets: <span class="value" id="tx">0</span></p></section>
<section class="panel"><h2>MOTION DATA</h2>
<p>Acceleration X/Y/Z: <span class="value" id="accel">--</span> m/s²</p>
<p>Gyroscope X/Y/Z: <span class="value" id="gyro">--</span> rad/s</p>
<p>Acceleration norm: <span class="value" id="anorm">--</span> m/s²</p>
<p>Angular norm: <span class="value" id="gnorm">--</span> rad/s</p>
<p>Peak acceleration: <span class="value" id="peak">--</span> m/s²</p></section>
<section class="panel"><h2>STATE MACHINE</h2><p id="state" class="value">01_IDLE_SCAN</p><p id="simtxt">Live sensor mode</p><p>Last payload: <span id="hex">--</span></p></section>
<section class="panel"><h2>CONTROLS</h2><div class="buttons">
<button onclick="cmd('/ping')">MANUAL SOS</button><button onclick="cmd('/buzz')">TEST HAPTIC</button>
<button onclick="cmd('/resetpeak')">RESET PEAK</button><button class="danger" onclick="cmd('/abort')">ABORT / RESET</button>
<button onclick="cmd('/sim?m=1')">SIMULATE STUMBLE</button><button onclick="cmd('/sim?m=2')">SIMULATE FALL</button>
<button onclick="cmd('/sim?m=0')">LIVE IMU</button></div><small>Connect to the AEGIS6_TELEMETRY Wi-Fi network, then open 192.168.4.1.</small></section>
<section class="panel"><h2>EVENT LOG</h2><pre id="log">Waiting for telemetry...</pre></section>
</div>
<script>
async function cmd(path){try{await fetch(path,{cache:'no-store'});}catch(e){}}
async function poll(){try{const r=await fetch('/data',{cache:'no-store'});const d=await r.json();
 document.getElementById('uptime').textContent='UPTIME: '+d.up+' s';
 document.getElementById('imu').textContent=d.imu?'ONLINE':'OFFLINE';
 document.getElementById('drv').textContent=d.drv?'ONLINE':'OFFLINE';
 document.getElementById('rf').textContent=d.rf?'READY':'OFFLINE ('+d.rferr+')';
 document.getElementById('btn').textContent=d.btn?'PRESSED':'OPEN';
 document.getElementById('tx').textContent=d.tx;
 document.getElementById('accel').textContent=d.ax+' | '+d.ay+' | '+d.az;
 document.getElementById('gyro').textContent=d.gx+' | '+d.gy+' | '+d.gz;
 document.getElementById('anorm').textContent=d.a;
 document.getElementById('gnorm').textContent=d.g;
 document.getElementById('peak').textContent=d.pk;
 document.getElementById('state').textContent=d.st;
 document.getElementById('simtxt').textContent=d.simtxt;
 document.getElementById('hex').textContent=d.hex;
 document.getElementById('log').textContent=d.log;
 }catch(e){} }
setInterval(poll,500);poll();
</script>
</body></html>
)rawliteral";

void handleRoot() {
  server.send_P(200, "text/html", INDEX_HTML);
}

void handleData() {
  const bool btn = (digitalRead(ABORT_BTN) == LOW);
  float remSec = 0.0f;
  if (currentState == CANCEL_COUNTDOWN) {
    const long remaining = (long)CANCEL_WINDOW_MS - (long)(millis() - stateTimer);
    if (remaining > 0) remSec = remaining / 1000.0f;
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
  json += "\"simtxt\":\"" + jsonEscape(simBanner) + "\",";
  json += "\"ax\":\"" + String(ax_g, 1) + "\",";
  json += "\"ay\":\"" + String(ay_g, 1) + "\",";
  json += "\"az\":\"" + String(az_g, 1) + "\",";
  json += "\"gx\":\"" + String(gx_r, 2) + "\",";
  json += "\"gy\":\"" + String(gy_r, 2) + "\",";
  json += "\"gz\":\"" + String(gz_r, 2) + "\",";
  json += "\"a\":\"" + String(lastA, 2) + "\",";
  json += "\"g\":\"" + String(lastG, 2) + "\",";
  json += "\"pk\":\"" + String(peakA, 2) + "\",";
  json += "\"hex\":\"" + jsonEscape(lastHexFrame) + "\",";
  json += "\"st\":\"" + stateCode + "\",";
  json += "\"rem\":\"" + String(remSec, 1) + "\",";
  json += "\"log\":\"" + jsonEscape(eventLog) + "\"}";
  server.send(200, "application/json", json);
}

void handlePing() {
  sendLoRaAlert("SOS:MANUAL_SOS_TRIGGERED");
  server.send(200, "text/plain", "OK");
}

void handleResetPeak() {
  peakA = lastA;
  addLog("PEAK_RESET: acceleration peak reset");
  server.send(200, "text/plain", "OK");
}

void handleBuzz() {
  triggerHaptic(47);
  addLog("HAPTIC_TEST: waveform 47 requested");
  server.send(200, "text/plain", "OK");
}

void handleAbort() {
  stopHaptic();
  simMode = 0;
  currentState = MONITORING;
  stateCode = "01_IDLE_SCAN";
  simBanner = "ABORTED - LIVE SENSOR MODE";
  addLog("ABORT: haptic stopped and state machine reset");
  server.send(200, "text/plain", "OK");
}

void handleSim() {
  int requestedMode = server.hasArg("m") ? server.arg("m").toInt() : 0;
  if (requestedMode < 0 || requestedMode > 2) requestedMode = 0;
  simMode = requestedMode;
  simStart = millis();
  stopHaptic();
  currentState = MONITORING;
  stateCode = "01_IDLE_SCAN";
  simBanner = simMode == 0 ? "LIVE IMU MODE" : (simMode == 1 ? "STUMBLE SIMULATION" : "FALL SIMULATION");
  addLog("SIMULATION MODE: " + String(simMode));
  server.send(200, "text/plain", "OK");
}

// -----------------------------------------------------------------------------
// Setup
// -----------------------------------------------------------------------------
void setup() {
  Serial.begin(115200);
  delay(200);

  pinMode(ABORT_BTN, INPUT_PULLUP);
  pinMode(RF_SW, OUTPUT);
  digitalWrite(RF_SW, HIGH);

  Wire.begin(I2C_SDA, I2C_SCL);

  // Start Wi-Fi access point and HTTP server.
  WiFi.mode(WIFI_AP);
  WiFi.softAP(AP_SSID, AP_PASS);
  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.on("/ping", handlePing);
  server.on("/buzz", handleBuzz);
  server.on("/resetpeak", handleResetPeak);
  server.on("/abort", handleAbort);
  server.on("/sim", handleSim);
  server.begin();
  addLog("WIFI_AP: " + WiFi.softAPIP().toString());

  // Initialize MPU6050 at I2C address 0x68.
  Wire.beginTransmission(MPU_ADDR);
  Wire.write(0x6B); // PWR_MGMT_1
  Wire.write(0x00); // wake up
  if (Wire.endTransmission() == 0) {
    mpuOK = true;
    Wire.beginTransmission(MPU_ADDR);
    Wire.write(0x1C); // accelerometer configuration
    Wire.write(0x10); // +/-8g
    Wire.endTransmission();
    Wire.beginTransmission(MPU_ADDR);
    Wire.write(0x1B); // gyroscope configuration
    Wire.write(0x08); // +/-500 degrees/s
    Wire.endTransmission();
    addLog("IMU_OK: MPU6050 found at 0x68");
  } else {
    addLog("IMU_ERR: no I2C response at 0x68");
  }

  // Initialize DRV2605L haptic driver.
  if (drv.begin(&Wire)) {
    drvOK = true;
    drv.selectLibrary(1);
    drv.setMode(DRV2605_MODE_INTTRIG);
    addLog("HAPTIC_OK: DRV2605L found at 0x5A");
  } else {
    addLog("HAPTIC_ERR: DRV2605L not found at 0x5A");
  }

  // Initialize SX1262 radio. Frequency and RF legality depend on your region
  // and radio module; use only a locally permitted frequency and power level.
  SPI.begin(LORA_SCK, LORA_MISO, LORA_MOSI, LORA_NSS);
  radio.setDio2AsRfSwitch(true);
  loraErrCode = radio.begin(866.0, 125.0, 9, 7,
                            RADIOLIB_SX126X_SYNC_WORD_PRIVATE,
                            14, 8, 1.6);
  if (loraErrCode == RADIOLIB_ERR_NONE) {
    loraOK = true;
    addLog("RF_OK: SX1262 initialized");
  } else {
    loraOK = false;
    addLog("RF_ERR: SX1262 init error " + String(loraErrCode));
  }

  Serial.println("AEGIS-6 ready. Connect to Wi-Fi AP and open http://192.168.4.1");
}

// -----------------------------------------------------------------------------
// Main loop
// -----------------------------------------------------------------------------
void loop() {
  server.handleClient();

  const bool btnPressed = (digitalRead(ABORT_BTN) == LOW);
  readSensors();

  switch (currentState) {
    case MONITORING:
      stateCode = "01_IDLE_SCAN";
      motorActive = false;
      if (btnPressed) {
        addLog("MANUAL_SOS: hardware button pressed");
        sendLoRaAlert("SOS:MANUAL_BUTTON");
        delay(350); // basic debounce; avoid repeated transmissions
      } else if ((mpuOK || simMode != 0) &&
                 lastA > IMPACT_THRESHOLD && lastG > GYRO_THRESHOLD) {
        addLog("IMPACT_LOCK: motion event detected; checking stillness");
        currentState = CHECK_STILLNESS;
        stateTimer = millis();
      }
      break;

    case CHECK_STILLNESS:
      stateCode = "02_STILLNESS_AUDIT";
      if (lastG >= STILL_THRESHOLD) {
        addLog("FSM_REJECT: movement resumed");
        currentState = MONITORING;
      } else if (millis() - stateTimer >= STILL_WINDOW_MS) {
        addLog("STILLNESS_CONFIRMED: starting alert countdown");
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
        stopHaptic();
        simMode = 0;
        addLog("USER_ABORT: hardware button cancelled alert");
        currentState = MONITORING;
      } else if (millis() - stateTimer >= CANCEL_WINDOW_MS) {
        stopHaptic();
        simMode = 0;
        sendLoRaAlert("SOS:FALL_DETECTED");
        currentState = MONITORING;
      }
      break;
  }

  delay(10);
}
