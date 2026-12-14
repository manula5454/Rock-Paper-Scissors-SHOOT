# Rock Paper Scissors SHOOOT!! 
This robot is a mechanical hand that will always beat you at rock paper scissors with a special little trick up their sleeves (a camera?)

![Images/Screenshot 2026-11-08 205758_edited.png](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/3cf25d90a4c81d29317ab8489352c294f0067680/Images/RobotHandV2.png)

### This project uses an ESP32 camera module with WIFI and hardware including just servo motors. Data collected from the camera is tested to see if the symbol fits a paper, scissor or rock. The mechanical hand will respond with the winning action. Making the game slightly unfair. 

* ESP32
* Mechanical hand
* Robotic hand
* rock paper scissors



## Using this repo:
* [CAD-RobotHand](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6adb9d5e8c5d56408a8c88905f902b9ba4b5770f/CAD-RobotHand) is the final assembly of the robotic hand and can be edited. 
* [ESP32Camera](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/ESP32Camera) is where the code for the camera currently sits (beware of pins on specific EPS32 Camera boards and be aware this code will continue to change once I have physical parts and begin building).
* [GuestureRecog](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/GuestureRecog) is the current python code that aims to detect if a human puts up rock paper or scissors. 
* [RoboticHand_ARDUINO](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/RoboticHand_ARDUINO) is the code for the servo motors. 

## heres how I made the project :)
1. I used the [Shapekit](https://shapekit.cc/robot-hand?utm_source=chatgpt.com) design as inspiration to build off my own CAD models in Fusion 360
2. Coding the Servo Motors was standard Arduino code.
(Note: there are 3 servo motors used to make the project cheaper, instead of activating each finger with their own servo motor, 2 servos activate two fingers each, the left over servo controls the thumb.)
3. I started off the camera module on the ESP32 and utilised a python library `import mediapipe` which recognises symbols already.

![CAD design]()



## CAD design: 

[https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/a084fd6a08e195f4cfd3b30dc666717a9492ca7c/Images/finger.webp](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/a084fd6a08e195f4cfd3b30dc666717a9492ca7c/Images/finger.webp)

I built the joints for the finger so that an elastic cord returns to a "straight position" and the fishing line pulled by the servos.

Pinkie and ring finger -> Servo 1
Index finger and pointer finger -> Servo 2 
thumb -> Servo 3

I'll be connecting the joints with toothpicks

## Hardware 

Parts List: 

* ESP32 + Camera Module 
* 3 x Servo Motors 
* FS90MG 2.2kg Metal Gear Micro Servo
* 3D printed parts 
* Fishing line
* Elastic cord of some type

## PINOUT/ Connections

These pinout connections consider my current [ESP32 Wrover module](https://www.amazon.com.au/Freenove-ESP32-S3-WROOM-Included-Compatible-Wireless/dp/B0BMQB2MG1/ref=sr_1_12?crid=34TY4RXM8R773&dib=eyJ2IjoiMSJ9.AVL7bsUa05bWuBYF0-owvGamvN8o0O1toghRsxPQ8WuaGjAMEam06bXSf3gKmEqeMlxXp6M3dvFkFHhN4fDSSVKN12irkQWwqcGRb7qCGNZ_dBBhMK0aUEaZu3teMMVy75o5FtK5bzzO5tywqttodzllpiyb9NEq-3digfwqUX5opbs0YuAhOJnp1r9e30rJjPrZaehmaqlqw32zsBZxkR7mxD-pb7gr1-tUtwZFd8BLY3jG-J5M-DNtawhiVNAk6-ZqKt3Sm9FD-yG4qzz7euU8W7MF7RuhCiAEb1DwRck.07YVfl3UmCyoEpuMzG0VcOnwavHtHZkMQ6XPwOVmZQU&dib_tag=se&keywords=esp32+kit+with+camera&qid=1797049345&s=electronics&sprefix=esp32+kit+with+came%2Celectronics%2C249&sr=1-12)

![ESP32 Pinout](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/366dc4044ccd382981ab352132ce2f141b1e50af/Images/ESP32_Pinout_V3.0.png)

*Due to the ESP32 camera, many pins will be reserved for the camera and not available*

###Connections to ESP32

| Part | Pin | Notes |
|---|---|---|
| Servo A | GPIO 13 | Pinky + Ring Finger |
| Servo B | GPIO 14 | Index + Middle|
| Servo C | GPIO 32 | Thumb |

Red and Brown wires are connected to 3.3V+ and GND respectively

### Camera

| Signal | Pin|
|---|---|
|XCLK | 21 |
 SIOD (SDA) | 26 |
| SIOC (SCL) | 27 |
| VSYNC | 25 |
| HREF | 23 |
| PCLK | 22 |
| Data D0 to D7 | 4, 5, 18, 19, 36, 39, 34, 35 |

