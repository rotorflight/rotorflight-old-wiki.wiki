## This page is a work in progress - PDK (23/09)

The Matek F411 WTE is an F411 based FC that runs on 2S to 6S. It is a wing type FC usually used for fixed wing aircraft. It has 2 motor outputs designed for individual external ESC's labeled S1 and S2. This controller has 2 onboard BEC's for onboard power as well as a select-able 5-6V 5A for powering the servos. This makes it ideal for 250 to 450 sized helicopters.  

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE-Specs.png" width=250 align=right></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE-Specs.png)

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/F411-WTE_Layout.png" width=250 align=right></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/F411-WTE_Layout.png)

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/F411-WTE_Layout2.png" width=250 align=right></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/F411-WTE_Layout2.png)

# Matek F411 WTE hardware configuration settings
The F411 WTE does not have a Betaflight target (only iNAV). This means you cannot select a target directly from the flashing dropdown. Instead please choose the processor STM32F411. After loading the firmware and reconnecting please load the Rotorflight config file 

# Assignment Options
There is only one layout required for this board as the tail motor and tail servo are assigned to different pins.

## Matek F411 WTE

#### Motorized Tail
<kbd>[<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE(MT).png" width=390>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE(MT).png)</kbd>

#### Servo Tail
<kbd>[<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE(ST).png" width=390>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/MatekF411_WTE/MatekF411_WTE(ST).png)</kbd>

Matek F411 WTE Examples
##    

