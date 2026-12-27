This folder will contain all of your circuit diagram ,pinout images etc files.
## Electronics

The system has two devices, an armband and a receiver, that talk over LoRa radio at 866 MHz. They need no internet or phone.

(drag System_Diagram.png here)<img width="1280" height="800" alt="How the System works" src="https://github.com/user-attachments/assets/cfa62b19-35bc-44bf-b4bd-eef7140b5ce9" />


### Armband

A XIAO ESP32-S3 reads an MPU-6050 motion sensor to detect falls. The Wio-SX1262 board on top sends the alert, and its button works as the SOS button. It runs on a 3.7 V 2000 mAh Li-Po battery with an on/off switch.

(drag Armband_Circuit.png here)<img width="1280" height="800" alt="Armband Circuit" src="https://github.com/user-attachments/assets/c47b9d25-8ec3-44b8-91d1-c6388f55d29a" />


| XIAO pin | Connects to |
|---|---|
| 3V3 | VCC on both sensor boards |
| GND | GND on both sensor boards |
| D6 | SDA on both sensor boards |
| D7 | SCL on both sensor boards |
| BAT+ / BAT- | Battery, with the switch on the + wire |

(drag Armband_Perfboard_Diagram.png here)<img width="1280" height="653" alt="Armboard Perfboard" src="https://github.com/user-attachments/assets/96837cee-fea5-4319-aa46-1d6c255502b6" />


The DRV2605L haptic board is fitted but does <img width="1280" height="800" alt="How the System works" src="https://github.com/user-attachments/assets/f01acbb1-3777-42fb-9a03-10343872a805" />
not work in this version.

### Receiver

A second XIAO ESP32-S3 and Wio-SX1262 receive the alert and sound a buzzer. The Wio button stops the alarm. It is powered by USB-C.

(drag Receiver_Circuit.png here)<img width="1280" height="800" alt="Receiver Circuit" src="https://github.com/user-attachments/assets/b309b897-6cf2-437e-95f6-629aa55f914b" />


| XIAO pin | Connects to |
|---|---|
| D0 | Buzzer + |
| GND | Buzzer - |

(drag Receiver_Perfboard_Diagram.png here)<img width="1280" height="653" alt="Receiver Perfboard" src="https://github.com/user-attachments/assets/369286e0-d0e3-4b97-9698-405625d912c9" />


> Student prototype, not a medical device.
