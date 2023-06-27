# Aerodynamic Stability and Flight Control Mechanisms Unveiled through In-Depth Study of Flybarless Controllers: A Comprehensive Analysis


# Commercial FCs and how they seem to work (06/26)

## Vbar 5.3
1. (Updated again) Vbar 5.3 does use I decay but rather fast, around 2.5s linear decay from full to zero from maximum collective pitch to around 50% collective pitch. And two-stage decay at other conditions. 
	Which is linear at high I term and exponential at low I term. The rate of the linear term does not seem to change.
	I also believe that the exponential rate in the second stage change w.r.t collective position so that the slope at transition is always the same. (i.e. lower rate at higher threshold at low collective, higher rate at lower threshold at higher collective.) 
	At zero collective, the transition threshold is at maximum. meaning more exp decay than other conditions. 
	And the threshold of the transition seems to scale linearly with collective up to +- 50% collective.
2. (Updated) Vbar 5.3 does use I relax to shape fast I term inputs. The I relax seems to completely freezes the Normal I charge and discharge. However, it doesn't affect the FFI charge.
3. There is no collective impulse FF on yaw
4. The cyclic FF on yaw corresponds the cyclic position, has little to do with input
5. IMPORTANT: there is another I term (fast flight integral) that corresponds to collective. 
	If it is charged positive on positive collective, it becomes negative on negative collective.
	At constant collective, it behaves like normal I gain. 
	It charges up at a constant rate, depends on positive or negative collective. 
	It does not have effect on input at zero collective.
	When charged up with roughly 2 second at 25% cyclic, It has a very long decay that changes with collective. Around 8-9s linear at zero collective, 60s linear decay at 50% and 70s linear decay at full collective. 
	In addition, it does not charge with large cyclic input that also push the term over a limit for (probably) safety reasons.
	The logic is likely that when cyclic input is large, the term reaches limit and reset itself to prevent spool-up accidents. 
	But it does charge up when input is rather small or short.
6. The autotrim should be trimming the swashplate center or leveling position
7. (updated) BOTH I terms (normal and Fast Flight) does the piro-correction, where it would be added to other axis when pirouetting.


### Notes for Vbar:
    Register 31 is the normal I gain
    Register 32 is the fast flight I gain
    Register 33 is the master gain / 2
    Register 41 corresponds to Style


## Brain/iKON 2 (Not verified yet)
1. iKON also uses I exponential decay at center.
2. It seems like the I decay has two stages. When the error term is large, it decays linearly. When error is small, it decays exponentially. This might explain why it has good tracking and strong damping because large I decays slower than smaller I.
3. iKON does not have Fast Flight I term

(We need more testing from other FC's)

## Image samples

![Algorithm 1a](https://github.com/rotorflight/rotorflight/blob/master/wiki/fbl-analysis/algorithm-1a.png)

![Algorithm 1a](https://github.com/rotorflight/rotorflight/blob/master/wiki/fbl-analysis/algorithm-1b.png)

![Algorithm 1a](https://github.com/rotorflight/rotorflight/blob/master/wiki/fbl-analysis/diagram-1.png)


