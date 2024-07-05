# :exclamation: This page is outdated
### Rotorflight Wiki is replaced by [www.rotorflight.org](https://www.rotorflight.org/).
***

> ### The purpose of the governor is to maintain a constant headspeed regardless of flight inputs, flying conditions, battery voltage, external disturbances, etc.

In Rotorflight, the governor also provides other motor related features, like slow spoolup, autorotation control, battery voltage drop compensation, and fault detection and recovery.


## Governor Feature

The governor can be turned ON/OFF with the feature flag *GOVERNOR* from the **Configuration** Tab.

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_1.png" width=700></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_1.png) 

If the feature is disabled, all governor functions are disabled, and the `STABILIZED_THROTTLE` output, or `ST`, is taken from the receiver throttle channel.

## Governor Modes

Once the governor is enabled the Governor Features panel will be visible on the **Motors** Tab.

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_2.png" width=700></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_2.png)

The governor has multiple operating _modes_, each using a slightly different method for the throttle control in the PID loop. Select a mode from one of the values below.

- _OFF_ - The governor is disabled, and the stabilized throttle output `ST` is taken from the receiver throttle channel.

- _PASSTHROUGH_ - The governor does not control the headspeed, but provides all the aux functions, like slow spool up, autorotation bailout, and error recovery. In the _active_ state, the receiver throttle channel is directly passed through to the stabilized throttle output `ST`.

* _STANDARD_ - The governor is stabilizing the headspeed with a _standard_ PID control, similar to most ESCs. All aux functions are also active.

* _MODE1_ - Like _STANDARD_, but with collective/cyclic precompensation. This is similar to governors in most FBL systems.

* _MODE2_ - Like _MODE1_, but with battery voltage compensation. The PID loop does not need to react to battery voltage fluctuations, as it is taken into account outside the PID loop. This is usually **the best choice**. Can be used only if the battery voltage is connected to the FC.

## Governor Basic Settings

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_3.png" width=600></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_3.png)

In order to use the governor you must first configure the [ESC/Motor features](https://github.com/rotorflight/rotorflight-old-wiki/wiki/Setup-Motors#escmotor-features). This defines the motor telemetry (for RPM feedback) and gear ratios for your helicopter which lets the flight controller know how fast the rotor is spinning. 

* _Spoolup time_ - This is an acceleration limit (in seconds) used for spooling up. It sets the acceleration limit that is equivalent to total time for spooling up from zero to full headspeed. For example, with a value of 10 and full headspeed of 3000rpm, the main rotor would take 10s to reach 3000rpm.

* _Tracking time_ - Acceleration limit (in seconds) for normal operation. This occurs when the requested headspeed command changes while the governor is in the active state. This parameter limits the rpm change speed (acceleration). For example, when set to a value of 10 (which is 10s to ramp 0-100%). If hovering in Normal mode at 1500rpm (50% throttle) and then switching to Idl3 of 3000rpm (100% throttle) the Govenor would ramp over 5s. Typical value is 5..20.

* _Recovery time_ - Acceleration limit (in seconds) for error recovery. When the governor is recovering from lost headspeed or lost throttle signal, this is the max acceleration for the following (faster) spoolup.

* _Autorotation bailout time_ - Acceleration limit (in seconds) for autorotation bailout. When the governor is spooling up from autorotation, it is limiting the spoolup speed with this parameter. 

* _Autorotation timeout_ - In the _autorotation_ state, if high throttle returns before this timeout expires, the spoolup is done with bailout acceleration. After the expiration, the governor enters the _idle_ state, and any subsequent spoolup is slow.

* _Autorotation minimum entry time_ - Minimum flight time before Autorotation can be engaged.

* _Zero Throttle Timeout_ - When the throttle input (from receiver) goes to zero, the governor enters an intermediate state where it is waiting for the throttle to return. If the throttle returns before this timeout expires, the spoolup is done with the recovery acceleration. If the timeout expires, the governor enters _off_ state, and any future spoolup will be slow.

**NOTE!** The purpose of this feature is to allow fast spoolup in case the throttle cut (hold) is hit accidentally. If high throttle is returned very soon after, the heli will spool up quickly and hopefully keep on flying. Unit is 0.1s. Typical value is 5..50.

* _Headspeed Signal Timeout_ - If the headspeed rpm signal is lost, the governor enters an intermediate state where it is waiting for the rpm signal to return. If the signal returns before this timeout expires, the spoolup is done with the recovery acceleration. If the timeout expires, the governor enters the _idle_ state, and any future spoolup would happen with the default (slow) spoolup acceleration. Unit is 0.1s. Typical value is 5..50.

* _Headspeed Filter Cutoff [Hz]_ - The inputs to the governor must be clean from excess noise. The RPM input is filtered with a BIQUAD filter, with the frequency cutoffs set by these variables. 

* _Battery Voltage Filter Cutoff [Hz]_ - The inputs to the governor must be clean from excess noise. The Batery voltaege input is filtered with a BIQUAD filter, with the frequency cutoffs set by these variables.

* _TTA Filter Cutoff [Hz]_ - Filter to smooth the Yaw signal before it is used for the TTA function (Torque Tail Assist) 

## Governor Profiles Settings

These settings are set from the **Profiles** Tab. If desired, individual **Profiles** can be configured via the **Adjustments** Tab. This enables individual flight modes to have separate tuning and configuration set for each flight mode. (similar to 'Bank Switching').

[<kbd><img src="https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_4.png" width=600></kbd>](https://github.com/rotorflight/rotorflight-old-wiki/blob/master/wiki/Setup/Governor_4.png)

* _Full Headspeed_ - This is the highest headspeed that the governor would ever try to maintain, when the throttle input is at 100%.   

* _PID Master Gain_ - Master gain multiplier

* _P-Gain_ - Governor Proportional gain

* _I-Gain_ - Governor Integral gain

* _D-Gain_ - Governor Derivative gain

* _Feedforward-Gain_ - Governor Feedforward gain

* _Cyclic precompensation_ - Cyclic precompensation weight. Increasing the cyclic increases load on the rotor and causes it to slow down. This setting determines how much cyclic is mixed into the governor feedfoward. This helps the governor maintain the headspeed proactively (i.e. increase power to the motor so it does not slow down). Usually 20..100

* _Collective precompensation_ - Collective precompensation weight. Increasing the collective increases load on the rotor and causes it to slow down. This setting determines how much collective is mixed into the governor feedfoward. This helps the governor maintain the headspeed proactively (i.e. increase power to the motor so it does not slow down). Usually 20..100

## Governor throttle input ranges

With the governor, the transmitter throttle channel is controlling the governor, rather than the ESC directly.

Depending in which range the throttle value falls into, the governor will function differently.

#### THROTTLE < `min_check`

This throttle value indicates _throttle hold_ (throttle cut) condition. It's guaranteed that all motors are stopped immediately. The throttle output from the governor is guaranteed to be zero.

**NOTE!** Make sure your transmitter is sending a value lower than `min_check` when _throttle hold_ is activated.

**NOTE!** Throttle hold **SHOULD NOT** be used for autorotation.

#### `min_check` < THROTTLE < `1100us`

In this range, the governor is in _idle_ or _autorotation_ state, and the output is zero - the main motor is stopped. 

**NOTE!** Motorized tail is fully active in this range.

**NOTE!** If you want to perform autorotation with the main motor stopped, use this range!


#### `1100us` < THROTTLE < `1200us`

In this range, the governor is in _idle_ or _autorotation_ state, and the output is in 0% - 10%, increasing linearly through the range.

**NOTE!** Motorized tail is fully active in this range.

**NOTE!** If you want to perform autorotation with the main motor running, use this range!


#### `1200us` < THROTTLE < `2000us`

In this range, the governor is in _active_ state, and the requested rpm is 20%..100% of the `gov_headspeed`.


## Governor State

The governor internal state can be observed in the **blackbox log**. It is a good indication what the governor is trying to do.

* _OFF_ - The governor is disabled and the throttle output is zero.

* _IDLE_ - The governor is idle, because the input throttle is in the _idle_ range. The throttle ouput is as described above - 0..10%.

* _SPOOLING_UP_ - The input throttle has transitioned from low to high, and the governor is spooling up slowly.

* _ACTIVE_ - The governor has reached the target headspeed and is actively maintaining it.

* _LOST_THROTTLE_ - The throttle signal has suddenly dropped from high to low. If the throttle returns quickly, a recovery spoolup is performed. This state is for convenience, when the pilot accidentially hits throttle hold, and then realises the mistake.

* _LOST_HEADSPEED_ - The RPM input signal is lost. The governor will wait for a little while for the signal to return, before spooling down. It the signal returns quickly, a recovery spoolup is performed.

* _RECOVERY_ - The governor is performing a recovery spoolup after one of the conditiona above.

* _AUTOROTATION_ - The throttle has dropped from high to the autorotation range. The governor is expecting the throttle to return once the autorotation has been performed. Once the throttle return, the governor moves to the state below.

* _AUTOROTATION_BAILOUT_ - Throttle has returned while in _AUTOROTATION_ state, and the governor is performing a autorotation bailout.










