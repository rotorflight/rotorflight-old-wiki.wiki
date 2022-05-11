Our goal here is to have a more or less constant headspeed, without any motor oscillations. Ideally the feedforward term should do most of the work, while the P-term is only used for quick corrections. The I-term should maintain the headspeed over time.

## Preparation

- If you're using TTA, disable it by setting *TTA gain* to 0 on the *Profiles* tab. You can enable it again once you're done with tuning the governor.
- Set *Blackbox debug mode* to *Governor* and *Blackbox logging rate* to *1kHz* on the *Blackbox* tab.
- Start with governor *P-Gain* and *I-gain* really low, e.g. 10 for P and 15 for I. Spool up might now take a bit longer.

## Tuning steps

- Cyclic and collective precompensation determine the feedforward, together with the feedforward gain. Start with a feedforward gain of 15 and do some pitch pumps while logging. Increase the gain to 20 and repeat. Look in the Blackbox Explorer to see what gain works best.
- Now increase I until it starts playing up, pull back 1/3
- Increase P close to oscillation, then pull back 1/3
- Unless you're flying a 500+ heli you probably won't need D, since there's hardly any momentum in the rotor. 

TODO: pictures.