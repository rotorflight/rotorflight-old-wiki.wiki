This page collects the hardware requirements for FC design for Rotorflight.

# Cyclic Servos (3)

Three servos are required for cyclic.

The servo pins should be selected so that they are on the same timer.

The servo header is a 3-pin JST.

# Tail servo / Tail motor

The tail servo pin should be selected so that it can be configured to the same timer as the cyclic servos,
or on another timer for motor use.

The servo header is a 3-pin JST.

# Main motor

Main motor pin should be selected so that it can be configured to the same timer as the tail motor.
The pin should have DMA available without conflicts.

The motor header is a 3 or 4 pin JST.

# ESC telemetry / RPM input

The ESC telemetry / RPM pin should be selected so that it can act as a UART Rx, or a Timer input.

Physically the pin can be the fourth pin on the motor JST header, or on a separate 3-pin JST header.


...TBC...
