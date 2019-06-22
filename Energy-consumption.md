# Needed Current

An ATTiny running at 8MHz needs around 5mA, while being in deep sleep it consumes around 200uA. The LED takes another 5mA when lit, which leads to around 1.1mA on average (assuming 100mS before going back to sleep). This goes down to under 600uA on average when we are below the warn voltage. Keeping in mind that a Raspberry Pi normally takes between 700m-1.000mA, I think that we are ok.


# Reducing the Energy Consumption

If you want to reduce the energy consumption then either choose a larger resistor value or do not solder the LED and resistor at all. But, even though the LED needs roughly the same current as the ATTiny when not sleeping, it is flashed only for short amounts of time (around 50ms) every second. Furthermore, when the voltage goes down to warn level the LED is flashed only every other second and at shutdown level only every 8 seconds. Thus even with an LED we have an average power consumption of less than 500 uA (meaning that with a 2.500mAh battery the ATTiny will run for another 1.000 hours before the battery protection circuit turns everything off).

Going further than that is problematic. We might be able to reduce the deep sleep energy a little bit more, because we have the switch pin and the LED/button pin, which are both pulled high with the pull-up resistor.

The switch pin is connected to the EN pin of the of the ETA1096. Its data sheet (or at least its Google translation from the chinese original) states that the current flowing through this pin will not exceed around 5nA. Additionally we have two resistors in series pulling this to 0V, and at the same time the resistor we soldered onto the HAT that pulls it toward battery voltage. Thus in all normal case there will be next to no current flowing through this pin. The exception is when we have reached the shutdown voltage and the ATTiny is configured to actively shut down the UPS. In this case we have the current from battery through our pin to GND. This leads to a current of a bit more than 20uA. Not really a game changer.

The LED/button pin either lights the LED, in which case it is pulled to GND. This leads to 5-10mA of current depending on LED and resistor value. The much larger part of time it is configured as an input with pull-up resistor only connected to the LED (through which no current flows). This should lead to less than a 1mA current, since the internal pull-up is in the range of 10K. But without this we would lose the ability to directly react to button presses. And measurements suggest that the actual power consumption is very low.

So, for the time being I‘m more than happy with the result and with the ATTiny continuing to run for 40 days off the remaining charge when the shutdown voltage has been reached.

And as a reward for having read this to the end, here‘s a thought: When your ATTiny dies 40 days after power loss, this means that it might be the last thing on Earth to die after the Zombie-Apocalypse.