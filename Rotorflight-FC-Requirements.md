This page collects the hardware requirements for a Flight Controller design for Rotorflight.

## General

Rotorflight is based on Betaflight, and thus has the same basic requirements for the hardware.

Please read the Design Guidelines for [Betaflight](https://github.com/betaflight/betaflight/blob/master/docs/Manufacturer%20Design%20Guidelines.md)
first.

## Features

The following features and peripherals are mandatory:

- Gyro & ACC
- Barometer
- Blackbox (flash chip or SD card)
- Indicator LEDs (Power, GPIOs)
- DFU button
- USB socket
- Regulated +5V for external devices (GPS, Compass, LED strips, etc.)
- Voltage sensor (ADC) for Vx and +5V

Optional peripherals and features:

- Buzzer (onboard or external)
- Extra voltage/current sensors (ADC)


## Connectors

A helicopter Flight Controller typically have two kinds of connectors. The servo and motor connectors are on 3-pin JST headers, with 6V-8.4V power on the center pin. The power is usually provided by a BEC in the ESC. The other connectors are usually UARTs or multi-function connectors, with 5V power. Most commonly these are JST type connectors (XH,PA,GH,etc).

It is also very useful to have the motor/servo headers on one end of the FC, and the other connectors on the other.
This helps to remember that the other side has BEC (>6V) voltage, and the other side has 5V.

## Servo and Motor Outputs

### Cyclic Servos

Three servos are required for cyclic.

The servo pins should be selected so that they are _on the same timer_.
DMA is not required for servos, but the pins should have it available for future use.

The servo header is a standard 3-pin JST. It's common to have the cyclic servo headers side-by-side, as a 3x3 block.

### Tail servo / ESC

The tail servo pin should be selected so that it is on a different timer than the cyclic servos. For ESC/motor use, DMA must also be available without conflicts (refer to BF documentation).

The tail servo / ESC header is a 3-pin JST.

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


### UARTs

It is preferable to have as many UARTs available as possible.

The physical connector should be  4 pin JST-GH [GND, 5V, RX, TX]

### Receiver

Typically, any of the UART connectors can be used for connecting the receiver.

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

### LED STRIP

The LED strip requires a GPIO pin with a timer and DMA capability.

It can be provided on one of the multi-function headers.

### Buzzer

Lots of conditions are indicated with a buzzer beep.

The buzzer can be controlled by a plain GPIO, or a PWM (servo) output.

A buzzer can be connected to any one of the multi-function headers.


## Other Features

### SWD

It is preferred to have SWD pins PA13 and PA14 exposed on test pads, along with GND and +3.3V pads.

### DFU button

There MUST be a bootloader DFU button on the PCB, accessible _without_ opening the FC case.

## Power

### Power Domains

Most internal components require 3.3V power. It is preferred to have a separate regulator for the devices (sensors) that are sensitive to noise.

The system is usually powered from a VX Power bus, but a small heli version could be powered directly from the battery. If the FC has a 5V LDO, the minimum voltage for the VX bus is likely around 6V.

### VX Power Bus

The servos are powered from the BEC, which can be a separate device, or part of the main ESC.

On really small helis, the BEC can be integrated in the FC, or everything can be powered directly from a 1S battery.

Larger ESCs usually have two three-way wires, for doubling the current capacity from the BEC.

For very large helis, it may be reasonable to have an extra connector (XT30) for the VX power input.


