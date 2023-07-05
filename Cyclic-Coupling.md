# An Initial Attempt in Theorizing Cross-Coupling Oscillation Between Roll and Pitch Axis on Miniature Radio Controlled Helicopters

# How to model the Cross Coupling

## The problem
When the helicopter experience high disturbance in the pitch axis, it would wobble to the roll axis. Similarly, when the helicopter experience disturbance in the roll axis, it would transfer to the pitch axis, but to a lesser degree.
<br /> <img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/coupling-analysis/The%20Coupling%20Effect.png" width="700">
(Thanks to Jonas for the picture)


## To explain the coupling

### Theory 1
It might be due to the fact that the rotor and motors are spinning disks. Due to gyroscopic precession, there must be some coupling between pitch and roll axis.

### Theory 2
The transient coupling is likely due to the change of phase lag of the main rotor during sudden change of roll/pitch rate. At high acceleration, the blades flex and introduce a much smaller phase lag (<90 degrees). 

## To explain the different magnitudes

### Theory 1
There is a large difference in inertia between pitch and roll axis.

### Theory 2
Tennis Racket theorem. The pitch axis is the second principal axis which is unstable.


## Proposed controller design

(TBD)




