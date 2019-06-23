# The Analysis

[Brousant](https://brousant.nl/jm3/elektronica/104-geekworm-ups-for-raspberry-pi) provides a very nice and accurate analysis of the schematic of the Geekworm UPS HAT. Furthermore he provides a solution that uses a PIC microcontroller to implement the missing functionality. But as can be seen in the pictures he provides, this is anything but a plug&play solution.

If we look at the [schematic](https://brousant.nl/jm3/images/geekworm-ups1.png) he reverse-engineered, then we get the distinct feeling that this is a simple idea („let us take a powerbank IC and use it as a UPS“) with a first fix for the voltage drop when the powerbank IC switches from external to battery voltage (the step-up converter ETA1096), then something that looks like a second fix (the two transistors Q1 and Q2, which, together with the capacitor C1, most probably allow the ETA1096 to stabilize its output), and finally an added feature, the MAX17048 to report the voltage (which is not connected to anything but the battery).

If we assume 3.5V battery voltage then we get a resulting voltage of 2.4V



# The Modification

Brousant also provides a [„simple“ variant](https://brousant.nl/jm3/elektronica/105-geekworm-ups-for-raspberry-pi-simple-modification-detailed) that still needs SMT soldering skills.

