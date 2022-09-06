Knowing the current RPM of the main motor is needed for [governing](Governor) it and for [RPM filtering](RPM-Filter). RPM filtering is strongly recommended when using Rotorflight: it uses the RPM information to identify and filter out vibrations that are coming from the main and tail rotors. 

There are three ways for obtaining the motor RPM:
* Bidirectional DSHOT RPM telemetry
* KISS ESC telemetry
* Frequency sensor

# 1. Bidirectional DSHOT RPM Telemetry
BLHeli_32 and some BLHeli_S alternatives -like Bluejay- support [bidirectional DSHOT](Bidirectional-Dshot). For helicopters it's important that *braking* is disabled on the ESC for the main motor, else the main motor will stop too abrupt - possibly damaging the main gear. If your helicopter doesn't support autorotation (no one way bearing), disable *damped light* as well. In BLHeli_32 disable *Brake On Stop* and enable *Non Damped Mode*, like this:

![BLHeli_32](https://github.com/rotorflight/rotorflight/blob/master/wiki/esc-setup/blheli_32%20main%20motor.png)

However, enable damping on the ESC for the tail motor if you have one. It will improve tail performance.

For BLHeli_S ESC you will need to update the firmware to Bluejay in order to use bidirectional DSHOT. Step by step details can be found [Blheli_S to Bluejay](Blheli_S-to-Bluejay).

# 2. KISS ESC Telemetry
KISS ESCs, like the [KISS 24A](https://www.rcgroups.com/forums/showthread.php?2555162-KISS-ESC-24A-Race-Edition-Flyduino-32bit-ESC) and most BLHeli_32 ESCs support KISS telemetry over a seperate wire from the ESCs to the FC. The [protocol](https://www.rcgroups.com/forums/showatt.php?attachmentid=8524039&d=1450424877) has frames of 80 bytes and communicates with the FC at 115200 baud, enabling a maximum rate of 1KHz. That's enough for governing and RPM filtering. Here's more info on [how to set this up](https://oscarliang.com/esc-telemetry-betaflight/).

Some Hobbywing ESCs also have telemetry output, see for example the Developers Guide in the [Platinum 50A/100A V3 user manual](https://www.hobbywing.com/products/enpdf/Platinum50AV3-100AV3.pdf). This signal can't be used for RPM filtering, since it crawls at 50Hz. 

# 3. Frequency Sensor
If your ESC doesn't support bidirectional DSHOT or KISS telemetry, you can use an RPM sensor. [Hobbywing has one](https://www.hobbywingdirect.com/products/rpm-sensor) for brushless motors. Also, some Hobbywing ESCs like the [Platinum 60A V4](https://www.hobbywing.com/products/enpdf/Platinum60AV4.pdf) have a frequency sensor built in: the yellow wire transmits the RPM pulse signal. [This page](Frequency-Sensor) describes how to configure it.