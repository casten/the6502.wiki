# Intro to Debugging:  What the Heck is Going On?

## What is an Arduino?
Around 2005, a group of students and professors at the [Interaction Design Institute Ivrea](https://en.wikipedia.org/wiki/Interaction_Design_Institute_Ivrea) created a project to make it easier for non-engineers to use microcontrollers.  The project evolved into the [Arduino Project](https://en.wikipedia.org/wiki/Arduino).  Now there are many open source hardware projects based on the subsequent designs and standards.

For this project, we are using the an Arduino Mega 2560 compatible development board.  We'll use some C/C++ code to do a couple things:

1.  Generate a clock signal from the Arduino Mega and send it to the 6502.  A clock signal is needed by the 6502 to coordinate timing for internal and external functionality.  The C/C++ code in the Arduino "Sketch" will handle the cycling of the clock between high and low values.

2.  Help is monitor the logical values of the 6502's busses and signals.  This will allow us to snoop-in on and debug the system.  We'll connect the Arduino to the Address and Data busses as well as the Read/Write signal.


| :smiley:  *Funny Side Note*   |
|:----------------------------------------------|
The Arduino we are using to debug the 6502 is in many ways much more advanced and powerful.  The original 6502 ran at 1Mhz (1 million clock cycles per second).  The 65C02 we are using here can run at 14Mhz.  The Arduino Mega 2560 uses an ATmega2560 which runs at 16Mhz.  But the simpler 6502 is a bit easier to study as it is a much simpler processor.

 
Ben Eater made an [extremely cool clock module](https://eater.net/6502) and kit for it that he shows in his video series.  It is a $40 kit and requires additional work. 


# The Arduino Mega 2560
This is an example of an Arduino Mega 2560 Clone, an Elegoo Mega 2560.

<img width="600" alt="9adeb434-5ed1-4df3-8521-f3ae57bcf8b5" src="https://github.com/user-attachments/assets/574cadab-fa2e-42dd-952e-39ba8771dae7" />

The Elegoo Mega 2560

We'll hook up the following lines....


* Ground & Power Lines
  * Connect this pin to the ground and power lines of the 6502 breadboard.
  * The Arduino can actually power the 6502 system.
  * VDD (+5v) 
     * 6502 -> pin 8 (But we've already hooked it up to the power rail, so just use a power rail)
     * Arduino -> There are a few 5V pins.  There is one near the barrel plug jack shown towards the bottom of the diagrams.
  * VSS (Ground)
     * 6502 -> pin 21 (Also already hooked up to a ground rail on the board, so use that)
     * Arduino -> There are a few GND pins.  There is one near the barrel plug jack shown towards the bottom of the diagrams.

* Clock Line
  * Connect this line to the PHI2 pin of the 6502.  This will provide the 6502 a clock signal.
    * 6502 -> pin 37
    * Arduino -> pin 31


* Address Lines
  These are the lines that are used by the computer to make requests to specific addresses outside of the CPU.
  * 6502 -> These start on the bottom and wrap around up to the top.
    * A0-A11, pins 9-20
    * A12-A15, pins 22-25
| ❗ Note that pin 21 is a ground pin.  Be sure to skip that one when hooking up the address pins! |
  * Arduino -> pins 52-22 
| ❗ Note that these pins decrement by two along the inside row.  You'll fill most of the inside edge of the headers except for the initial GND and final  5V spots.


The top pin is hooked up to the RWB (34) pin of the 6502.  This indicates of the data lines are being read from or written to.

The next 2x4 pins connect to the Data bus pins, D0-D7 (33-26) so we can watch those.

The final 2x8 pins are for the Address lines, A0-A15 (9-20, 22-25).

 

2560, meet 6502!
Let’s hook up those lines between the 6502 and the Arduino as described above.

After we do so, we can run the clock and… well… what then?