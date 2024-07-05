# :exclamation: This page is outdated
### Rotorflight Wiki is replaced by [www.rotorflight.org](https://www.rotorflight.org/).
***

> Rotorflight Configurator GUI is now fully functional. CLI commands are only required to load the custom default file.

You can ask for assistance on the [Discord discussion](https://discord.gg/kSfAWyMz) if required. 
## Setup Steps

1. Select your hardware:
    * Flight controller. Check out [What board should I get?](What-board-should-I-get%3F) for some hints.
    * Receiver
    * Servos
    * ESC
    * BEC

2. Backup your firmware as supplied (original Betaflight)
    * See [Back-up and restore](Back-up-and-restore)

3. Flash the firmware
    * See [Firmware Flashing](https://github.com/rotorflight/rotorflight-old-wiki/wiki/Installing-Rotorflight-Firmware)

4. Chose a Rotorflight-target configuration file (custom default) 
    * Check out the Rotorflight Boards already documented. If you are using one of these boards then you can use the supplied config file.
    * If using a different board then you will need to use the [Custom defaults remapping spreadsheet](Custom-defaults-remapping-spreadsheet)
    * Load the config with the CLI / Load From File   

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


