This page collects the hardware requirements for a Flight Controller design for Rotorflight.

## General

Rotorflight is based on Betaflight, and thus has the same basic requirements for the hardware.

Please read the Design Guidelines for [Betaflight](https://github.com/betaflight/betaflight/blob/4.4.0-RC5/docs/Manufacturer%20Design%20Guidelines.md)
first.

## Features

The following features and peripherals are mandatory:

- Gyroscope & Accelerometer
- Blackbox (flash chip or SD card)
- Indicator LEDs (Power, GPIO)
- DFU button
- USB socket
- Regulated +5V for external devices (RPM sensor, GPS, Compass, LED strips, etc.)
- Voltage sensor (ADC) for Vx and +5V

Optional peripherals and features:

- Barometer
- Extra voltage/current sensors (ADC)


### Gyroscope & Accelerometer

The supported gyro&acc chips are:

- BMI270
- ICM42688P
- ICM20689
- ICM20602
- MPU6000

Other models are not supported.

### Barometer

The supported barometer chips are:

- DPS310
- BMP280

Other barometer models - like BMP388 and BMP390 - will be supported in the future.

### Blackbox Flash

The minimum flash size for the Blackbox is 1Gbit (128Mb x 8).

The supported SPI flash chips are:

- W25N01G

Larger flash chips - like W25N02 and W25N04 - will be supported in the future.

## Connectors

A helicopter Flight Controller typically have two kinds of connectors. The servo and motor connectors are on 3-pin JST headers, with 6V-8.4V power on the center pin. The power is usually provided by a BEC in the ESC. The other connectors are usually UARTs or multi-function connectors, with 5V power. Most commonly these are JST type connectors (XH,PA,GH,etc).

It is also very useful to have the motor/servo headers on one end of the FC, and the other connectors on the other.
This helps to remember that the other side has BEC (>6V) voltage, and the other side has 5V.

## Servo and Motor Outputs

### Cyclic Servos

Three servos are required for cyclic. The example design also has a pin for the fourth cyclic servo.

The servo pins should be selected so that they are _on the same timer_.
DMA is not required for servos, but the pins should have it available for future use.

The servo header is a standard 3-pin JST. It's common to have the cyclic servo headers side-by-side, as a 3x3 block.

### Tail servo / ESC

The tail servo pin should be selected so that it is on a different timer than the cyclic servos. For ESC/motor use, DMA must also be available without conflicts (refer to BF documentation).
The pin and timer selection should allow BITBANG DSHOT.

The tail servo/ESC header is a 3-pin JST.

### Main ESC

Main ESC/motor pin should be selected so that it is on a different timer than the tail motor/servo. The pin must have DMA available without conflicts. The pin and timer selection should allow BITBANG DSHOT.

The ESC/motor header is a 3-pin JST.

### ESC telemetry / RPM

The ESC telemetry pin can be an Rx on any UART.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, and a timer input, for example PA1 or PA3.

The RPM input requires a free timer. The timer can't be shared with other functions.
Only one RPM input can be connected to any one timer.

A 32-bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers.

The ESC telemetry/RPM header is a 3-pin JST, usually next to the main ESC header.


## AUX Connections

The AUX connection headers are for any extra peripherals, including receivers.

The AUX headers are primarily for UARTs, but because of the STM32 flexibility, they can be configured for other functions too.

Possible functions for the AUX headers are:

- UART
- I2C
- RPM input
- LED strip
- Extra PWM (servo) output
- Extra Dshot (motor) output
- Camera Control
- Voltage and current measurements (ADC)
- RSSI input
- External OSD
- Video Tx Control (VTX)

The physical connector should be 4-pin JST-GH [GND, 5V, RX, TX], or other JST style polarised connector.


### UARTs

It is preferable to have as many UARTs available as possible.


### Receiver

Typically, any of the UART connectors can be used for connecting the receiver.

If a dedicated receiver port is preferred, UART3/4 on PC10/PC11 is preferred due its flexibility.

#### DSM

Spektrum DSM can't be connected to a "standard" UART socket, as it requires 3.3V.
The DSM socket is standardised.

The options for connecting a DSM receiver are:

- Provide a standard DSM socket [3.3V, GND, DATA]
- Connect to a generic UART socket with 3.3V power (instead of 5V)
- Connect to a generic UART socket with an adapter, converting 5V to 3.3V

### Compass

An external compass connects to an I2C interface, which can be one of the multi-function headers (UART/I2C/...)

Usually a compass is integrated into an external GPS unit.

Note! The external I2C can't be shared with the internal barometer, as this would not allow using that pin header for anything else than I2C.

### GPS

An external GPS connects to any of the UART (multi-function) headers.

If a GPS specific header is preferred, a 6-pin socket with [GND,SDA,SCL,TX,RX,5V] can be added.
(Pixhawk compatible)

### LED STRIP

The LED strip requires a GPIO pin with a timer and DMA capability.

It can be provided on one of the multi-function header (shared with UART etc.)


## Other Features

### LEDs

At least one power LED and one indicator LED (GPIO) are mandatory.

Preferably, a two colour (green+red) indicator LED on two GPIO pins can be used.

### Boot/DFU button

There MUST be a bootloader DFU button on the PCB, accessible _without_ opening the FC case.

### SWD

It is preferred to have SWD pins PA13 and PA14 exposed on test pads on the PCB, along with GND and +3.3V pads.


## Power

### Power Domains

Most internal components require 3.3V power. It is preferred to have a separate regulator for the devices (sensors) that are sensitive to noise.

The system is usually powered from a VX Power bus, but a small helicopter version could be powered directly from the battery. If the FC has a 5V LDO, the minimum voltage for the VX bus is likely around 6V.

### Servo Power / VX

The servos are powered from the BEC, which can be a separate device, or part of the main ESC.

On really small helis, the BEC can be integrated in the FC, or everything can be powered directly from a 1S battery.

Larger ESCs usually have two pairs of BEC power wires, for doubling the current capacity. The FC should have power inputs for both.

For very large helis, it may be reasonable to have a separate connector (XT30) for the VX power input.

------

# ROTORFLIGHT REFERENCE DESIGN FOR F722

The following design is for STM32F722RET (64 pins LQFP).


### Servos and Motors

JST 3-pin "servo" headers, all with VX power.

| Pin1 | Pin2 | Pin3 | Resource |
| ---- | ---- | ---- | -------- |
| GND  | VX   | S1   |  PB0     |
| GND  | VX   | S2   |  PB1     |
| GND  | VX   | S3   |  PB4     |
| GND  | VX   | TAIL |  PB3     |
|      |      |      |          |
| GND  | VX   | ESC  |  PB6     |
| GND  | VX   | TELE/RPM |  PA3 |
| GND  | VX   | RPM/RX   |  PA2 |



### AUX Connectors

JST GH 4-pin connectors. Up to 6 connectors total.

| Pin1 | Pin2 | Pin3 | Pin4 | Resource  | Notes                      |
| ---- | ---- | ---- | ---- | --------- | -------------------------- |
| GND  | 5V   | RX3  | TX3  | PC10,PC11 | UART: ELRS,CRSF,S.Port     |
| GND  | 5V   | RX4  | TX4  | PA0,PA1   | UART, RPM, ADC             |
| GND  | 5V   | RX6  | TX6  | PC6,PC7   | UART, CC, LEDS             |
| GND  | 5V   | RX1  | TX1  | PA9,PA10  | UART                       |


JST GH 6-pin connector for GPS.

| Pin1 | Pin2 | Pin3 | Pin4 | Pin5 | Pin6 | Resource             |
| ---- | ---- | ---- | ---- | ---- | ---- | -------------------- |
| GND  | SDA2 | SCL2 | TX5  | RX5  | 5V   | PB11,PB10,PC12,PD2   |


### Resource Allocation

The STM32 pin selection and resoure allocation could be done like this.

| Function      | PIN    | ALT1    | ALT2   | ALT3   | Notes              |
| ------------- | ------ | ------- | ------ | ------ | -------------------|
| Servo1        | PB0    |
| Servo2        | PB1    |
| Servo3        | PB4    |
| Servo4        | PB5    |||| Optional: Fourth cyclic servo¹ |
| Tail          | PB3    |||| Tail servo or ESC |
| Motor1        | PB6    |||| Main motor |
| Motor2        | PB7    |||| Optional: Second motor¹ |
|               |        |
| UART1 Tx      | PA9    |
| UART1 Rx      | PA10   |
| UART2 Tx      | PA2    | T2Ch3 | T5Ch3 | ADC2 | RPM, ADC, LEDs⁵ |
| UART2 Rx      | PA3    | T2Ch4 | T5Ch4 | ADC3 | RPM, ADC, LEDs⁵ |
| UART3 Tx      | PC10   | TX4 ||| Dedicated Receiver port² |
| UART3 Rx      | PC11   | RX4 ||| Dedicated Receiver port² |
| UART4 Tx      | PA0    | T2Ch1 | T5Ch1 | ADC0 | RPM, ADC, LEDs |
| UART4 Rx      | PA1    | T2Ch2 | T5Ch2 | ADC1 | RPM, ADC, LEDs |
| UART5 Tx      | PC12   |
| UART5 Rx      | PD2    |
| UART6 Tx      | PC6    | T8Ch1 ||| LEDs, Camera Control, PWM |
| UART6 Rx      | PC7    | T8Ch2 ||| LEDs, Camera Control, PWM |
|               |        |
| SCL2          | PB10   | TX3 ||| Compass, UART3 |
| SDA2          | PB11   | RX3 ||| Compass, UART3 |
|               |        |
| NSS1          | PA4    |||| Gyro SPI NSS |
| SCK1          | PA5    |||| Gyro SPI SCK |
| MISO1         | PA6    |||| Gyro SPI MISO |
| MOSI1         | PA7    |||| Gyro SPI MOSI |
| GEXTI         | PA8    |||| Gyro INT |
|               |        |
| NSS2          | PB12   |||| FLASH SPI NSS |
| SCK2          | PB13   |||| FLASH SPI SCK |
| MISO2         | PB14   |||| FLASH SPI MISO |
| MOSI2         | PB15   |||| FLASH SPI MOSI |
|               |        |
| SCL1          | PB8    |||| Internal baro SCL |
| SDA1          | PB9    |||| Internal baro SDA |
|               |        |
| ADC1          | PC0    |||| Vx voltage sensor |
| ADC2          | PC1    |||| 5V voltage sensor |
| ADC3          | PC2    |||| Optional: Vx current sensor⁸ |
| ADC4          | PC3    |||| Optional: 5V current sensor⁸ |
| ADC5          | PC4    |||| Optional: Gyro 3.3V sensor  |
|               |        |
| BEEPER        | PC13   |||| Optional: buzzer |
| LED1          | PC14   |||| Green status LED³ |
| LED2          | PC15   |||| Red status LED³ |
|               |        |
| USB DM        | PA11   |||| USB data- |
| USB DP        | PA12   |||| USB data+ |
|               |        |
| SWDIO         | PA13   |||| Debugger test pad⁴ |
| SWCLK         | PA14   |||| Debugger test pad⁴ |
|               |        |
| Free⁹         | PA15   |
| Free⁹         | PB2    |
| Free⁹         | PC8    |
| Free⁹         | PC9    |

¹ The optional motors and servos should have solder pads on the PCB.

² PC10/PC11 can be configured as UART3 or UART4, or a combination of RX3/TX4, allowing S.BUS and S.Port on the same socket. This is ideal for a dedicated receiver socket.

³ A dual color LED is preferred.

⁴ For easy debugging, GND,3V3,SWDIO,SWCLK solder pads should be available on the PCB.

⁵ PA2/PA3 are ideal for a combined ESC telemetry / RPM / Receiver pin header block, for one-wire receivers. For two-wire (UART) receivers, PC10/PC11 is the best choice.

⁸ A high side current sensor is preferred, like IN139. Low side ground shunts should be avoided.

⁹ If space permits, all unused/free pins should have solder pads on the PCB.
