> Rotorflight Configurator GUI is now fully functional. CLI commands are only required to load the custom default file.

## Setup Steps

1. Select your hardware:
    * Flight controller
    * Receiver
    * Servos
    * ESC
    * BEC

2, Backup your firmware as supplied (original Betaflight)
    * [Back-up and restore](Back-up-and-restore)

3. Flash the firmware
    * See [Firmware Flashing](https://github.com/rotorflight/rotorflight/wiki/Installing-Rotorflight-Firmware)

4. Chose a Rotorflight-target configuration file (custom default) 
    * Check out the [Rotorflight Custom Defaults](https://github.com/rotorflight/rotorflight/wiki/Custom-Defaults). If a custom default exists for your board then you are in luck. Download the file with the pin configuration that best suits your requirement.
    * Load the config with the CLI / Load From File   

#### Note #### If a config file does not exist for your board you will have to build one yourself (from a betaflight Unified-Target) or ask for assistance on the [Discord discussion](https://discord.gg/kSfAWyMz). 

5. Smoke test your setup
    * FC LED is blinking
    * CLI `status` is working

6. Configure you hardware
    * Serial ports
    * [System Features](Features)
    * [Gyro & board orientation](System-Configuration)
    * Power: [Voltage & current sensors](Voltage-&-current-sensors)
    * [Receiver & Failsafe](Setup-Receiver)
    * RC Smoothing
    * AUX channels / Modes
    * [Servos](Setup-Servos)
    * [Mixer Rules](Mixer)
    * Gyro Filtering
    * [ESC or ESC's](ESC-Setup)
    * [Motors](Setup-Motors)
    * [Governor](Governor)
    * [RPM Filters](RPM-Filter)
    * PID Profiles
    * Rate Profiles
    * [Blackbox Logging](Blackbox-Logging)

7. Optional: Create a configuration file
    * Collect all config changes into an annotated configuration file
    * Maintain the file throughout testing (possibly in git)
    * It's easier to share your config when it's well maintained!

8. Bench Test
    * Calibrate the accelerometer
    * Check all functions on the bench
    * Fire up without blades
    * Check vibrations (blackbox log)

9. Flight Test
    * Test everything!
    * Rebuild after crashing...


