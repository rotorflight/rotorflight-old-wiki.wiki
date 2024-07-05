# :exclamation: This page is outdated
### Rotorflight Wiki is replaced by [www.rotorflight.org](https://www.rotorflight.org/).
***

The Teeny F4 Pro is an F405 based FC that runs on 1S or 2S. It is a 16x16mm mounting pattern.

![TeenyF4 Specifications](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-Specs.png)

# Assignment Options
The TeenyF4 uses the OMNIBUSF4ST Target. [Flash Rotorflight](https://github.com/rotorflight/rotorflight-old-wiki/wiki/Installing-Rotorflight-Firmware) using this target and select 'Load Custom Defaults' before applying the remapping files either Motorized Tail (MT) and Servo Tail (ST) shown below. 

## AIRB-TEENYF4PRO(MT)

Motorized Tail option
 
[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(MT).png" width=390></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(MT).png)

Download the file below and [Load config file](https://github.com/rotorflight/rotorflight-old-wiki/wiki/Back-up-and-restore#loadrestore-config) to configure the servos and motors for the Motorised tail option.

[TeenyF4(MT) config file](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(MT).config)

## AIRB-TEENYF4PRO(MT)

Servo Tail option
 
[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(ST).png" width=390></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(ST).png)

Download the file below and [Load config file](https://github.com/rotorflight/rotorflight-old-wiki/wiki/Back-up-and-restore#loadrestore-config) to configure the servos and motors for the Servo tail option.

[TeenyF4(ST) config file](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(ST).config)


# Teeny-F4-Pro hardware configuration settings


The AIRB-TEENYF4PRO(MT) and AIRB-TEENYF4PRO(ST) custom defaults are located in the [[custom defaults repository | https://github.com/rotorflight/rotorflight-targets/tree/master/configs]]. Select the AIRB-TEENYF4PRO(MT) or AIRB-TEENYF4PRO(ST) board from the dropdown before flashing rotorflight. After loading "load custom defaults" to configure your hardware (e.g. Servo pins, motor pins, timers, DMA etc).    

# Teeny-F4-Pro Configuration Examples
## K110 
The teeny F4 Pro has been used on a K110 helicopter using a HAKRC 10Ax4 ESC and servo top hat ([See Servo Wiring](Servo-Wiring)). The ESC is BLheli_S so [Bidirectional DSHOT](Bidirectional-Dshot) is configured with Bluejay ESC firmware. The configuration Diff file for this helicopter is located in the [[Examples repository| https://github.com/rotorflight/rotorflight-old-wiki/tree/master/examples/contrib]].
   
<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-1.jpg" width=390 align=right>
<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-2.jpg" width=390 align=center>
<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-3.jpg" width=390 align=left>


