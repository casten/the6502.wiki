# Intro to Debugging:  What the Heck is Going On?

## What is an Arduino?
Around 2005, a group of students and professors at the [Interaction Design Institute Ivrea](https://en.wikipedia.org/wiki/Interaction_Design_Institute_Ivrea) created a project to make it easier for non-engineers to use microcontrollers.  The project evolved into the [Arduino Project](https://en.wikipedia.org/wiki/Arduino).  Now there are many open source hardware projects based on the subsequent designs and standards.

For this project, we are using the an Arduino Mega 2560 compatible development board.  We'll use some C/C++ code to do a couple things:

1.  Generate a clock signal from the Arduino Mega and send it to the 6502.  A clock signal is needed by the 6502 to coordinate timing for internal and external functionality.  The C/C++ code in the Arduino "Sketch" will handle the cycling of the clock between high and low values.

2.  Help is monitor the logical values of the 6502's busses and signals.  This will allow us to snoop-in on and debug the system.  We'll connect the Arduino to the Address and Data busses as well as the Read/Write signal.

### Funny Side Note

The Arduino we are using to debug the 6502 is in many ways much more advanced and powerful.  The original 6502 ran at 1Mhz (1 million clock cycles per second).  The 65C02 we are using here can run at 14Mhz.  The Arduino Mega 2560 uses an ATmega2560 which runs at 16Mhz.  But the simpler 6502 is a bit easier to study as it is a much simpler processor.

 
Ben Eater made an [extremely cool clock module](https://eater.net/6502) and kit for it that he shows in his video series.  It is a $40 kit, and additional work.  He also uses the Arduino for monitoring the 6502.  We'll be using this to:
* Save a few dollars and time.  (But you should feel free to get Ben's Clock kit and learn about 555 Timers and techniques!)
* Save some time by 
   * skipping the Clock Kit assembly.
   * skipping over some of the details
 of building up the Arduino code.


# The Arduino Mega 2560
This is an example of an Arduino Mega 2560 Clone, an Elegoo Mega 2560.

<img width="1280" height="720" alt="9adeb434-5ed1-4df3-8521-f3ae57bcf8b5" src="https://github.com/user-attachments/assets/574cadab-fa2e-42dd-952e-39ba8771dae7" />

The Elegoo Mega 2560

We'll hook up the following lines....

TBD

Ground & Power Lines
Connect this pin to the ground and power lines of the 6502 breadboard.
The Arduino + Hat can actually power the 6502 system.

Clock Line
Connect this line to the PHI2 pin of the 6502.  This will provide the 6502 a clock signal.

Clock Indicator
This light up when the clock pin is +5V, e.g. the clock is high.

Clock Frequency Dial
The clock signal’s frequency can be configured by turning the dial.  It supports frequencies of 1/8 Hz, 1 clock cycle every 8 seconds, to 64 Hz, 64 cycles a second.  

A cycle the time for the line to go high, low and then right back up to high.  So for one cycle, the indicator will be lit half the time.  When the clock signal is high, a positive 5V will be sent over the clock line and the clock indicator light will turn on.

Starting the Clock
The clock may be started or stopped by pressing down on the Frequency Dial.  If you stop the clock mid pulse, it will retain that value.  The means of the clock is high, the value will stay high.  And likewise for low.

Reset Button
The reset button will reset the Arduino and restart everything.  This is useful if things start acting wacky.  The 2560 has a reset button as well, but it is covered by the Hat, so we make one available up top.

Step Button
When we are debugging code, it is convenient to have the clock perform one cycle.  Using the frequency dial can be tricky, especially if the frequency is fast.  Pressing the Step button will cycle one clock cycle at 1 Hz.  If the clock is high, it will return to high after the step.  And likewise for low.

I/O Monitor Pins
The pins on the right side of the hat are used for monitoring the logic state of the 6502.

The top pin is hooked up to the RWB (34) pin of the 6502.  This indicates of the data lines are being read from or written to.

The next 2x4 pins connect to the Data bus pins, D0-D7 (33-26) so we can watch those.

The final 2x8 pins are for the Address lines, A0-A15 (9-20, 22-25).

 

2560, meet 6502!
Let’s hook up those lines between the 6502 and the Arduino as described above.

After we do so, we can run the clock and… well… what then?