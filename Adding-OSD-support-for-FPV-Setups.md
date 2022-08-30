# (PAGE IS WORK IN PROGRESS)
# Introduction
For those Pilots wanting to add a FPV camera setup to their helicopters, this is the Walk Through for you. Normally RotorFlight Setups don't need an FPV camera. However those wanting to get an OSD for FPV flying will need to follow the following steps. These steps are for an advanced user though. It will potentially require using features of GitHub to fork the current code and compile said code using Ubuntu.
### Disclaimer...
**This WALK-THROUGH is for STM32 Processor Flight Controllers ONLY**

Unless there was already a version of the firmware which was compiled for your **flight controller & Processor**, you can skip needing to fork and compile the code yourself. These steps are for an advanced user though. ...Unless It will require using features of GitHub to fork the current code and compile said code.

# Fork the code
First step is to Fork the code of the firmware version we want. Usually the latest stable release is recommended, but Release Candidates are also fine. Using your GitHub Account, make a fork of the main RotorFlight Repository

# Edit unified target "target.h" to enable OSD
located at following file path in your forked code: src/main/target/STM32_UNIFIED/target.h
comment out the lines #317 and #319 which state the following; (the line numbers may change between firmware versions...)

> #undef  USE_OSD

> #undef  USE_MAX7456

Comment out these lines by putting "//" in front of the entire line

> //#undef  USE_OSD

> //#undef  USE_MAX7456


# Compile Firmware with edited Target
Compile per the directions on the "[Compiling the Firmware](https://github.com/rotorflight/rotorflight/wiki/Compiling-the-Firmware)" Page. 

Be sure to navigate to **YOUR FORKED DIRECTORY BEFORE COMPILING CODE**
# Edit Flight Controller Target
### Use RotorFlight Target Builder
### Add OSD Related CLI Commands
# Flash Compiled Firmware
Flash your Flight Controller with the .hex file you compiled
# Load Target
Using the target you created with the RotorFlight Target Builder, load the defaults using CLI
# OSD Enabled
Check that you have the OSD working by turning on your Helicopter and viewing the Video Stream through your Goggles/Display. Default OSD will show Betaflight Splash Screen on Arm, Warnings, and After Flight Statistics.

# TO-DO
* Add How-To for HUD Configuration



