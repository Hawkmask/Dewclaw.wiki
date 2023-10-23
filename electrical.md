## Sensors

- [[Bioamp EXG Pill| https://github.com/upsidedownlabs/BioAmp-EXG-Pill]]
  - An open source EXG device, used for capturing the signals for controlling the Dewclaw
- Kapton FSC
  - A paper thin (well, construction paper) Kapton sensor capable of high resolution force sensing
  - Parallel plate capacitor with Kapton as the dielectric
  - Used in force sensing for feedback purposes

## Motors

- [[Savox 1261 High Voltage Micro Servo| https://www.savoxusa.com/collections/high-speed/products/sv1261mg-mini-digital-high-voltage-aluminum-case-servo-0-095-277-7-4v]]
  - Controls flexion and adduction
  - **Note: default servo frequencies are incompatible with the Savox servos and will lead to jittering. See code for propper frequency**
- [[Vibrating Mini Motor Disc | https://www.adafruit.com/product/1201]]
  - Used for haptic feedback from FSC
  - any brand will work; does not have to be bought from Arduino

## Microcomputer

The easiest implementation of Dewclaw uses an Arduino Nano. In contrast, the most compact version uses a custom Brain Board, which is basically a custom Arduino Nano (ATMega328P) with an integrated 7.2V 2A rail for the servos. 

## Tinkercad

<img width="785" alt="image" src="https://github.com/Hawkmask/Dewclaw/assets/114877916/a2219c02-60f0-42fd-bedc-02795fe68e94">

*Note: Two of the potentiometer in the diagram need to be replaced with the Bioamp EXG. An updated schematic will be uploaded when I have the time to draw one*

<p align="center">
  <img src="https://user-images.githubusercontent.com/114877916/207398389-a56ba5b6-df1e-4a8e-accc-690f8beaa249.png" alt="Dewclaw Logo">
</p>
