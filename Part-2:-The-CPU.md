# Basic wiring and debugging of the 65C02
 

## The 6502 CPU
The 6502 is an 8-bit CPU. It has:
* 8-bit data bus.  This means is can work with a single byte of data at a time.
* 16-bit bit address bus.  This means it can address up to 64KB of memory.
* It can mostly only perform operations on individual bytes.
* It has 70 instructions such as:
  * ADC, SBC - Add and subtract with carry/borrow
  * AND, ORA, EOR - Bitwise AND, OR, XOR
  * JMP, JSR - Jump and Jump for Sub-Routine
  * BRA, BEQ, BNE - Branch always, if equal, if not equal
  * and 60 more

For details, see the 65C02 data sheet at:
* https://www.westerndesigncenter.com/wdc/documentation/w65c02s.pdf

If we provide the CPU with instructions in the form it understand, it will follow them to perform useful work.

## How Does One Wire Up a CPU? 
In order to start hooking it up, we need to look at the data sheet and start reviewing the various pins.

Taking a look at page 13 of the 65C02 data sheet, we see the following diagram corresponding to our CPU packed up in a 40 pin Dual Inline Package.

<img width="355" height="368" alt="3badcd57-bab8-4f20-a4f3-f7c874fe3106" src="https://github.com/user-attachments/assets/6a136c8b-623b-4c86-a034-226216bbee3a" />

We’ll start with Power and Ground.

Section 3.14 of the data sheet says: 
* VDD=pin 8 -> power (+)
* VSS = pin 21 -> ground (-)

So we’ll hook those up.

Other various pins we’ll hook up are:
* RDY = pin 2 → power (+)
  * This tell the processor to run.
* IRQB = pin 4 → power (+) 
* NMIB = pin 6 → power (+)
  * These area for triggering interrupts and we’ll not be using those for this lesson.
  * Connecting to power means there is no interrupt.
* BE = pin 36 → power (+)
  * This is Bus Enable and tells the CPU that it can write data to the either the address or data busses.  We set high (connect to +) to let it do that.
* SOB = pin 38 → power (+)  
  * This is for Set Overflow.  The data sheet says it’s not recommended to use this, so we’ll set it high as well.

Note: PHI2O (#39) and PHI1O (#3) are unused and should be left unconnected.

A summary of these power and ground connections is as follows:

|Pin # | Pin Name | + or - |
| -- | -- | -- |
| 2 | RDY  | + |
| 4 | IRQB | + |
| 6 | NMIB | + |
| 8 | VDD | + |
| 21 | VSS | - |
| 36 | BE | + |
| 38 | SOB | + |

With that done, it should look something like:

<img width="612" height="452" alt="782fe569-f93d-45cd-a0d3-d7728b99ab67" src="https://github.com/user-attachments/assets/4d8b4788-165a-4353-bab2-806951a40438" />

# A Few More Things

## Reset
Let’s hook up a reset button so we can reset the CPU and system easily.

When RST goes low, it will tell the device to reset.  We’ll tie it high with a 1K resistor.

Then we’ll add a switch between the connection and ground to that same terminal strip.

When we press the power button, the power will bypass the CPU, go be detected as low, thereby triggering a reset. 

The wiring should look something like this (in the highlighted area):

<img width="320" height="432" alt="The Reset Switch Added" src="https://github.com/user-attachments/assets/b37e344a-6758-48ec-83d6-58cfff053779" />

| A Note About the Reset Button Construction and Placement|
|---|
| The reset switch shown is a 4 post version.  Your kit receive a 2 post version.  The 2 post wiggles a bit more, but are more obvious to wire up than a 4 post.  If you don't see your 4 pole the reset switch working, you may need to rotate it by 90 degrees.
Finally, it may be useful to have the switch span the gap in the breadboard.  This will allow you to have more space above to connect more lines to share the same sub-circuit as the 6502 Reset Pin.  We'll do this in future lessons for monitoring, resetting other chips, etc. |

# Clock

To run, a computer is given a clock signal.  Lets it coordinate its activities with other connected components.  This is typically done with an oscillator.  However, without specialized equipment like an oscilloscope, it’s tough to see what is going on.  And if we want to step on instruction at a time, that typically requires additional hardware support.

Luckily, the WDC 65C02 is a special static version that can use a very long clock cycle.  This will allow us to run the clock very slowly or even step it a cycle at a time.

We’ll control the clock with a Arduino Mega microcontroller. This is a cost and time effective solution that will give us precise control of the clock.  The Mega will also let us spy in on the values of the 6502’s pins.  We’ll cover more of that below.  Let’s connect it to the PHI2 (Clock Pin) of the 6502 to pin 31 of the Arduino Mega.

Finally, we’ll hook the 5V pin of the Arduino to the power bus of the bread board.  The same with the ground of the Arduino.  Lastly, we plug the Arduino into a power source either with USB or a power cable into the barrel plug. 

<img width="480" height="520" alt="image" src="https://github.com/user-attachments/assets/baa4bcde-18c2-4058-a44d-016eca1a5c9b" />

# A Quick Diversion to Debuggerland

We have the Arduino Mega to help us work with the 6502.  The 65C02 allows a very slow clock which allows us to use the Arduino to send clock pulses.
For the course we'll use a custom webpage that will communicate with the Arduino.  Let's get the Arduino running and communicating sending clock pulses to the 6502 CPU.

## Setup the Arduino software as Follows:

1. Download and install [Arduino Studio from here](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/).
2. Connect your Arduino Mega to your computer.
3. Check that you can see the Arduino Mega show up in the Board Selection chooser as seen below.

<img width="367" height="187" alt="image" src="https://github.com/user-attachments/assets/1d393c08-7407-4b73-9e51-d83deafdd98c" />  

4. Create a new project and paste in the code from here: 
[webdebugger.ino](https://github.com/casten/the6502/blob/main/debuggers/browser/webdebugger.ino)

5. Upload that to the Arduino Mega.

## Run the Web Debugger
1.  Go to [https://the6502.com/web_debugger.html](https://the6502.com/web_debugger.html) and click "Connect Serial".  You should see:  

<img width="615" height="511" alt="Screenshot 2025-09-23 102905" src="https://github.com/user-attachments/assets/30a2cb3a-7c53-49b5-8393-7c635e4c7b3a" />

2.  Connect to your device.
3.  Click the "Start Clock" button.

The CPU should now be running!

## Is That It???

So we think it is running… but is it?  Is it doing anything?

# A Quick Sanity Test

We can do something simple to see if anything is happening at all.
Let's hook up some LEDs up to the address line.  When the CPU starts running it will start doing things there as part of a start up sequence.

Let’s hook up 5 LEDs to the lowest bits of the address lines.

* Disconnect the power!  
* Put 5 LEDs side by side no the board.  Be sure the legs:
  * Are using separate and empty terminal strips (columns)
  * Have the longer leg (shown as bent in diagrams) on the right.  This is the anode of the LED.
  * For each of the shorter legs (cathode), connect those to ground with a 220Ohm resistor. (colored bands are: Red, Red, Brown, Gold)
  * The resistor wiring direction does not matter.
* For pins A0 through A4:
  * Connect each address line to one of the anodes (longer wire side) of each LED.

It should look something like this:

<img width="619" height="569" alt="95736f9d-a86a-476a-a322-fbe5dfab27ef" src="https://github.com/user-attachments/assets/19fc542e-5c77-41f2-b476-45053ac8391a" />

Connect the web debugger and start the clock.
If everything is wired correctly, the lights should change around at each clock pulse.  If not, review your wiring!

# Optional Quiz & Further Research

(Googling answers encouraged!)

We’ve done a lot of wiring and connecting of components.  But we’ve not really discussed a lot of details about some of these.  We’ll largely be focusing on the digital and logical parts of these digital circuits.  But we can’t completely ignore all of analog electronics. 

This workshop is designed with a “paved road” setup so that you can disregard some of the details, especially with regards to the analog parts.  Questions:

1. Why do LEDs have an anode and cathode?  
   1. What happens if you connect it backwards?
1. Why did we use resistors with the LEDs?
   1. What might happen without it?
1. Why did we use a resistor with the power switch and VCC?
   1. What might happen without it? 

# What’s Next?

Ok.  It is doing some weird blinking.  What does it mean?

To answer that, we need to learn how to use the Arduino to monitor more signals of the system.

This will allow us to dig deeper and see what is actually going on.

[Part 3 - Intro to Debugging](https://github.com/casten/the6502/wiki/Part-3%3A-Intro-to-Debugging)