# :exclamation: This page is outdated
### Rotorflight Wiki is replaced by [www.rotorflight.org](https://www.rotorflight.org/).
***

For smaller builds you will probably choose to use a flight controller designed for quadcopters. These offer a great deal of features, and due to the popularity of drone racing, they are usually lightweight and very low cost. This makes them ideal for use in helicopters, with the exception that wiring them up can be fiddly. The most difficult part is usually wiring up the servo bus, as you will want to create something that accepts your existing servo connectors while also being wired to different control outputs AND power.

# Servo Numbering

Below is a quick reference to how different swashplate types are numbered. This is useful when wiring and plugging in your servos. Care should be taken to understand which servo output is identified as what Servo. This information can be learned from the Target Builder used in the upcoming steps to configure your flight controller.

## 120deg / 135deg / 140deg 3-servo CP swash

![120deg_swash_plate_3_servo_config.png](https://github.com/rotorflight/rotorflight-old-wiki/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/120deg_swash_plate_3_servo_config.png)

## 90deg 3-servo CP swash

![90deg_swash_plate_3_servo_config.png](https://github.com/rotorflight/rotorflight-old-wiki/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_3_servo_%20config.png)

## 90deg 4-servo CP swash

![90deg_swash_plate_4_servo_config.png](https://github.com/rotorflight/rotorflight-old-wiki/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_4_servo_%20config.png)

## 90deg 2-servo FP swash

![90deg_swash_plate_2_servo_config.png](https://github.com/rotorflight/rotorflight-old-wiki/blob/bac6da7244f72284dcdcdf5a99d0fbb8b6ffe470/images/90deg_swash_plate_2_servo_%20config.png)

# Wiring Loom

The most straightforward option using on-hand materials is to create a wiring loom:

<img alt="Servo wiring loom" src="/rotorflight/rotorflight-old-wiki/blob/master/images/servo-loom.jpg" height="400" />

To create this you will need some sockets that can accept the connectors for your servos. For small helicopters these will be "PicoBlade" and for larger helicopters they will be 2.54mm pin headers, sometimes called "Futaba" or "DuPont" connectors.

If you do not have any connectors, you can remove them from your outgoing flight controller. To do this, plug a servo into the connector you want to remove. This will prevent the connector housing becoming soft and deforming. Underneath the board, apply enough solder so that you have drenched all three pins. First, press on the pins evenly from the bottom of the board with your soldering iron. Finally pull on the servo plug to remove the connector. **Be careful:** If you just try to pull on the plug without pushing the pins first, you will likely leave a pin behind on the board.

Next, using some hookup wire, solder wires to each of the control pins, as well as the power and ground pins. Connect all the power wires and solder into a single wire, then do the same for ground. Lastly you can connect your control wires to the servo outputs on your flight controller.

You may wish to use a cable tie to secure the loom together, alternatively you can carefully use CA to glue the connectors together and create a block.

# Rotorflight PCB's
Adapter board and Top hat PCB's make for a very tidy install. There are many PCB fabrication workshops throughout the world (an example is https://jlcpcb.com). The following designs are provided in Greber file format which generally can be loaded to the manufacturers website, viewed and purchased. 
 
## "Top Hat" PCB

<img alt="Top hat servo board" src="/rotorflight/rotorflight-old-wiki/blob/master/images/top-hat.jpg" height="400" />
<img alt="Top hat servo board" src="/rotorflight/rotorflight-old-wiki/blob/master/images/top-hat-wired.jpg" height="400" />

A neater way of accepting servo inputs is to use a "top hat" PCB designed for your application. There are a number available to be fabricated in different sizes. Please refer to the instructions in the linked repositories:

* 16x16mm, motorized tail: https://github.com/robhaswell/heli-servo-board-ghf13aio
* 20x20mm, motorized tail: https://github.com/robhaswell/heli-servo-board-20mm
* There is also a version with 5 servos and Futaba connectors, this can be printed with: https://github.com/robhaswell/heli-servo-board-20mm/blob/master/gerber-5-servos.zip

# Adapter boards
The following boards can all be found https://github.com/pkaig/rotorflight-boards.

## 16x16mm - 
This is a very compact board that has:
* 5x 3pin headers for the motor/servos
* 4 pin header for a receiver with telemetry
* 2 pin header for BEC
* Vbatt for flight pack voltage
<img alt="16x16mm, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_16mm_2.54/RF_16mm_V1.0.png" height="400" />
<img alt="16x16mm Top, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_16mm_2.54/RF_16mm_Top.png" height="250" />

## 20x20mm - Simple version
* 5x 3pin headers for the motor/servos
* 4 pin header for a receiver with telemetry
* 2 pin header for BEC
* Vbatt for flight pack voltage
* 2x 3pin headers for Aux signals such as Openlarger 
 <img alt="20x20mm - Simple, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_20mm_2.54%20-%20Simple/RF_20mm_Simple_V1.0.png" height="400" />
<img alt="20x20mm Simple Top, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_20mm_2.54%20-%20Simple/RF_20mm_Top.png" height="250" />

## 20x20mm -
* 5x 3pin headers for the motor/servos
* 4 pin header for a receiver with telemetry
* 2 pin header for BEC
* Vbatt for flight pack voltage
* 2x 3pin headers for Aux signals such as Openlarger
* 2x extra signals as required. Maybe GPS in future?
<img alt="20x20mm - pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_20mm_2.54/RF_20mm_V1.0.png" height="400" />
<img alt="20x20mm Top, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_20mm_2.54/RF_20mm_Top.png" height="250" />

## 30x30mm -
* 4x 3pin headers for the motor/servos
* M1 4 pin header with telemetry
* 4 pin header for a receiver with telemetry
* 2 hole header for XT30 for BEC.
* Vbatt for flight pack voltage
* 2x 4pin headers for full UARTS as required
* 2x 3pin headers

<img alt="30x30mm - pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_30.5mm/RF_30.5mm.png" height="400" />
<img alt="30x30mm Top, pin header" src="https://github.com/pkaig/rotorflight-boards/blob/main/RF_30.5mm/RF_30.5mm_Top.png" height="250" />

## Atomic Skull's breakout board with built-in 5V regulator
The main purpose of having a regulator on the PCB is to run a 2S\~6S or 3S\~6S FC reliably off a 5.5v\~8.4v ESC BEC or a receiver pack on an IC powered helicopter without risk of a brownout from low voltage. Basically it replaces the 5V switching regulator on the FC with a 1A ultra low dropout linear regulator that feeds the 5V line on the FC which in turn powers the 3.3v regulators that feed the gyro and MCU. On paper it's also less noisy than a switching regulator too.

Here's [a zip file with the gerbers and a comprehensive readme](https://github.com/rotorflight/rotorflight-old-wiki/raw/master/wiki/servo-breakout/servo-breakout-2.0-gerbers.zip).

<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/servo-breakout/servo-breakout-2.0-1.jpg" height="300" />
<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/servo-breakout/servo-breakout-2.0-2.jpg" height="300" />
