# :exclamation: This page is outdated
### Rotorflight Wiki is replaced by [www.rotorflight.org](https://www.rotorflight.org/).
***

The Matek F722 WPX is an F722 based FC that runs on 2S to 6S. It is a wing type FC usually used for fixed wing aircraft. It has 2 motor outputs designed for individual external ESC's. This controller has 2 onboard BEC's for onboard power as well as a select-able 5-6V 5A for powering the servos. This makes it ideal for 450 sized helicopters and above.  

[<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX-Specs.png">](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX-Specs.png)

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/F722-WPX_layout.jpg" width=250 align=right></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/F722-WPX_layout.jpg)

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/F722-WPX_Wiring.jpg" width=250 align=center></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/F722-WPX_Wiring.jpg)



# Matek F722 WPX hardware configuration settings
The F722-WPX uses the MTKS-MATEKF722WPX custom defaults. These are located in the [[custom defaults repository | https://github.com/rotorflight/rotorflight-targets/tree/master/configs]]. Select MTKS-MATEKF722WPX from the dropdown before flashing rotorflight. After loading "load custom defaults" to configure your hardware (e.g. Servo pins, motor pins, timers, DMA etc). 

# Assignment Options
There is only one layout required for this board as the tail motor and tail servo are assigned to different pins.

## Matek F722 WPX

#### Motorized Tail
<kbd>[<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX(MT).png" width=390>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX(MT).png)</kbd>

#### Servo Tail
<kbd>[<img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX(ST).png" width=390>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Boards/MatekF722_WPX/MatekF722_WPX(ST).png)</kbd>

Matek F722 WPX Examples
## 450 and larger 
. The configuration Diff file for this helicopter is located in the [[Examples repository| https://github.com/rotorflight/rotorflight-old-wiki/tree/master/examples/contrib]].
   

