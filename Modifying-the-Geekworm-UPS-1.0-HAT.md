# The Problem
The problem with the Geekworm 1 UPS is, as has been stated before that it is in fact, no UPS. If power fails, then the system switches to battery. But when power is reestablished, then the battery is not charged again. This makes the HAT useless without modifications.

# The Analysis

[Brousant](https://brousant.nl/jm3/elektronica/104-geekworm-ups-for-raspberry-pi) provides a very nice and accurate analysis of the schematic of the Geekworm UPS HAT. Furthermore he provides a solution that uses a PIC microcontroller to implement the missing functionality. But as can be seen in the pictures he provides, this is anything but a plug&play solution.

If we look at the schematic (see below) he reverse-engineered, then we get the distinct feeling that this is a simple idea („let us take a powerbank IC and use it as a UPS“) with a first fix for the voltage drop when the powerbank IC switches from external to battery voltage (the step-up converter ETA1096), then something that looks like a second fix (the two transistors Q1 and Q2, which, together with the capacitor C1, most probably allow the ETA1096 to stabilize its output), and finally an added feature, the MAX17048 to report the voltage (which is not connected to anything but the battery).

![Schematic of the Geekworm UPS HAT - by Brousant](https://github.com/jbaumann/attiny_daemon/blob/master/miscellaneous/geekworm-ups1.png)

[Link to the Original](https://brousant.nl/jm3/images/geekworm-ups1.png)

Now the question is how can we introduce a minimal change to this schematic with which a battery will be charged when power is plugged back in. If we look at the schematic then the connection between R1 and Pin 5 of U3, the ETA9741, is the odd thing. If we cut this open, then all at once the ETA9741 is acting correctly and charging the battery as soon as power comes back. My hypothesis is that the voltage divider consisting of R1, R14 and R15 on one hand and R7 on the other hand pull the pin into a state that doesn't allow the chip to restart charging. It might have been better if R7 would have been connected to Vin instead.

We can cut this connection by simply removing R1 (this is the same modification Brousant suggests).

The next step is the EN-pin of the ETA1096. We could connect this pin to an output pin of the ATTiny, fully control it from there and be done. But then the whole system would depend on the correct behavior of the ATTiny, and we could never remove it without automatically turning off the system. A better way is to simply tie the pin to the battery voltage (Brousant suggests to do this by reusing the SMT resistor and soldering a small wire to it).

Now the ETA1096 will continue to provide power as long as the battery isn't turned off by its protection circuit. The ETA1096 data sheet says that the power will be turned off as soon as the input voltage is lower than 3V (well, the chinese data sheet that I translated using Google). I tried to go down as far as 1.6V without any change in the output voltage. Either the data sheet lies or the ETA9741 jumps in and continues to feed the power to the Raspberry. But the important thing is, you can use any resistor you have lying around. I tried 330K and 10K, and both work without any problems. We can now use the ATTiny to pull down the pin for a short time (200ms is definitely sufficient) if we want to restart the Raspberry.

If we do this and only this, then the button on the Geekworm UPS HAT no longer has a use. But since normally we keep our system in an enclosure this is no big loss. We better use a button of our own together with the ATTiny.

Brousant continues to remove a second resistor and adding another cable simply to get the switch to work again. (https://brousant.nl/jm3/elektronica/105-geekworm-ups-for-raspberry-pi-simple-modification-detailed). I do not see this as necessary or beneficial, but ymmv.

# The Modification

The first step is to remove the resistor R1 and solder a cable to the battery voltage. The pin of diode D4 that is oriented towards L2 (or towards the RPi connector) is a very nice possibility. You can also grab the power from either the battery connector (the pins are conveniently marked with plus and minus signs) or can even solder an extension cable for the battery from which you take the battery voltage.

<img src="https://github.com/jbaumann/attiny_daemon/blob/master/miscellaneous/Geekworm_First_Step_small.jpg" width=66%>

The second step is to solder a normal through-hole resistor onto the board. I suggest the you cut the resistor leads to length, fixate the resistor with a short piece of double-sided scotch tape and solder it then. You want one end of the resistor on the pin of diode D2 adjacent to the cable you soldered on diode D4. The other end connects to one of the pads of the resistor R1 that you just removed. The pad you have to use is the one that is oriented towards R14. After you have soldered the resistor you can attach a wire to the resistor lead that is soldered to the pad. 

Additionally, I would suggest that you fixate the cables with double-sided scotch tape as well. This way you put less strain on the connections on the board.

The following picture shows the result.

<img src="https://github.com/jbaumann/attiny_daemon/blob/master/miscellaneous/Geekworm_Finished_small.jpg" width=66%>

## Optional - Remove the I2C pull-up resistors

The board has I2C resistors of its own, even though the Raspberry already provides 1k8 pull-up resistors. These additional resistors are not necessary and can be removed, reducing the power consumption during I2C communication from 3.3mA to 1.8mA. Simply desolder the resistors R2 and R6. You can locate them in the picture above between the QC label and the RPi connector.

But during normal operation we have an I2C communication every e.g., 10s (depending on your configuration), and this lasts for maybe 500ms. We have two lines and if we assume that they are pulled down half the time, we have an additional average current of 75uA. Your call, but I didn‘t bother.

## Summary

The modification of the Geekworm UPS HAT is very simple and provides the functionality we need to turn it into a real UPS with the help of our ATTiny Daemon. The steps are:
- Remove R1
- Solder a red cable to diode D4 as shown (battery voltage)
- Solder a 150K resistor onto the board as shown
- Solder an orange cable to the resistor lead as shown (switch connection)

## Reset Configuration for the Geekworm UPS

For the modified Geekworm UPS we need a short voltage drop of 200ms on the switch output. The config file entries for this are:

| Option Name | Default | Comment |
| :--- | :---: | :--- |
| reset configuration | 0 | This value configures how the ATTiny daemon tries to reset the system:<br>Bit 0 = 0: Reset using a voltage level change (pulling the line low turns off the UPS) |
| reset pulse length | 200 | This is the length of the pulse used to execute the reset (200ms since the reset is induced by a voltage level change) |
| switch recovery delay | 200 | This is the time in ms to wait before consecutive actions i.e., changing the voltage to high again in low voltage mode|

## Additional footage (or Deleted Scenes)
The following picture shows the same modification on another board that I used for my first experiments to understand what happens under the hood. And you can see that I experimented quite a lot...

The yellow cable has since been removed and the orange cable been attached to the resistor. I also experimented with heat shrink tubing to get a better isolation, but I do not think it is really necessary. And yes, this board is also in use.

<img src="https://github.com/jbaumann/attiny_daemon/blob/master/miscellaneous/Geekworm_Finished_Too_small.jpg" width=66%>

