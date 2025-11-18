After we hook up the wires between the 6502 and the hat, we can start looking at what is all going on.  For this we’ll need a piece of software, the Arduino IDE.  This will allow us to communicate with the Arduino, and then in turn, inspect what is happening with the 6502 system.

You can get the IDE here: https://www.arduino.cc/en/software/

After you download and install, plug in the Arduino to your computer with the USB cable.  Start the software and in the upper left corner, you should see an option for selecting the board:

<img width="381" height="183" alt="Board Select Detail" src="https://github.com/user-attachments/assets/234b5a35-ef8a-474a-86fe-a0f80b0583fa" />


Choose “Arduino Mega or Mega…”.  The COM port # may vary.

Download the file from following link, open it and then paste it into the “sketch”.
[webdebugger.ino](https://raw.githubusercontent.com/casten/the6502/refs/heads/main/debuggers/browser/webdebugger.ino?token=GHSAT0AAAAAADLE3A22MVAX26FZ5MDEWPDQ2GS4XKA)  
You can get a copy/paste-able version here: [webdebugger.ino](https://github.com/casten/the6502/blob/main/debuggers/browser/webdebugger.ino)

In the Arduino IDE, click the “Upload” button in the upper left corner.

<img width="363" height="91" alt="Upload Detail" src="https://github.com/user-attachments/assets/15439bbb-a6a4-444e-9bc4-619096cf84e6" />


This will update the Arduino with that code.  After a few seconds, if you look in the "Output" console at the bottom of the app, you should see something like:
    Sketch uses 19430 bytes (7%) of program storage space. Maximum is 253952 bytes.
    Global variables use 1210 bytes (14%) of dynamic memory, leaving 6982 bytes for local variables. Maximum is 8192 bytes.

Next, open a browser at the following website: [https://the6502.com/web/webdebugger.html](https://the6502.com/web/webdebugger.html)
You should see something like:

<img width="380" height="211" alt="image" src="https://github.com/user-attachments/assets/5652aa6a-3264-49b3-b9f9-8b0ff225836d" />

Click the "Connect Serial" button.  You should see a connection dialog that allows you to select and connection to the Arduino board:

<img width="615" height="511" alt="image" src="https://github.com/user-attachments/assets/829d1449-2fd7-408b-9b5a-1b972e43f63d" />

After you connect, if you click the "Pulse Clock" button on the far right, you should see some lights on the Arduino blink.

## Running the CPU
Clicking the "Pulse Clock" button will run the clock for a cycle.  To see the values of the on the pins, open the debugger output by clicking on the "Show Debugger" button.

After clicking the "Pulse Clock" button a few times, it might look like:

<img width="908" height="975" alt="image" src="https://github.com/user-attachments/assets/cc5bf80b-92eb-487b-a3ff-fc06357e75ba" />


The code running on the Arduino and Web Page checks the data, address and read/write line and shows it in the following format:


    BBBBBBBBBBBBBBBB   BBBBBBBB HHHH A HH
          ^              ^       ^   ^  ^
    The address lines    |       |   |  |
    in binary            |       |   |  |
                  The data lines |   |  |
                  in binary      |   |  |
                        The address  |  |
                        in hex       |  |
                             (r)ead or  |
                             (W)rite    |
                                    The data in hex

some example data might look like

    0111111101011110   10101010   7f5e r aa
    1111111111111111   01010001   ffff r 51
 

In the example above, the computer is:

*  reading from addresses 0x7f5e (0111111101011110 in binary) and reads the byte 0xaa (10101010 in binary)
*  reading from addresses 0xffff and reads the byte 0x51

But there is nothing on the data line to read from, so it is just reading random values from electronic noise.

Let’s try an experiment.  Let’s force the data bus to be a specific value.

## The Simplest Read Only Memory 
Often we talk about memory as RAM, Random Access Memory.  This can be written to and read from at arbitrary places and is very common today.  But there is ROM, Read Only Memory which can be written to by some specialized machine, and then only be read from by the computer.

And then there is the difference between persistent and non-persistent memory.  Typical RAM today (mostly!) loses its information if the computer is powered down, so it is non-persistent memory.  But other types of memory, like Flash memory can retain the information even without power. 

But there are many types of memory through history: 

* Memory written to magnetic tape: cassettes or reels.. it could be written or read, but only sequentially!
* Core memory - Little iron rings that would store bits as magnetic charges, usually as RAM.
* Disk memory - Like tape memory, but with non-sequential access.
* Rope memory - A ROM type that used wires woven through iron cores to permanently encode data.
* And many many more!

We’ll implement our own ROM using nothing but resistors, the breadboard and the data bus.

# A Single Byte ROM Memory
We’re going to use either 1KΩ resistors to tie the bus bits either high or low.  If we tie them low, we’ll be encoding a 0, and high is a 1.  The byte value we want to encode is the value 0xEA.

0XEA is the value of 234 in decimal.  However, to encode it as 8 bits to be read on the data bus, we need the binary representation.  This is 11101010.  The ones go to +5v and zeros to Ground.

The upper left of the 6502 shown below is pin 40. Data bus line D0 is pin 33, so is the eighth pin from the top left.  Ground up top, 5V is bottom.  We encode the least significant bits first, so from left to right we encode 0-top, 1-bottom, 0-top, 1-bottom, 0-top, and last three 1,1,1 bottoms.

<img width="600"  alt="0xEA Resistor ROM on the 8-bit Data Bus" src="https://github.com/user-attachments/assets/3e08359e-57ef-4213-820e-e54dedb69468" />

| 0xEA Resistor ROM on the 8-bit Data Bus |
|---|

<br>
<img width="600"  alt="Photo from the Other Direction" src="https://github.com/user-attachments/assets/31217e40-4a07-4bbd-b455-6aaed1242a4b" />

| Photo from the Other Direction |
|---|

To call this a ROM is a real stretch.  It’s only one byte of data, it can never change the value and programming is about as slow as it gets.  If I rush, I can encode 1 bit in 10 seconds.

Nevertheless, if we start the clock for 10 seconds, we'll should see something like:

    1110101011110010   11101010   eaf2 r ea
    1110101011110010   11101010   eaf2 r ea
    1110101011110011   11101010   eaf3 r ea
    1110101011110011   11101010   eaf3 r ea
    1110101011110100   11101010   eaf4 r ea
    1110101011110100   11101010   eaf4 r ea
    1110101011110101   11101010   eaf5 r ea
    1110101011110101   11101010   eaf5 r ea
    1110101011110110   11101010   eaf6 r ea
    1110101011110110   11101010   eaf6 r ea
    1110101011110111   11101010   eaf7 r ea
 
We can see the data on the bus reads as ‘ea’, our hand-hardcoded value.

If you are not seeing ‘ea’, you can use the bit values to see if the pattern looks similar and then you can check your wiring.  If you’ve got the wires reversed, you may be the value ‘57’ and ‘01010111’.

If you let it run for a bit, you’ll see the data remains “ea” as expected, the read/write bit is 'r': always reading, and then the address is incrementing every couple clock cycles.

Let’s reset the 6502, take a look at the 65C02 data sheet, and see what is going on.

# From the Very Start
If we look at page 10 of the w65c02s data sheet, we can see the section 3.11 - Reset (RESB).

It says if we hold the RESB line low for two clock cycles, the processor will reset.  The reset sequence is:

7 cycles of a “reset sequence”

On the 8th cycle it will read the data at address FFFC and then at FFFD.

The data at 0xfffc (low byte) and 0xfffd (high byte) are used to load the and start running a main program.  In the output, this looks like:

    1110101011101011   11101010   eaeb r ea
    1110101011101011   11101010   eaeb r ea
    1111111111111111   11101010   ffff r ea
    1110101011101100   11101010   eaec r ea
    0000000111111010   11101010   01fa r ea
    0000000111111001   11101010   01f9 r ea
    0000000111111000   11101010   01f8 r ea
    1111111111111100   11101010   fffc r ea
    1111111111111101   11101010   fffd r ea
    1110101011101010   11101010   eaea r ea
    1110101011101011   11101010   eaeb r ea
    1110101011101011   11101010   eaeb r ea
    1110101011101100   11101010   eaec r ea
    1110101011101100   11101010   eaec r ea
    1110101011101101   11101010   eaed r ea
    1110101011101101   11101010   eaed r ea

* Lines 2-8 are the 7 cycle reset.
* Line 9 is the CPU loading the low byte of the 16-bit address, which is ea.
* Line 10 is the high byte, also eq.
* Line 11 is requests data from 0xeaea, is… surprise.. 0xea again.

So when the CPU tries to run a program, what does that mean?

# 6502 Programs, Opcodes, etc.
A program is a set of instructions and data for a computer to run.

These instructions are comprised of Operation Codes (opcodes) and operands.  The opcode says what to do and the operand says what or where the operation needs to be done.

The opcode is always one byte.  Since a byte can only have 256 values, there can be at most 256 unique opcodes.  The original 6502 had 151 documented opcodes.  The 65C02 has 212.

 In our example, we hard coded the value 0xea and the processor seemed to do something.  Let’s look up this opcode value in the spec sheet.  On page 22, we find table 5-2: Opcode Matrix Table.  Starting with the row ‘E' and moving across to the column 'A’, we see “NOP i”.  Looking up NOP, we see this is “No OPeration”.  This means it actually does nothing at all!

The computer sees this and just does nothing.  It seems like a pretty useless instruction, but may be used for:  

* testing: Like we just used it for!
* timing: Since it always does the same thing, you can use it to wait a determined about of time or cycles.
* alignment:  Sometimes in a program we need to make things be aligned in specific ways.  This can let us fill in space with something that is obviously not used for anything else.  This can be useful for documentation and debugging in this case as well.

Another interesting thing we notice is that it reads from address 0xeaea on line 11 of our output, the address moves forward to 0xeaeb, but nothing happens next.  And then again this happens again for following lines: 14-15, 16-17.  It seems stuck for 2 cycles.  It turns out that in the table 5-2, the lowercase ‘i' in there indicated the NOP uses an addressing mode named “implied”.  If we look in table 4-1: Addressing Mode Table, row 8 shows 'implied’ takes two cycles for the W65C02S.  That explains why it just seems to not do anything for an extra instruction.

We have hardcoded an extremely simple program.  But as you can see, it really doesn’t do much.  In order to have it do something useful, we’ll need to give a series of instructions and data.  But doing that one bit at a time with resistors would be, at best, extremely tedious.  In the next lesson, we’ll hook up and then use a 26C256 EPROM to read a program from.  We’ll write a program, write to the EPROM, and then hook it up to the 6502 to read the program from.

[Part 5: ROM Memory](https://github.com/casten/the6502/wiki/Part-5%3A-ROM-Memory)