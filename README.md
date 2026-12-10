# Rock Paper Scissors SHOOOT!! 
This robot is a mechanical hand that will always beat you at rock paper scissors with a special little trick up their sleeves (a camera?)

![Images/Screenshot 2026-11-08 205758_edited.png](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/153f294fad6eae972a9b807f018260d4f4bc5df1/Images/Screenshot%202026-11-08%20205758_edited.png)

### This project uses an ESP32 camera module with WIFI and hardware including just servo motors. Data collected from the camera is tested to see if the symbol fits a paper, scissor or rock. The mechanical hand will respond with the winning action. Making the game slightly unfair. 

* ESP32
* Mechanical hand
* Robotic hand
* rock paper scissors



## Using this repo:
*[Fusion](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/Fusion) is the final assembly of the robotic hand and can be edited. 
*[ESP32Camera](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/ESP32Camera) is where the code for the camera currently sits (beware of pins on specific EPS32 Camera boards and be aware this code will continue to change once I have physical parts and begin building).
*[GuestureRecog](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/GuestureRecog) is the current python code that aims to detect if a human puts up rock paper or scissors. 
*[RoboticHand_ARDUINO](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/tree/6e1a7f86b2e76a45274453a19c6f8a6324b14317/RoboticHand_ARDUINO) is the code for the servo motors. 

## heres how I made the project :)
1. I used the [Shapekit](https://shapekit.cc/robot-hand?utm_source=chatgpt.com) design as inspiration to build off my own CAD models in Fusion 360
2. Coding the Servo Motors was standard Arduino code.
(Note: there are 3 servo motors used to make the project cheaper, instead of activating each finger with their own servo motor, 2 servos activate two fingers each, the left over servo controls the thumb.)
3. I started off the camera module on the ESP32 and utilised a python library `import mediapipe` which recognises symbols already.

![CAD design]()

## Roadblocks


## CAD design: 

[https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/a084fd6a08e195f4cfd3b30dc666717a9492ca7c/Images/finger.webp](https://github.com/manula5454/Rock-Paper-Scissors-SHOOT/blob/a084fd6a08e195f4cfd3b30dc666717a9492ca7c/Images/finger.webp)

I built the joints for the finger so that an elastic cord returns to a "straight position" and the fishing line pulled by the servos.

Pinkie and ring finger -> Servo 1
Index finger and pointer finger -> Servo 2 
thumb -> Servo 3

## Hardware 

Parts List: 

* ESP32
* 3 x Servo Motors 
* FS90MG 2.2kg Metal Gear Micro Servo
* 3D printing 
* Fishing line
* Elastic cord of some type 

