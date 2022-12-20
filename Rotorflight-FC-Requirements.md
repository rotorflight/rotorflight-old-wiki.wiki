This page collects the hardware requirements for an FC design for Rotorflight.

## Peripherals

The following peripherals are required:

- Gyro & ACC (SPI)
- Barometer (I2C)
- Blackbox (flash or SD card)
- A power LED (on 3.3V)
- Two LEDs on GPIOs
- 5V regulator for external peripherals


## Connections

A helicopter Flight Controller typically have two kinds of connectors. The servo and motor connectors are on 3-pin headers, with 6V-8.4V power on the center pin. The power is usually provided by the BEC in the ESC. The other connectors are usually UARTS or multi-function connectors, with 5V power. Most commonly these are JST type connectors (XH,PA,GH,etc).

It is also very common to have the motor/servo headers on one end of the FC, and the other connectors on the other.
This helps to understand that the other side has BEC (>6V) voltage, and the other side has 5V.


## Cyclic Servos

Three servos are required for cyclic.

The servo pins should be selected so that they are on the same timer.
DMA is not required for servos, but the pins should have it available if anybody wants to use them for motors.

The servo header is a standard 3-pin JST. It's common to have all servo headers side-by-side, as a 3x3 or 4x3 block.

## Tail servo / Tail ESC (motor)

The tail servo pin should be selected so that it can be configured to the same timer as the cyclic servos,
or on another timer for motor use. For motor use, DMA must be available without conflicts.

## Main ESC/motor

Main ESC/motor pin should be selected so that it can be configured to the same timer as the tail ESC/motor.
The ESC/motor pins must have DMA available without conflicts.

The ESC/motor header is a 3-pin JST.

## ESC telemetry

The ESC telemetry pin can be any UART Rx.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, and a timer input.

The alternatives for the main ESC + telemetry headers are:

- 2x3 GND-VX-PWM and GND-VX-TELE/RPM
- 1x3 GND-VX-PWM + telemetry on a generic UART socket

## RPM input

The RPM input requires a free timer. The timer can't be shared with other functions.

This is the same requirement as the LED strip has on Betaflight FCs.

A 32-bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers.


## UARTs

It is preferable to have as many UARTs available as possible.

The physical connector can be (for example) JST GH with 4 pins [GND, 5V, RX, TX]

If possible, one of the UART headers can be a shared UART/I2C header.

## DSM

Spektrum DSM can't be connected to a standard UART socket, as it requires 3.3V.
The DSM socket is standardised.

This is optional, as most people use Rotorflight with other Rx systems.

## LED STRIP

Led strip is optional, but a nice-to-have feature.

It can be provided on a multi-function JST header, with the pin selected so that it can be used as LED-STRIP, CAMERA-CONTROL, RPM input, extra servo or motor, etc.

The physical connector could be a 3-pin JST, with GND-5V-SIGNAL.

## Buzzer

Lots of conditions are indicated with a buzzer beep. It would be very advantageous to have a built-int buzzer, or a socket for an external buzzer.

## SWD

It is preferred to have SWD pins PA13 and PA14 exposed on test pads, along with GND and +3.3V pads.

## DFU button

There MUST be a bootloader DFU button on the PCB, preferably usable without opening any cases etc.

## VX Power Bus

The servos are powered from the BEC, which can be a separate device, or part of the main ESC.
On really small helis, the BEC can be in the FC too, or everything can be powered directly from a 1S battery.

Larger ESCs usually have two three-way wires, GND-VX-PWM and GND-VX-TELE, for doubling the current capacity from the BEC.
Smaller ESCs can have GND-VX-PWM and TELE, or just GND-PWM-TELE.

The ESC headers and servo headers are usually side-by-side, with the center (VX) pins connected.
Typically the VX power is not used for anything else, as powering the servos makes it rather noisy and unreliable.

If the VX power is used for powering the FC, care must be taken to protect the FC from voltage spikes and noise.

For very large helis, it may be reasonable to have an extra connector (XT30) for the VX power input.
