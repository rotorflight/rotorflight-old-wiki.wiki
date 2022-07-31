There has been lots of talk about creating a Flight Controller design especially for Rotorflight.

While this is a great idea, there are a few things to consider before firing up your favourite CAE tool.

## Background

One of the key targets of Rotorflight is the ability to use affordable drone flight controllers with helicopters.
Even with the current chip shortage, the market is saturated with fully loaded FCs with very little money.
All these FCs have far more features than a typical FBL gyro has.

Rotorflight is based on [Betaflight](https://github.com/betaflight), and thus can use most of the FCs designed for it.
By using the Betaflight hardware 'platform', Rotorflight project has been able to replace only the flight stabilisation and 
control features, while leaving the hardware drivers as-is. In fact, there are no hardware developers currently 
in the RF project. We simply don't do any hardware support at all. This allows us to dedicate our time to heli specific features.

## Issues with Drone FCs

The drone FCs are designed for multirotors, and thus are not an exact match for helicopter use.

Some work is needed to decide how the available pins are used (remapping) and generally 
how the FC and the whole helicopter is wired. This is more work than required with a typical FBL gyro.

Also, the drone FC form factor differs from a typical FBL gyro. Rather than having pin headers, they
usually just have solder pads. Some kind of adapter board or pin header is needed for connecting the 
servos and motors etc.

Finally, the FCs never come with a case, so finding or designing a case may be needed.


## Requirements for a heli FC

A new design for helicopters should consider these requirements:

- Pin headers for
  - 4 servos and motor(s)
  - receiver (4 pins needed with many modern receivers)
  - 2-3 UART headers for peripherals (Logger, GPS, Bluetooth)
  - I2C header (maybe shared with one of the UART headers above)
  - ESC telemetry (possibly an extra pin in the motor header)
  - RPM sensor header
  - Buzzer (highly suggested - lots of errors are indicated with beeps)
  - LED lights (Very nice to have)
  - ADC input header (measuring voltages and currents)
- Can run from external BEC or main battery
- SD Card or Flash chip for Blackbox
- Compatible with case or grommet mount
- PLUS all the usual stuff on every FC


## Compatibility

For a new FC design to be compatible with Rotorflight, it has to be supported by Betaflight.
Without going into the hardware details, this means using only components that have existing support in BF.
There is very little hope getting the Rotorflight project to add hardware support for any new components. 
We simply don't have the experience to do it.

For reference, Betaflight has a large database of [configuration files](https://github.com/betaflight/unified-targets) 
that detail the important hardware choices and configurations. The safest bet would be to use an existing configuration, 
and just design a new form factor around it.

## Target group

Rotorflight users are generally coming from two very different backgrounds: existing helicopter pilots, and multirotor pilots.
Understandably, heli pilots would compare Rotorflight FC to the existing commercial FBL gyros, while multirotor pilots
would compare to drone Flight Controllers, including Betaflight itself.

The existing FBL gyros are far simpler than drone FCs, and thus the expectation from heli pilots is likely a more basic design.
Likely no barometer, no compass, no GPS, no LED lights, no buzzers, etc. On the other hand, these features are standard in drone FCs.

Then there is the question about size. Many Rotorflight pilots are flying micros, like OMP M1 and M2. These would require a very small
flight controller, likely with integrated ESCs. On the other end, some people are using Rotorflight on 700 size helicopters, with 12S power systems and separate BECs, etc.

Evidently, one design really can't satisfy all these user groups and use cases.

Considering all this, the market for one specific design becomes even smaller.

## Pricing

If a new design are planned to be sold, there may be an issue with the pricing.

Nearly all multirotor flight controllers are manufactured in China. The fact is, it is not possible to compete with them, especially with very low volume products. Any new design, simple or not, would likely cost more than the existing China made flight controllers.

For any new FC design to be attractive, we think the price should not exceed $100 USD. The best Betaflight flight controllers fall into this price bracket. Like the superb Mateksys [H743-WLITE](http://www.mateksys.com/?portfolio=h743-wlite).


## Other advice

Electronics hardware design can be an error prone process. Lots of FCs in the market have had issues and bugs. Some of them are already on their third or fourth iteration, and are finally becoming trustworthy. The same kind of issues can be expected with any new design, especially if made by someone who's not a professional in the field.

This will add extra burden of making prototype batches, testing and fixing, and so on.


## Reference Design

It may be unfeasible to start producing and selling Rotorflight FCs by ourselves.

However, someone else may find this feasible, and it would help them massively to get started
if we had a _reference design_. I.e. the schematics for the FC, with all the hard choices
readily made. 

As it doesn't have to be a final functional product, many details can be left out.
What should be included are the things that matter with the compatibility and such.


## Conclusion

It would be really great to have a Flight Controller designed especially for Rotorflight.

Considering all that is said on this page, there are many decisions to make.
Hopefully somebody will get interested and will bite the bullet!


