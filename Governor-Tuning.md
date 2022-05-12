Our goal here is to have a more or less constant headspeed, without any motor oscillations. Ideally the feedforward term should do most of the work, while the P-term is only used for quick corrections. The I-term should maintain the headspeed over time.

## Preparation

- If you're using TTA, disable it by setting *TTA gain* to 0 on the *Profiles* tab. You can enable it again once you're done with tuning the governor.
- Set *Blackbox debug mode* to *Governor* and *Blackbox logging rate* to *1kHz* on the *Blackbox* tab.
- Start with governor *P-Gain* and *I-gain* really low, e.g. 10 for P and 20 for I. Spool up might now take a bit longer.

## Tuning steps

### 1. Tune F-gain
Cyclic and collective precompensation determine the feedforward term, together with the feedforward gain. Start with a feedforward gain of 15 and do some pitch pumps while logging. Increase the gain to 20 using theLua scripts and repeat. Increase to 25 and repeat again. Then look in the Blackbox Explorer to see what gain works best.

Here's an example where the F-gain is too low, since the headspeed drops quite a bit when doing a pitch pump.
![f-gain too low](https://github.com/rotorflight/rotorflight/blob/master/wiki/gov-tuning/f-gain-too-low.png)

If the F-gain is too high, the headspeed will be too high temporarily.
![f-gain too high](https://github.com/rotorflight/rotorflight/blob/master/wiki/gov-tuning/f-gain-too-high.png)

### 2. Tune I-gain
Now increase I until it starts playing up, then reduce it with 1/3. Here you can see an I-gain which is too high, since there are some oscillations after the pitch pump.
![i-gain too high](https://github.com/rotorflight/rotorflight/blob/master/wiki/gov-tuning/i-gain-too-high.png)

### 3. Tune P-gain
Increase P close to oscillation, then pull back 1/3
![p-gain too high](https://github.com/rotorflight/rotorflight/blob/master/wiki/gov-tuning/p-gain-too-high.png)

### 4. Tune D-gain 
Unless you're flying a 500+ heli you probably won't need D, since there's hardly any momentum in the rotor. 

## The result
![Result](https://github.com/rotorflight/rotorflight/blob/master/wiki/gov-tuning/result.png)
