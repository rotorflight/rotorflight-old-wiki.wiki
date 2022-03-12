The JHEMCU GHF13AIO is an F411-based FC with a built-in BLHeli_S 13A 4-in-1 ESC. It is available on [Banggood](https://banggood.app.link/GU7zY9MWvjb) and is an excellent choice for 2-4S on platforms such as the XK K120/K130 with a brushless tail, an Eachine E160 or the Blade 150S. This is how you can wire it in a quad.

<img alt="GFH13AIO wiring" src="/rotorflight/rotorflight/blob/master/images/ghf13aio.png" width="800" />

As a 4-in-1 AIO, this board is most suited to helicopters with a motorized tail. Due to a limited number of available pins, it is not recommended for servo-controlled tails. A more suitable combination would be a non-AIO flight controller with an external ESC.

# Hardware Setup

First, create your [Servo Wiring](Servo-Wiring).

## Wiring

Wire up your flight controller according to this diagram:

<img alt="GFH13AIO wiring" src="/rotorflight/rotorflight/blob/master/images/GHF13AIO-wiring.jpg" width="800" />

### Wiring notes

The GHF13AIO supports SBUS on RX2. If you also want to use [Blackbox Logging](Blackbox-Logging), use TX1.

# Backup Your Original Settings

First, make a dump of the original settings of your GHF13AIO. Go to the *CLI* tab, type `dump`, wait till the dump is finished and click *Save to File*. This file contains the default settings for your FC, and may also use this file as a reference for the pin assignments of your FC. The important pin assignments are:

```
resource MOTOR 1 B04
resource MOTOR 2 B05
resource MOTOR 3 B06
resource MOTOR 4 B07
resource LED_STRIP 1 A08
resource SERIAL_TX 1 A09
resource SERIAL_TX 2 A02
resource SERIAL_RX 1 A10
resource SERIAL_RX 2 A03
resource I2C_SCL 1 B08
resource I2C_SDA 1 B09
```

These are the pins that you have wired to your flight hardware.

# Flash Rotorflight Firmware

Now [flash the Rotorflight firmware](Installing-Rotorflight-Firmware).

Next, load the default settings for your FC from the previous step. In the Configurator, go to the *CLI* tab, click *Load from File* and select your dump file. Click on *Execute*. Some errors will be given since Rotorflight isn't Betaflight. Ignore and type `save`.

# Resource Assignment

Now you must set up your resources for your FC. See [Resource Assignment]. First, clear the resources we are going to use using the *CLI* tab:

```
resource LED_STRIP 1 NONE
resource I2C_SCL 1 NONE
resource I2C_SDA 1 NONE
resource SERIAL_RX 1 NONE
resource SERIAL_RX 2 NONE
resource SERIAL_TX 1 NONE
resource SERIAL_TX 2 NONE
```

Now add the resources we have wired up:

```
resource MOTOR 1 B04
resource MOTOR 2 B05
resource SERVO 1 A08
resource SERVO 2 B08
resource SERVO 3 B09
resource SERIAL_TX 2 A02
resource SERIAL_RX 1 A10
```

Enable DMA for motors and ADC, and set up timers:

```
timer B04 AF2
# pin B04: TIM3 CH1 (AF2)
timer B05 AF2
# pin B05: TIM3 CH2 (AF2)
timer B08 AF2
# pin B08: TIM4 CH3 (AF2)
timer B09 AF2
# pin B09: TIM4 CH4 (AF2)
timer A08 AF1
# pin A08: TIM1 CH1 (AF1)

dma ADC 1 0
# ADC 1: DMA2 Stream 0 Channel 0
dma pin B04 0
# pin B04: DMA1 Stream 4 Channel 5
dma pin B05 0
```

Finally, this board does not support Bitbang, so it must be disabled:

```
set dshot_bitbang = OFF
```

**Now you must save your config:**

```
save
```

# Continue Configuring Rotorflight

At this point you may proceed with configuring Rotorflight as normal. You will want to pay attention to the following options in the *Configuration tab*:

* Give the heli a *Craft name*. 
* Enable the features *Governor* and *RPM Filter* and disable the others.
* Set *PID loop frequency* to *4.00 kHz*. 
* Set *First GYRO* to *CW 180*.
* Set the Roll/Pitch/Yaw degrees based on how you have mounted the FC. The default orientation is with the USB on top and the battery wires at the rear. For the suggested orientation above, you must set Yaw = 90°.