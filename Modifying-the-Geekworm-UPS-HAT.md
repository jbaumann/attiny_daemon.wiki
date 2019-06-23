# The Problem
The problem with the Geekworm UPS is, as has been stated before that it is in fact, no UPS. If power fails, then the system switches to battery. But when power is reestablished, then the battery is not charged again. This makes the HAT useless without modifications.

# The Analysis

[Brousant](https://brousant.nl/jm3/elektronica/104-geekworm-ups-for-raspberry-pi) provides a very nice and accurate analysis of the schematic of the Geekworm UPS HAT. Furthermore he provides a solution that uses a PIC microcontroller to implement the missing functionality. But as can be seen in the pictures he provides, this is anything but a plug&play solution.

If we look at the [schematic](https://brousant.nl/jm3/images/geekworm-ups1.png) he reverse-engineered, then we get the distinct feeling that this is a simple idea („let us take a powerbank IC and use it as a UPS“) with a first fix for the voltage drop when the powerbank IC switches from external to battery voltage (the step-up converter ETA1096), then something that looks like a second fix (the two transistors Q1 and Q2, which, together with the capacitor C1, most probably allow the ETA1096 to stabilize its output), and finally an added feature, the MAX17048 to report the voltage (which is not connected to anything but the battery).

Now the question is how can we introduce a minimal change to this schematic with which a battery will be charged when power is plugged back in. If we look at the schematic then the connection between R1 and Pin 5 of U3, the ETA9741, is the odd thing. If we cut this open, then all at once the ETA9741 is acting correctly and charging the battery as soon as power comes back. My hypothesis is that the voltage divider consisting of R1, R14 and R15 on one hand and R7 on the other hand pull the pin into a state that doesn't allow the chip to restart charging. It might have been better if R7 would have been connected to Vin instead.

We can cut this connection by simply removing R1 (this is the same modification Brousant suggests).

The next step is the EN-pin of the ETA1096. We could connect this pin to an output pin of the ATTiny, fully control it from there and be done. But then the whole system would depend on the correct behavior of the ATTiny, and we could never remove it without automatically turning off the system. A better way is to simply tie the pin to the battery voltage (Brousant suggests to do this by reusing the SMT resistor and soldering a small wire to it).

Now the ETA1096 will continue to provide power as long as the battery isn't turned off by its protection circuit. The ETA1096 data sheet says that the power will be turned off as soon as the input voltage is lower than 3V (well, the chinese data sheet that I translated using Google). I tried to go down as far as 1.6V without any change in the output voltage. Either the data sheet lies or the ETA9741 jumps in and continues to feed the power to the Raspberry. But the important thing is, you can use any resistor you have lying around. I tried 150K and 10K, and both work without any problems. We can now use the ATTiny to pull down the pin for a short time (200ms is definitely sufficient) if we want to restart the Raspberry.

If we do this and only this, then the button on the Geekworm UPS HAT no longer has a use. But since normally we keep our system in an enclosure this is no big loss. We better use a button of our own together with the ATTiny.

Brousant continues to remove a second resistor and adding another cable simply to get the switch to work again. (https://brousant.nl/jm3/elektronica/105-geekworm-ups-for-raspberry-pi-simple-modification-detailed). I do not see this as necessary or beneficial, but ymmv.

# The Modification

