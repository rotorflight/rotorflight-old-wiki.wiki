This page collects the hardware requirements for a Flight Controller design for Rotorflight.

## General

Rotorflight is based on Betaflight, and thus has the same basic requirements for the hardware.

Please read the Design Guidelines for [Betaflight](https://github.com/betaflight/betaflight/blob/4.4.0-RC5/docs/Manufacturer%20Design%20Guidelines.md)
first.

## Features

The following features and peripherals are mandatory:

- Gyro & ACC
- Blackbox (flash chip or SD card)
- Indicator LEDs (Power, GPIO)
- DFU button
- USB socket
- Regulated +5V for external devices (RPM sensor, GPS, Compass, LED strips, etc.)
- Voltage sensor (ADC) for Vx and +5V

Optional peripherals and features:

- Barometer
- Extra voltage/current sensors (ADC)


## Connectors

A helicopter Flight Controller typically have two kinds of connectors. The servo and motor connectors are on 3-pin JST headers, with 6V-8.4V power on the center pin. The power is usually provided by a BEC in the ESC. The other connectors are usually UARTs or multi-function connectors, with 5V power. Most commonly these are JST type connectors (XH,PA,GH,etc).

It is also very useful to have the motor/servo headers on one end of the FC, and the other connectors on the other.
This helps to remember that the other side has BEC (>6V) voltage, and the other side has 5V.

## Servo and Motor Outputs

### Cyclic Servos

Three servos are required for cyclic. The example design also has a pin for the cyclic fourth servo.

The servo pins should be selected so that they are _on the same timer_.
DMA is not required for servos, but the pins should have it available for future use.

The servo header is a standard 3-pin JST. It's common to have the cyclic servo headers side-by-side, as a 3x3 block.

### Tail servo / ESC

The tail servo pin should be selected so that it is on a different timer than the cyclic servos. For ESC/motor use, DMA must also be available without conflicts (refer to BF documentation).
The pin and timer selection should allow BITBANG DSHOT.

The tail servo/ESC header is a 3-pin JST.

### Main ESC

Main ESC/motor pin should be selected so that it can be configured to the same timer as the tail ESC/motor.
The ESC/motor pins must have DMA available without conflicts. The pin and timer selection should allow BITBANG DSHOT.

The ESC/motor header is a 3-pin JST.

### ESC telemetry / RPM

The ESC telemetry pin can be an Rx on any UART.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, and a timer input.

The RPM input requires a free timer. The timer can't be shared with other functions.
Only one RPM input can be connected to any one timer.

A 32-bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers.

The ESC telemetry/RPM header is a 3-pin JST, usually next to the main ESC header:


## AUX Connections

The AUX connection headers are for any extra peripherals.

The AUX headers are primarily for UARTs, but because of the STM32 flexibility, they can be configured for other functions too.

Possible functions for the AUX headers are:

- UART
- I2C
- RPM input
- LED strip
- Extra PWM (servo) output
- Extra Dshot (motor) output
- Camera control
- Voltage measurement (ADC)

The physical connector should be 4-pin JST-GH [GND, 5V, RX, TX], or other JST style polarised connector.


### UARTs

It is preferable to have as many UARTs available as possible.


### Receiver

Typically, any of the UART connectors can be used for connecting the receiver.

If a dedicated receiver port is preferred, any one of the UARTs can be used for that.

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

### Boot/DFU button

There MUST be a bootloader DFU button on the PCB, accessible _without_ opening the FC case.

### SWD

It is preferred to have SWD pins PA13 and PA14 exposed on test pads on the PCB, along with GND and +3.3V pads.


## Power

### Power Domains

Most internal components require 3.3V power. It is preferred to have a separate regulator for the devices (sensors) that are sensitive to noise.

The system is usually powered from a VX Power bus, but a small heli version could be powered directly from the battery. If the FC has a 5V LDO, the minimum voltage for the VX bus is likely around 6V.

### Servo Power / VX

The servos are powered from the BEC, which can be a separate device, or part of the main ESC.

On really small helis, the BEC can be integrated in the FC, or everything can be powered directly from a 1S battery.

Larger ESCs usually have two pairs of BEC power wires, for doubling the current capacity. The FC should have power inputs for both.

For very large helis, it may be reasonable to have a separate connector (XT30) for the VX power input.


## AN EXAMPLE FC DESIGN


### Servos and Motors

JST 3-pin headers pointing outwards, all with VX power.

| Pin1 | Pin2 | Pin3 | Resource |
| ---- | ---- | ---- | -------- |
| GND  | VX   | S1   |  PB4     |
| GND  | VX   | S2   |  PB5     |
| GND  | VX   | S3   |  PB0     |
| GND  | VX   | TAIL |  PB3     |
|      |      |      |          |
| GND  | VX   | ESC  |  PB6     |
| GND  | VX   | RPM/TELE |  PA3 |
| GND  | VX   | RPM/RX   |  PA2 |



### AUX Connectors

JST GH 4-pin connectors, pointing upwards. Up to 6 connectors.

| Pin1 | Pin2 | Pin3 | Pin4 | Resource  | Notes                     |
| ---- | ---- | ---- | ---- | --------- | ------------------------- |
| GND  | 5V   | RX3  | TX3  | PC10/PC11 | Receiver ELRS,CRSF,S.Port |
| GND  | 5V   | RX4  | TX4  | PA0/PA1   | UART / RPM / ADC          |
| GND  | 5V   | RX6  | TX6  | PC6/PC7   | UART / Bluetooth/logging  |
| GND  | 5V   | RX1  | TX1  | PA9/PA10  | UART / LEDs               |


JST GH 6-pin connector for GPS.

| Pin1 | Pin2 | Pin3 | Pin4 | Pin5 | Pin6 | Resource           |
| ---- | ---- | ---- | ---- | ---- | ---- | ------------------ |
| GND  | SDA2 | SCL2 | TX5  | RX5  | 5V   | PB11,PB10,PC12,PD2 |


### Resource Allocation

The STM32 pin selection and resoure allocation could be done like this.

| Function      | PIN    | ALT1    | ALT2   | ALT3   | Notes              |
| ------------- | ------ | ------- | ------ | ------ | -------------------|
| Servo1        | PB4    |
| Servo2        | PB5    |
| Servo3        | PB0    |
| Servo4        | PB1    |||| Optional: Fourth cyclic servo |
| Tail          | PB3    |||| Tail servo or ESC |
| Motor1        | PB6    |||| Main motor |
| Motor2        | PB7    |||| Optional: Second motor |
|               |        |
| UART1 Tx      | PA9    | T1Ch3 ||| LEDs, Camera Control, PWM |
| UART1 Rx      | PA10   | T1Ch2 ||| LEDs, Camera Control, PWM |
| UART2 Tx      | PA2    | T2Ch3 | T5Ch3 | ADC2 | RPM, ADC, LEDs |
| UART2 Rx      | PA3    | T2Ch4 | T5Ch4 | ADC3 | RPM, ADC, LEDs |
| UART3 Tx      | PB10   | I2C2  | T2Ch3 || Compass, RPM, LEDs |
| UART3 Rx      | PB11   | I2C2  | T2Ch4 || Compass, RPM, LEDs |
| UART4 Tx      | PA0    | T2Ch1 | T5Ch1 | ADC0 | RPM, ADC, LEDs |
| UART4 Rx      | PA1    | T2Ch2 | T5Ch2 | ADC1 | RPM, ADC, LEDs |
| UART5 Tx      | PC12   |||||
| UART5 Rx      | PD2    |||||
| UART6 Tx      | PC6    |||||
| UART6 Rx      | PC7    |||||
|               |        |
| LED STRIP     | PA8    |||| Optional: dedicated LED strip |
|               |        |
| NSS1          | PA4    |||| Gyro SPI NSS |
| SCK1          | PA5    |||| Gyro SPI SCK |
| MISO1         | PA6    |||| Gyro SPI MISO |
| MOSI1         | PA7    |||| Gyro SPI MOSI |
| GEXTI         | PB2    |||| Gyro INT |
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
| ADC3          | PC2    |||| Optional: Vx current sensor |
| ADC4          | PC3    |||| Optional: 5V current sensor |
| ADC5          | PC4    |||| Extra ADC input |
|               |        |
| BEEPER        | PC13   |||| Optional: buzzer |
| LED1          | PC14   |||| Green status LED1 |
| LED2          | PC15   |||| Red status LED2 |
|               |        |
| USB DM        | PA11   |||| USB data- |
| USB DP        | PA12   |||| USB data+ |
|               |        |
| SWDIO         | PA13   |||| Debugger test pad |
| SWCLK         | PA14   |||| Debugger test pad |
|               |        |
| Free          | PA1    |
| Free          | PB2    |
| Free          | PC8    |
| Free          | PC9    |
| Free          | PC10   |
| Free          | PC11   |
| Free          | PC12   |||| Free if Tx5 not used |
| Free          | PC13   |||| Free if Beeper not used |
|               |        |
