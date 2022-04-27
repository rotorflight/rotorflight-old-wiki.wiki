## Feed Forward
> Feed forward is a control that is fed directly from your RC stick position. It does not go through the PID loop. The PID loop takes time to identify, control and minimise the error between your controllers setpoint (your stick position) and your helicopters actual feedback (gyro signal). This takes time (lag). The faster the gyro is able to track the setpoint the better. Feed forward says to the controller "I'm changing the command, change the output now" without waiting for the PID. Calibration of the feed forward term aims to make changes to the helicopter immediately so that the error seen by the PID loop is minimised. If the feed forward term is is too little, the integral term will have to increase to reach the setpoint. Too much feed forward and the gyro will overshoot the setpoint and the integral will have to wind back to match.  

Looking at the picture below showing a helicopter with zero feed forward configured (the blue like is flat). As it rolls one way then the other, the integral term (orange) has to wind up when rolling right and wind down when rolling left . This takes time and ultimately results in a slow laggy control. You can see this lag in the gyro signal (green) as it does not track the setpoint and is delayed. 

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_zero.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_zero.png)

### Method
1.  From a hover, roll the helicopter to one side (maybe 45 degrees) letting it fly a few meters before transitioning back the other way. Fly 10 or more transitions like this then do the same in the pitch direction.  

2.  It's time to look at your logs. I like to plot the following parameters for each axis, with separate graphs for pitch and roll. 

In this pic the feed forward has been increased from the original value of zero. The blue line (feed forward) is now providing some control. As the setpoint (yellow) increases, the integral (orange) also has to increase; however, it does not have to increase by quite as much as it did in the previous pic. The delay is also slightly reduced.  

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_lo.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_lo.png).

3.  Increase the feed forward and again fly as above. Recheck the logs. You may have to repeat several times. The pic below shows a reasonably flat level of integral as the heli rotates in both directions. As the setpoint is going up and down the integral does not have any tendency to move in relation to the setpoint. Integral is just moving around in a random way correcting for external influences (wind). There is very little lag and the gyro tracks very close to the setpoint. This means the Feed forward is tuned. 

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_ok.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_ok.png)

4.  Stop.. in the pic below you have gone too far. There is now too much feed forward and the helicopter is now rotating greater than the setpoint and the integral now has to wind in the reverse direction to correct. This can be shown by when the setpoint (yellow) goes up, the integral (orange) begins to reduce and conversely when the setpoint is going down the integral is increasing.    

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_hi.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Tuning/Feedforward_hi.png)


## Without Black Box Logger 
**(not sure we need this section??)**
Ok so you don't have a Black Box logger??? We do recommend getting hold of an [OpenLager](https://github.com/rotorflight/rotorflight/wiki/Blackbox-Logging); but, if you do not have any form of logger available you can try tuning the FF by feel. It is far from ideal though and will really only be a best guess. 

Generally speaking at low values of feed forward the helicopter will be very laggy and delayed. You will feel like you are chasing the helicopter around.  As feed forward is increased this lag will reduce and it will feel more direct and immediate. Too much and the helicopter may begin to feel "tippy".   

    