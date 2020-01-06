# Assembling the ATTiny_Daemon Hardware

Assembling the ATTiny_Daemon is quite simple and can be done without problems even if you are not experienced in soldering.

## The PCB

First of all you need to order the PCB from a PCB manufacturer. As an alternative you could build the system on a breadboard to test it first, or wire it up on some protoboard. But today ordering a few PCBs is so cheap that in my opinion it is the best way to go. To order the PCB you upload the Gerber files to the manufacturer and walk through the respective order process.

# The Parts

You can find all the parts in the bill of materials or BOM that I try to add to each of the versions (for the version 1.8 you can download it here: [BOM.csv](/jbaumann/attiny_daemon/blob/master/hardware/v1.8/BOM_ATTinyDaemon_1.8.csv)). It contains the part names, designators (i.e. the names on the PCB), the quantities etc., in other words this is your shopping list for the parts. Here is the list:

Name | Designator | Footprint | Quantity | Manufacturer Part
| --- | --- | --- | --- | --- |
1N4148 | D1 | DO-35 | 1 | 1N4448
330 | R1 | AXIAL-0.3 | 1 | ?
100K | R2,R3 | AXIAL-0.3 | 2 | ?
Header | P2 | HDR-6X1/2.54 | 1 | Header-Female-2.54_1x6
RPi | H1 | DIP-2X2.54MM-4P | 1 | DS1023-2*2SF11
0.1u | C1 | RAD-0.1 | 1 | ?
ATTINY | U1 | DIP-8 | 1 | ATTINY45-20PU
Jumper | P1 | HDR-3X1/2.54 | 1 | Header-Female-2.54_1x3
LED-3MM | LED1 | LED-3MM/2.54 | 1 | 204-10SURD/S530-A3

This is mostly self-explaining, but there are a few minor things worth mentioning. 

The 1N4148 is only one example of a diode you can use, a 1N4001-1N4007 is equally good if you have it lying around (the different forward voltage will be compensated by the configuration of the ATTiny_Daemon). 

The value of the resistors R2 and R3 is not critical either, as long as they are pretty high(they are used as a voltage divider, which means that they are dissipating the power running through them as heat. With 200K we have around 125uW, which is acceptable. You can use higher values without any disadvantages as well. You can even choose an asymmetric voltage divider (if you do not have 2 resistors of the same resistance) and we can compensate for this in the configuration as well.

RPi is a female header that in the case of the shim variant has to be at least 2x2, but nicer is 3x2 to give it a bit of additional stability.

## Assembling the PCB

### Preparation

Get all the parts, the PCB,  a good light on your workbench, the tools you will be using and a smoke extractor, and you are all set.

### Starting the assembly

The best way to assemble a PCB is to start with the parts with the lowest height and the lowest number of pins. One advantage is the your parts cannot fall of if you can press the PCB against the workbench and thus ensure that the parts stay where they should be, the second advantage is that it is easier to fix mistakes (and they will happen...).






 