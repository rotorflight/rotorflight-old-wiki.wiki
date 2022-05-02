--------------------------------------
> ***IMPORTANT:*** Please make sure your trims on all channels (Roll, Pitch, Yaw) are all zero. Once your receiver is connected to your flight controller make sure that centre stick is at 1500µs as shown in the picture below. If using stability modes (ANGLE, HORIZON etc) do not trim with your transmitter. This ***MUST*** be done via the [accelerometer trims](https://github.com/rotorflight/rotorflight/wiki/Using-stability-modes/_edit#calibrating-stability-modes).
 
> ![Receiver tab](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Reciever_1.png)

--------------------------------------

One of the first things you should do is connect a receiver to the FC.
* DSM2/DMSX/IBUS/TBS need to be connected to a free UART RX. 
* SBUS also needs to be connected to a free UART RX. However, it's an inverted signal, so `set serialrx_inverted = ON` if you have an F7 processor. If you're using an F4, read [this](F4-and-Inverted-Signals).
* SBUS + SmartPort need to be connected to an RX + TX. Both signals are inverted.
* FPort can be connected to just a TX. It's also an inverted signal.

Please see the documentation for your FC for more details on how to connect your receiver. 

Connect the FC to your computer and go to the *Receiver* tab in Rotorflight Configurator and configure your receiver. This is essentially the same procedure as in Betaflight. 

Now check *Channel Map* and make sure the *Receiver Channels* respond as expected. Revert channels on your transmitter if a channel responds the wrong way around. Also make sure not to use any trim on your transmitter. 

![Receiver tab](https://github.com/rotorflight/rotorflight/blob/master/wiki/Setup/Reciever.png)