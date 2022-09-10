# What board should I get?
There are lots of different flight controller boards designed for Betaflight. Most of these are compatible with Rotorflight; however, there are some issues to be aware of before you make a purchase.          

## Processors
We recommend use of a board that has an F7 (F745, F722 etc) or F405 processor for best results. An F411 can (and has) been used but may not be able to run all of the newer features. The newest H7 processors are yet to be supported/fully tested. Please avoid these (or help us with the testing!!) 

## GYROS
The latest Betaflight is at release 4.3 but Rotorflight is built on the Betaflight 4.2 platform. As a result there are some new hardware additions that are not yet supported. Recently the widely used and popular MPU6000 and MPU6050 have been very difficult for manufacturers to get. This has resulted in many boards being changed to alternative gyros. The **BMI270 is currently NOT supported** and will not be detected. Please choose a board with a gyro such as the MPU6000 (if you can find one) or IMC42688. These have been tested and confirmed to work with Rotorflight. The BMI270 will be functional when Rotorflight moves to release 4.3.

## How many pads are available?
We need to have pads available on the board to connect to our devices such as Servos, Motors, Frequency input, External logger, Receiver etc.

These will need:

Receiver: RX and TX (this will be documented by the manufacturer) 

Logger: RX 

Servos, Motor, Frequency: RX, TX, SDA, SCL, LED, Motor      


 
