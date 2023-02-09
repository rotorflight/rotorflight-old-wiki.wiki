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
- BMP388

Other barometer models - like BMP390 - will be supported in the future.

### Blackbox Flash

The minimum flash size for the Blackbox is 1Gbit (128Mb x 8).

The supported SPI flash chips are:

- W25N01G

Larger flash chips - like W25N02 and W25N04 - will be supported in the future.

## Connectors

A helicopter Flight Controller typically have two kinds of connectors. The servo and motors are connected to standard 0.1" pin headers, with 6V-8.4V power on the center pin. The power is usually provided by a BEC in the ESC. The other connectors are usually UARTs or multi-function connectors, with 5V power. Most commonly these are JST type connectors (XH,PA,GH,etc).

It is also very useful to have the motor/servo headers on one end of the FC, and the other connectors on the other. This helps to remember that the other side has BEC (>6V) voltage, and the other side has 5V.

The standard "JR" style servo plugs are thicker than 0.1", usually 2.65mm. If more than 4 headers are located side by side, an extra gap of 0.5mm is required after every 4x3 header block. Otherwise the servo plugs will not fit in properly.

## Servo and Motor Outputs

### Cyclic Servos

Three servos are required for cyclic. The reference design also has a pin for the fourth cyclic servo, which can be a solder pad on the PCB.

The servo pins should be selected so that they are _on the same timer_.
DMA is not required for servos, but the pins should have it available for future use.

The servo header is a standard 0.1" pin header. It's common to have the cyclic servos side-by-side, as a 3x3 header block.

### Tail servo / ESC

The tail servo pin should be selected so that it is on a different timer than the cyclic servos. For ESC/motor use, DMA must also be available without conflicts (refer to BF documentation). The pin and timer selection must allow DShot BitBang.

### Main ESC

Main ESC/motor pin should be selected so that it is on a different timer than the tail motor/servo. The pin must have DMA available without conflicts. The pin and timer selection must allow DShot BitBang.

### ESC telemetry / RPM

The ESC telemetry pin can be an Rx on any UART.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, and a timer input, for example PA1 or PA3.

The RPM input requires a free timer. The timer can't be shared with other functions. Only one RPM input can be connected to any one timer.

A 32-bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers.

The RPM inputs require a overvoltage protection Zener diode, usually 5V1. Any pin header that has servo bus power (VX) and can act as an RPM input, must have the protection diode on the signal pin. This is due to a shortcoming in a commonly used HobbyWing RPM sensor.



## AUX Connections

The AUX connection headers are for any extra peripherals, including receivers.

The AUX headers are primarily for UARTs, but because of the STM32 flexibility, they can be configured for other functions too.

Possible functions for the AUX headers are:

- UART
- I2C
- RPM input
- LED strip
- Extra PWM (servo) output
- Extra DShot (motor) output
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

If a dedicated receiver port is preferred, UART3/4 on PC10/PC11 is the best choice due to its flexibility.

#### DSM

Spektrum DSM can't be connected to a UART socket, as it requires 3.3V.
The DSM socket is a JST-ZH with [3.3V GND DATA] pins.

The options for connecting a DSM receiver are:

- Provide a standard DSM socket
- Connect to a generic UART socket with 3.3V power (instead of 5V)
- Connect to a generic UART socket with an adapter, converting 5V to 3.3V

### Compass

An external compass connects to an I2C interface, which can be provided by one of the multi-function headers (UART/I2C/...)

Usually a compass is integrated into an external GPS unit.

Note! The external I2C can't be shared with the internal barometer, as this would not allow using that pin header for anything else than I2C.

### GPS

An external GPS connects to any of the UART (multi-function) headers.

If a GPS specific header is preferred, a 6-pin socket with [GND,SDA,SCL,TX,RX,5V] can be added (Pixhawk compatible).

### LED STRIP

The WS2812B LED strip requires a GPIO pin with a timer and DMA capability.

It can be provided on one of the multi-function header (shared with UART etc.)


## Other Features

### LEDs

At least one power LED and one indicator LED (GPIO) are mandatory.

Preferably, a two colour (green+red) indicator LED on two GPIO pins can be used.

### Boot/DFU button

There _must_ be a bootloader DFU button on the PCB, accessible _without_ opening the FC case.

### SWD

The SWD pins PA13 and PA14 must be exposed on test pads on the PCB, along with the GND and +3.3V pads.


## Power

### 3.3V

Two regulators are needed for 3.3V, one for the MCU and another one for the noise sensitive devices, like the gyro and the baro.

If the 3.3V is also used for DSM, it should be provided by the MCU regulator, which must be large enough for the extra current drawn by the DSM receiver.

The regulators should be fed from the VX power bus.

### 5V

A 5V power must be provided for the external devices.

The regulator should be able to provide at last 1A current, preferably 2A.

The regulator should be fed from the VX power bus. An LDO regulator is needed, as the VX voltage range is 6..8.4V.

### 4.5V USB Power

Some of the UART sockets may be powered from a 4.5V power bus, which is fed through diodes from both the 5V power and the USB power buses.

This is especially useful for the dedicated receiver socket, as it would allow setting up the system with with the USB power only.

### VX (BEC power)

The system is powered from the VX Power bus, which can be provided by a BEC or a 2S LiPo battery.

The VX power is fed into the FC via the ESC pin headers (Throttle, Telem, RPM).

Large ESCs usually have two or three pairs of BEC power wires, for increasing the current capacity. The FC should have input pins for all of them.

For very large helicopters, it may be reasonable to have a separate connector (XT30) for the VX power input.


## Miscellaneous Notes

### TIM1 and TIM8

DShot BitBang requires one "pacing" timer, either TIM1 or TIM8. In the design, one of them must be reserved for BitBang use.

One "pacing" timer channel and one DMA channel is required for each GPIO port (PA,PB,PC,PD) with motor pins. It is preferred to have all motor pins located on the same GPIO port, thus using only one timer and DMA channel.

### I/O Series Resistors

Some FBL gyros and drone FCs have series resistors on the signal lines.

__This is unnecessary, and will do more harm than good.__

The signal pins on the MCU shall be connected directly to the pin headers or connectors, without series resistors.

Some pins may require Zeners for over-voltage protection, though.


------

# ROTORFLIGHT REFERENCE DESIGN FOR F722

The following design is for STM32F722RET (64 pins LQFP).


### Servos and Motors

The servos and motors are connected to standard 0.1" pin headers, all with VX power.

| Pin1 | Pin2 | Pin3 | MCU Pin |
| ---- | ---- | ---- | ------- |
| GND  | VX   | S1   | PB0     |
| GND  | VX   | S2   | PB1     |
| GND  | VX   | S3   | PB4     |
| GND  | VX   | TAIL | PB3     |
|      |      |      |         |
| GND  | VX   | ESC  | PB6     |
| GND  | VX   | TELE/RPM |  PA3 |
| GND  | VX   | RPM/RX   |  PA2 |


The ESC pin headers are designed to accommodate all variations of traditional ESCs and drone ESCs.
The following combinations are possible:

| Type                  | Header1 (PB6)  | Header2 (PA3) | Header3 (PA2) | Example ESC                     |
| --------------------- | -------------- | ------------- | ------------- | ------------------------------- |
| Large heli ESC        | PWM + BEC      | Tele + BEC    | RPM + BEC     | Hobbywing Platinum V4 120A      |
| Small heli ESC        | PWM + BEC      | RPM + BEC     | Receiver⁶     | Hobbywing Platinum V3 50A       |
| BLHeli32 ESC          | DShot          | Telemetry     | BEC           | IFlight BLITZ E80               |      
| BlueJay ESC           | DShot          | BEC           | Receiver⁶     |                                 |


### AUX Connectors

The AUX connectors are 4-pin JST-GH.

| Pin1 | Pin2 | Pin3 | Pin4 | Resource  | Notes                      |
| ---- | ---- | ---- | ---- | --------- | -------------------------- |
| GND  | 5V   | RX3  | TX3  | PC10,PC11 | UART: ELRS,CRSF,S.BUS,S.Port,F.Port² |
| GND  | 5V   | RX4  | TX4  | PA0,PA1   | UART, RPM, ADC             |
| GND  | 5V   | RX6  | TX6  | PC6,PC7   | UART, CC, LEDS             |
| GND  | 5V   | RX1  | TX1  | PA9,PA10  | UART                       |


The GPS connector is 6-pin JST-GH (Pixhawk compatible).

| Pin1 | Pin2 | Pin3 | Pin4 | Pin5 | Pin6 | Resource             |
| ---- | ---- | ---- | ---- | ---- | ---- | -------------------- |
| GND  | SDA2 | SCL2 | TX5  | RX5  | 5V   | PB11,PB10,PC12,PD2   |


### Resource Allocation

| Function      | PIN    | ALT1   | ALT2   | ALT3   | ALT4   | Notes     |
| ------------- | ------ | ------ | ------ | ------ | ------ | ----------|
| Servo1        | PB4    | T3Ch1  |
| Servo2        | PB5    | T3Ch2  |
| Servo3        | PB0    | T3Ch3  |
| Servo4        | PB1    | T3Ch4  |||| Optional: Fourth cyclic servo¹ |
| Tail          | PB3    | T2Ch2  |||| Tail servo or motor |
| Motor1        | PB6    | T4Ch1  |||| Main motor |
| Motor2        | PB7    | T4Ch2  |||| Optional: Second motor¹ |
|               |        |
| UART1 Tx      | PA9    | TX1    | T1Ch2⁹ ||| LED strip |
| UART1 Rx      | PA10   | RX1    | T1Ch3⁹ ||| LED strip |
| UART2 Tx      | PA2    | TX2    | T5Ch3 | T9Ch1 | A2 | RPM, CPPM, ADC, LED strip⁵ |
| UART2 Rx      | PA3    | RX2    | T5Ch4 | T9Ch2 | A3 | RPM, CPPM, ADC, LED strip⁵ |
| UART3 Tx      | PC10   | TX3    | TX4 ||| Dedicated Receiver port² |
| UART3 Rx      | PC11   | RX3    | RX4 ||| Dedicated Receiver port² |
| UART4 Tx      | PA0    | TX4    | T5Ch1 | A0 || RPM, ADC, LED strip |
| UART4 Rx      | PA1    | RX4    | T5Ch2 | A1 || RPM, ADC, LED strip |
| UART5 Tx      | PC12   | TX5    |||| On dedicated GPS header |
| UART5 Rx      | PD2    | RX5    |||| On dedicated GPS header |
| UART6 Tx      | PC6    | TX6    | T8Ch1⁹ ||| LED strip, CC, PWM |
| UART6 Rx      | PC7    | RX6    | T8Ch2⁹ ||| LED strip, CC, PWM |
|               |        |
| SCL1          | PB8    | SCL1   |||| Internal baro |
| SDA1          | PB9    | SDA1   |||| Internal baro |
|               |        |
| SCL2          | PB10   | SCL2   | TX3 | T2Ch3 || External compass, UART3, PWM |
| SDA2          | PB11   | SDA2   | RX3 | T2Ch4 || External compass, UART3, PWM |
|               |        |
| NSS           | PA4    | NSS1   |||| Gyro SPI NSS |
| SCK           | PA5    | SCK1   |||| Gyro SPI SCK |
| MISO          | PA6    | MISO1  |||| Gyro SPI MISO |
| MOSI          | PA7    | MOSI1  |||| Gyro SPI MOSI |
| GEXT          | PA15   | EXTI   |||| Gyro INT |
|               |        |
| NSS           | PB12   | NSS2   |||| Flash SPI NSS |
| SCK           | PB13   | SCK2   |||| Flash SPI SCK |
| MISO          | PB14   | MISO2  |||| Flash SPI MISO |
| MOSI          | PB15   | MOSI2  |||| Flash SPI MOSI |
|               |        |
| ADC1          | PC0    | A10 |||| Vx voltage sensor⁷ |
| ADC2          | PC1    | A11 |||| 5V voltage sensor⁷ |
| ADC3          | PC4    | A14 |||| Optional: Gyro 3.3V sensor⁷ |
| ADC4          | PC2    | A12 |||| Optional: Vx current sensor⁸ |
| ADC5          | PC3    | A13 |||| Optional: 5V current sensor⁸ |
|               |        |
| LED STRIP     | PA8    | T1Ch1⁹ |||| Optional: Dedicated LED strip |
|               |        |
| BEEPER        | PC13   | GPIO |||| Optional: buzzer |
| LED1          | PC14   | GPIO |||| Green status LED³ |
| LED2          | PC15   | GPIO |||| Red status LED³ |
|               |        |
| USB DM        | PA11   | DM |||| USB data- |
| USB DP        | PA12   | DP |||| USB data+ |
|               |        |
| SWDIO         | PA13   | SWDIO |||| Debugger test pad⁴ |
| SWCLK         | PA14   | SWCLK |||| Debugger test pad⁴ |
|               |        |
| Free¹⁰        | PB2    |
| Free¹⁰        | PC8    |
| Free¹⁰        | PC9    |

¹ The optional motors and servos should have solder pads on the PCB.

² PC10/PC11 can be configured as UART3 or UART4, or a combination of RX3/TX4, allowing S.BUS and S.Port on the same socket. This is ideal for a dedicated receiver socket.

³ A dual colour LED is preferred.

⁴ For easy debugging, GND,3V3,SWDIO,SWCLK solder pads should be available on the PCB.

⁵ PA2/PA3 are ideal for a combined ESC telemetry / RPM / Receiver pin header block, for one-wire receivers. For two-wire (UART) receivers, PC10/PC11 is the best choice.

⁶ A receiver can be connected if ESC telemetry is not used. PA2 and PA3 also support CPPM receivers.

⁷ A voltage divider and a filter cap is needed on each ADC input.

⁸ A high side current sensor is preferred, like the INA139. Low side ground shunts should be avoided.

⁹ TIM1 can be used only if TIM8 is unused; and vice versa.

¹⁰ If space permits, all unused/free pins should have solder pads on the PCB.
