This page collects the hardware requirements for FC design for Rotorflight.

# Cyclic Servos (3)

Three servos are required for cyclic.

The servo pins should be selected so that they are on the same timer.

The servo header is a 3-pin JST.

# Tail servo / Tail motor

The tail servo pin should be selected so that it can be configured to the same timer as the cyclic servos,
or on another timer for motor use.

The servo header is a 3-pin JST. (or 4-pin with telemetry input)

# Main motor

Main motor pin should be selected so that it can be configured to the same timer as the tail motor.
The pin should have DMA available without conflicts.

The motor header is a 3-pin JST. (or 4-pin with telemetry input)

# ESC telemetry

The ESC telemetry pin can be any UART Rx.

If a combined ESC telemetry and RPM input pin is preferred, then the pin should be selected so that it can act as a UART Rx, or a Timer input. A 32 bit timer is preferred for the RPM input. TIM2 and TIM5 are such timers.

For example, PA1 and PA3 are suitable pins.

Physically the pin can be the fourth pin on the motor JST header, or on a separate 3-pin JST header.

# RPM input

The RPM input requires a free timer. It can't be shared with other functions.

# UARTs

It is preferable to have as many UARTs available as possible.

The physical connector can be (for example) JST GH with 4 pins [GND, 5V, RX, TX]


...TBC...
