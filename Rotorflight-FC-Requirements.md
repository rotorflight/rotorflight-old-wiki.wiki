This page collects the hardware requirements for FC design for Rotorflight.

## Cyclic Servos (3)

Three servos are required for cyclic.

The servo pins should be selected so that they are on the same timer.
DMA is not required for servos, but the pins should have it available if anybody wants to use them for motors.

The servo header is a 3-pin JST. It's common to have all servo headers side-by-side, as a 3x3 or 4x3 block.

## Tail servo / Tail ESC (motor)

The tail servo pin should be selected so that it can be configured to the same timer as the cyclic servos,
or on another timer for motor use.

The servo header is a 3-pin JST.

## Main ESC (motor)

Main motor pin should be selected so that it can be configured to the same timer as the tail motor.
The motor pins should have DMA available without conflicts.

The motor header is a 3-pin JST, or 4-pin with telemetry input.

## ESC telemetry

The ESC telemetry pin can be any UART Rx.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, or a Timer input. A 32bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers. For example, PA1 and PA3 are suitable pins.

Physically the telemetry pin can be the fourth pin on the motor JST header. Or on a separate 3-pin header.

Larger ESCs usually have two three-way wires, GND-VX-PWM and GND-VX-TELE, for doubling the current capacity from the BEC.
Smaller ESCs can have GND-VX-PWM and TELE, or just GND-PWM-TELE.

The alternatives for the main ESC header are:

- 1x4 GND-VX-PWM-TELE
- 2x3 GND-VX-PWM and GND-VX-TELE
- 1x3 GND-VX-PWM (telemetry on a generic UART socket)

## RPM input

The RPM input requires a free timer. The timer can't be shared with other functions.
This is the same requirement as the LED strip has on Betaflight FCs.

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

It can be provided on a multi-function port, with the pin selected so that it can be used as LED-STRIP, CAMERA-CONTROL, RPM input, extra servo or motor, etc.

The physical connector can be a 3-pin JST.

## SWD

It is preferred to have SWD pins PA13 and PA14 exposed on test pads, along with GND and +3.3V test pads.


## VX Power Bus

The servos are powered from the BEC, which can be a separate device, or be integrated in the ESC.

The ESC headers and servo headers are usually side-by-side, with the center (VX) pins connected.

It is also possible to have an extra connector (XT30) for the VX input, for large helis.


