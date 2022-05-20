The Teeny F4 Pro is an F405 based FC that runs on 1S or 2S. It is a 16x16mm mounting pattern.

![TeenyF4 Specifications](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-Specs.png)

# Assignment Options
There are two assignment options for the TeenyF4Pro. Motorized Tail (MT) and Servo Tail (ST). Load the OMNIBUSF4ST while flashing and then load the Motorised tail or Variable tail configuration shown below. 

## AIRB-TEENYF4PRO(MT)

Motorized Tail option
 
[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(MT).png" width=390></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(MT).png)

Download the file below and [Load config file](https://github.com/rotorflight/rotorflight/wiki/Back-up-and-restore#loadrestore-config) to configure the servos and motors for the Motorised tail option.

[JHEMCU GF16(MT) config file](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/Teeny-F4-Pro/TEENYF$PRO(ST).config)

~~~
# Servo Tail (ST) ####################################################
# remove resources
resource LED_STRIP 1 NONE
resource MOTOR 4 NONE
resource MOTOR 1 NONE
resource MOTOR 2 NONE
resource MOTOR 3 NONE

# resources											
resource MOTOR 1     B06											
resource MOTOR 2     NONE											
resource SERVO 1     B00											
resource SERVO 2     B01											
resource SERVO 3     A03											
resource SERVO 4     A02											
set tail_rotor_mode = VARIABLE											

# timers
timer  B06   AF2              # M1 - pin B06: TIM4 CH1 (AF2)
timer  A02   AF2              # M2/S4 - pin A02: TIM5 CH3 (AF2)
timer  B00   AF2              # S1 - pin B00: TIM3 CH3 (AF2)
timer  B01   AF2              # S2 - pin B01: TIM3 CH4 (AF2)
timer  A03   AF1              # S3 - pin A03: TIM2 CH4 (AF1)

# dma
dma pin B06 0                 # M1 - 0: DMA1 Stream 0 Channel 2
dma pin A02 0                 # M2/S4 -  0: DMA1 Stream 0 Channel 6
dma pin B00 0                 # S1 - 0: DMA1 Stream 7 Channel 5
dma pin B01 0                 # S2 - 0: DMA1 Stream 2 Channel 5
dma pin A03 0                 # S3 - 0: DMA1 Stream 7 Channel 3
######################################################################
~~~


## AIRB-TEENYF4PRO(MT)

Servo Tail option
 
[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(ST).png" width=390></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/TEENYF4PRO(ST).png)

~~~
# Servo Tail (ST) ####################################################
# remove resources
resource LED_STRIP 1 NONE
resource MOTOR 4 NONE
resource MOTOR 1 NONE
resource MOTOR 2 NONE
resource MOTOR 3 NONE

# resources
resource MOTOR 1     B06
resource MOTOR 2     A02
resource SERVO 1     B00
resource SERVO 2     B01
resource SERVO 3     A03
set tail_rotor_mode = MOTORIZED

# timers											
timer  B06   AF2              # M1 - pin B06: TIM4 CH1 (AF2)
timer  A02   AF2              # M2/S4 - pin A02: TIM5 CH3 (AF2)
timer  B00   AF2              # S1 - pin B00: TIM3 CH3 (AF2)
timer  B01   AF2              # S2 - pin B01: TIM3 CH4 (AF2)
timer  A03   AF1              # S3 - pin A03: TIM2 CH4 (AF1)

# dma											
dma pin B06 0                 # M1 - 0: DMA1 Stream 0 Channel 2
dma pin A02 0                 # M2/S4 - 0: DMA1 Stream 0 Channel 6
dma pin B00 0                 # S1 - 0: DMA1 Stream 7 Channel 5
dma pin B01 0                 # S2 - 0: DMA1 Stream 2 Channel 5
dma pin A03 0                 # S3 - 0: DMA1 Stream 7 Channel 3
######################################################################
~~~

# Teeny-F4-Pro hardware configuration settings


The AIRB-TEENYF4PRO(MT) and AIRB-TEENYF4PRO(ST) custom defaults are located in the [[custom defaults repository | https://github.com/rotorflight/rotorflight-targets/tree/master/configs]]. Select the AIRB-TEENYF4PRO(MT) or AIRB-TEENYF4PRO(ST) board from the dropdown before flashing rotorflight. After loading "load custom defaults" to configure your hardware (e.g. Servo pins, motor pins, timers, DMA etc).    

# Teeny-F4-Pro Configuration Examples
## K110 
The teeny F4 Pro has been used on a K110 helicopter using a HAKRC 10Ax4 ESC and servo top hat ([See Servo Wiring](Servo-Wiring)). The ESC is BLheli_S so [Bidirectional DSHOT](Bidirectional-Dshot) is configured with Bluejay ESC firmware. The configuration Diff file for this helicopter is located in the [[Examples repository| https://github.com/rotorflight/rotorflight/tree/master/examples/contrib]].
   
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-1.jpg" width=390 align=right>
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-2.jpg" width=390 align=center>
<img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Boards/TeenyF4pro/Teeny-F4-Pro-3.jpg" width=390 align=left>


