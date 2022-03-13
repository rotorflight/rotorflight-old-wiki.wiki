(PDK) Work in progress. Updating to match new Configurator page

The RPM-filter is a feature in the gyro filtering framework that uses the motor RPM information to identify and filter out vibrations that are coming from the rotating parts in a helicopter, i.e. motor, main rotor, tail rotor. Notch filters are automatically configured for each estimated vibration frequency and the it's harmonics. This allows less overall low-pass filtering on the gyro signal, as the notch filters are surgically removing the peaks only on the actual vibration frequencies.

The Rotorflight RPM-filter is _based on_ the BetaFlight RPM-filter, but is _more versatile and configurable_.

### Motor RPM configuration
The RPM-filter requires motor speed information to be available in the flight controller. There are three ways for obtaining it. 
One of these must be first configured and available.
* [Bidirectional DSHOT](Bidirectional-Dshot) RPM telemetry
* [Frequency Sensor](Frequency-Sensor)
* KISS [ESC telemetry](ESC-Setup)

### Motor configuration
The motor gear ratios and pole counts need to be configured as per [Motor Setup](Setup-Motors). This enables the flight controller to know the actual rotor RPM from the motor electrical RPM (eRPM) which is obtained by the motor telemetry.

### Configuration tab
The RPM-filter can be turned ON with the feature flag: `feature RPM_FILTER` from the **Configuration** Tab.

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_1.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_1.png)

### Gyro tab
From the **Gyro Tab** enable the GYRO notch filter settings from the switch.

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_2.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_2.png)

### Notch Filter Configuration
**`Notch Type`**
* Single -
* Double - 

**`Notch Q`**

### Main rotor Notch Filters

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_3.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_3.png)



### Tail Motor Notch Filters

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_4.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_4.png)

### Main Motor Notch filters
 
This notch removes frequencies associated with the Main motor

[<kbd><img src="https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_5.png" width=800></kbd>](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/RPM_filter_5.png)
 
`filter_q` selects the Q-value for the notch filter (x100). Typically 150..300.

## Typical configurations

### Minor vibrations

A well build heli would usually have very minor vibrations. It should be enough to filter out the main rotor fundamental and its three harmonics, the tail motor fundamental and the second harmonic, and the brushless motor fundamental frequency(ies).

Using the Trex-450 example above, the config would look like this:


### Medium vibrations

An older heli with worn out bearings (or bad build!) may have more vibrations. The frequency band could also be wider.
It would help to have a dual notch on the main rotor fundamental and second harmonic (at least). It also helps to set
the dual notches somewhat apart, e.g. +-1%. If this is still not enough, lowering the Q-value is an options, but it
will increase the filter delay!

A config could look like this:

### Strong vibrations

The best thing to do is to fix your heli first.

## Tuning the RPM Filtering

### Logging

### Identify frequencies

 