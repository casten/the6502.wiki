In the previous lesson, we successfully integrated a programmable ROM with the 6502.  We were able to write a couple simple programs and use our debugging tools to see that it was doing what we expected.  And we also saw that we could theoretically communicate with other pieces of hardware using the currently unused address space.

In this lesson, we’ll be connecting some new hardware to our system that will allow us to add an output of some sort.  We’ll configure it to use a specific range of addresses and learn how to communicate with the new hardware.

# Watching the Address Bus
If we want to add a new piece of hardware, the new hardware will want to watch the address lines and also probably the write line to determine if the CPU is wanting to read or write data from a given address and therefore a specific piece of hardware.  Also we need to keep in mind that when the CPU make a write to the bus (address + data + read/write), that data will only be there for that one cycle.  That is every devices' chance on the bus to get that data before it disappears.

Let’s take a look at the output from our write_42.bin program.
<img width="990" alt="image" src="https://github.com/user-attachments/assets/b4441720-d945-40d4-b3a1-3c367d42dcef" />

On line 15, we make the value 0x42 available to whatever is handling address 0x6000.  In this case, nothing.  So 0x42 is shouted into the forest, and no one is there to hear it. 

When we hook up some other piece of hardware, it will need to handle two things:

It will need to watch and pay attention to the address and read/write lines.  When an address it cares about is active, it needs to take action.

The value in the data lines, 0x42 in this case, needs to be saved before it disappears.  In computer hardware, we call this a latch since it sort of latches on to that value and remembers it.

Luckily, the 65XX family of ICs has something made just for the purpose.

# The 65C22 Versatile Interface Adapter 
The 65C22 Versatile Interface Adapter is a multipurpose IC that includes functionality we can use to integrate out display.  Looking at section 3 of [the datasheet](https://www.westerndesigncenter.com/wdc/documentation/w65c22.pdf), we see some familiar things.

<img width="418" alt="image" src="https://github.com/user-attachments/assets/f4460190-3f72-4283-8292-e99101066313" />

* VSS (1) and VDD (20), the ground and power pins
* D0-D7 (33-26) - 8 data pins
* PHI2 (25) - The clock pin
* RWB (22) - The read/write pin
* RESB (34) - Reset

Some new lines:

* CS1 (24) and CS2B (23) - These are chip select lines.  We’ll need to hook these up to some logic so they are set when the right address is being referenced by the CPU.  Also of note, for CS2B, the B means bar, which means it is active low.  This could also be written with a solid bar above it or as “CS2_” . 
* PA0-PA7 (2-9) , PB0-PB7 (10-17) - These are ports that will save or latch the data that comes in on the data lines, D0-D7.  We can use these to save the data bits after the CPU has moved on and is doing other things.
* RS0-RS3 (38-35) - These are the Register Select pins.  They are used for configuring the W65C22 chip.

Let’s have a look at how we’ll hook it up.

# Wiring up the W65C22 
First, we’ll hook up the clock, read/write signal and the data bus.

<img width="392" alt="image" src="https://github.com/user-attachments/assets/d94297df-68d1-47b6-8a48-1ab86d772c78" />

Now, to wire up the address, we want the W65C22 to be enabled and working when the address is 0x6000 up to a range.  
0x6000 in binary is: 0110000000000000

Looking at 0x6000 encoded as bits on the lines, it looks like:

<img width="594" alt="image" src="https://github.com/user-attachments/assets/6931a6a7-2077-4df3-9bf9-c9f40bcfcf98" />

| Bits of 0x6000 on the Address Line |
|---|

We’ll want to enable the W65C22 when bit 15 is low, but 14 and 13 are high.  And if we disregard all the other bits and only pay attention to those 3, the W65C22 will be enabled when any address between 0x6000 and 0x7ffff is being used.  Looking back at our earlier memory map for the ROM, we can see that chunk, it’s the fourth from the top.

<img width="654" alt="image" src="https://github.com/user-attachments/assets/e1709813-adf0-415c-bbb7-67c23efc1093" />

If we use this logic, our new memory map from the CPU’s perspective is:

<img width="429" alt="image" src="https://github.com/user-attachments/assets/216d220b-83fc-4e0e-92fc-0e75b1b424c6" />

| Adding the W65C22 to the Address Space |
|---|

To wire it up, we want the trigger condition it to be:
* 0 for Address bit 15
* 1 for Address bit 14
* 1 for Address bit 13

Section 3 of the W65C22 data sheets says both CS1 and CS2B must be set to 1 and 0 respectively for the chip to be enabled.

Since Address 13 should be 1 and so should CS1, we can wire these together directly.

For 14 and 15, we can use a couple NAND gates in series.

| <img width="759" alt="image" src="https://github.com/user-attachments/assets/e0c1e848-344f-4e8a-92ea-976869b01128" /> |
|---|
| New Address Decode Logic |

And lucky for us, we already have the first “A” NAND with address bit 15 tied to both inputs of a NAND gate that we used for enabling the AT28C256.  So we can reuse that and run a wire from that output to one more NAND gate in the 74HC00 Quad NAND.

Let’s have a look at our existing address decoder setup for the AT28C256:
<img width="1170" alt="image" src="https://github.com/user-attachments/assets/37c07339-749c-4e7f-9ecc-cc87e3e0475f" />

## Section 2.

The yellow line is coming from the output of the NAND that bring in A15 both inputs of a NAND gate on the 74HC00.  Let’s run a wire from that same output to a different input of a NAND on the 74HC00 and then for the other input, run a line from A14.  The output will then go to CS2B.

Let's drop the W65C22 on the bread board and hook up the clock, data, read/write and address decoding / CE wires.

The connections include:

**For WC65C22**
| WC65C22 Pin, # | Destination + Pin |  Details |
|---|---|---|
| VDD, #20 | +5 V Rail | Red wire, lower right on the WC65C22|
| VSS, #1 |  GND | Black wire, lower left on the WC65C22 |
| RESB, #34 | Reset Switch | Connect to right leg of reset switch (same as the 65C02) |
| CS2B, #23 (Chip Select 2 Bar) | 74HC00 pin 2Y, #6 (NAND output) | CS2 hooked up to address decoder logic |  
| CS1, #24 | 65C02 Addr 13 | |

**For 74HC00**
| 74HC00  Pin, # | Destination + Pin |  Details |
|---|---|---|
| 2A, #4 | C6502 A14 #24 | Addr 14 in |
| 2B, #5 | 74HC00 4Y #11 | Use existing output, NOT of Addr 15 |
| 2Y, #6 | WC65C22 CS2B, #23 | This is redundant since it is noted in the previous table |

Note that there may not be room near the 6502 for additional connections on the terminal strips for those pins.  You can get easy access by connecting to a terminal strip for the connected wire on the 28C256 ROM.

The power, ground, and CE and reset lines should look something like:

| ![PXL_20251113_221703651](https://github.com/user-attachments/assets/c05af91a-c12c-410f-9ea1-be18d18c00fb)|
|---|
| VSS/ground, VDD (+5V), CE and Reset Lines Hooked Up   |

The reset is a bit of a special case in that we’ll wire it to the bottom of the reset switch.  When we use the switch, it will trigger both the 6502 as well as the W65C22.

Here is a photo of the wire connected to the right lower leg’s terminal strip (column).

<img width="511" alt="image" src="https://github.com/user-attachments/assets/0d167f1f-08c3-4b36-af81-e1d034368bd7" />

| Reset wire connected to the bottom switch leg (on row 6) |
|---|

The yellow wire continues down and connect to pin 34 (RESB) of the W65C22.

Finally, there are a few other pins that need to be used to communicate with and configure how the W65C22 behaves.  These are the RS0-RS3 or Register Select pins.  We need to be able set the logical values of these inputs.  Since we are only using A13, A14 and A15 to enable the W65C22, we can use some of those other unused address lines for signaling the Register Select pins.  If we hook up the A0-A3 address lines, we can just set values in the Address from the CPU to set those values that we need.  So, if we want to set R0 and R1 as ones, and then R2 and R3 as zeros, we’d set those low bits of the address to those values.  That would look like 0011 in binary.  With the 0x6000 bit set to enable the W65C22, since 0011 in binary is 0x3 in hex, we’d get an address of 0x60003.

Hooking up those lines and the other data lines between the two chips should be like this:

<img width="1927" alt="65C02-65C22" src="https://github.com/user-attachments/assets/80bf1685-2a6f-4574-8eeb-34585f8a97b3" />


And of course the other connects to other parts of the board need to be done as well.  The total list of new connections we should have are:

### W65C22 to C65C02

* Register Select Pins
  * RS0 (38) → A0 (9)
  * RS1 (37)→ A1 (10)
  * RS2 (36)→ A2 (11)
  * RS3 (35)→ A3 (12)
* Read/Write
  * RWB (22) → RWB (34)
* Data Lines
  * D0 (33) → D0 (33)
  * D1 (32) → D1 (32)
  * D2 (31) → D2 (31)
  * D3 (30) → D3 (30)
  * D4 (29) → D4 (29)
  * D5 (28) → D5 (28)
  * D6 (27) → D6 (27)
  * D7 (26) → D7 (26)
* Address Line
  * CS1 (24) → A13 (23)
* Clock Line
  * PHI2 (15) → PHI2 (37) 

### W65C22 to 74HC00

* CS2B (23) → 2Y (6)
  * Don’t forget to wire the 74HC00 to the itself and also the 65C02 as described in Section 2

Here is a fuller schematic of the connection so far for the W65C22:

<img width="2536" alt="65C02-65C22 Fuller drawio" src="https://github.com/user-attachments/assets/1ab350d8-179f-4950-af74-23a581186459" />


| ℹ️ A Note About the Debugger and Wire Lengths |
|---|
|If you had the debugger hooked up, you’ll run out of room for the address lines monitoring when you connect the W65C22 to the address lines 0-3.  Not having enough rows to plug everything in to common busses will be a recurring problem.  In this case, to save having to remake wires for connections between A0-A3 → RS0-RS3, make these wires long enough to reach the far right side of the board.  The ones shown in the photo below work for Part 7, but may need to be moved in later lessons. |

Once that is all hooked up, it should look something like this:

<img width="1024" alt="image" src="https://github.com/user-attachments/assets/49b0f473-e44f-4a97-b3b5-1221224e6e26" />


# Where’s the Output?
We’ve hooked up the Versatile I/O Device.  Let’s see some output.

To check our work, we’ll hook up some LEDs to Port B of the W65C22.  Port B will save/latch the data we sent from the data line of the 6502.  Then as we run the program, we can update the values sent to the W65C22 to make some the patterns of the LEDs.

We’ll hook up the LEDs from Port B1-B7 each to an anode of an LED.  You can tell the anode of the LED by the length of the wire leg.  The longer leg is the anode (+).  The shorter is the cathode (-).

We’ll also add a resistor between the LED’s cathode and ground to limit the current through the LED so it doesn’t burn out.  With 5V and most red LEDs, the correct value of a resistor is 220 Ohms.

Once wired up, it should look like:
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/b6d8ca15-0d90-4993-84e0-2ad964810240" />

# Programming a Lightshow
Now that it is all hooked up, let’s write a program that will:
* Configure the W65C22
* Send some data to the W65C22
* Hopefully see some lights dance!
Let’s revisit the previous program:
```python
# Still initialize everything to 0xea
code = bytearray([0xea]*(32*1024))

# Adjust a couple areas of the ROM data.
# The 6502 reset vector location is 0xfffc, so for the AT28C256, that is 0x7ffc and 0x7ffd  
# We do this as 0x00 and then 0x80 as 6502 stores integers in a little endian format
code[0x7ffc] = 0x00
code[0x7ffd] = 0x80

# Store the value 0x42 in the Accumulator
code[0x0000] = 0xA9
code[0x0001] = 0x42

# Then write that value to memory address 0x6000 
code[0x0002] = 0x8D
code[0x0003] = 0x00
code[0x0004] = 0x60

with open("save_42.bin", "wb") as out_file:
  out_file.write(code) 
```
First, let’s reformat things to be a little clearer since we’ll be adding more commands.

Let’s put the meat of the program in a separate section.  This is just a code formatting change and it should produce the same result for now.
```python
code = bytearray([
  0xA9, 0x42,       # Store the value 0x42 in the Accumulator
  0x8D, 0x00, 0x60  # Write that value to memory address 0x6000
])

# For the remainder of the 32KB, will with 0xea 
rom = code + bytearray([0xea] * ((32*1024)-len(code))

# Setup init vector to point to the beginning of EEPROM memory
rom[0x7ffc] = 0x00
rom[0x7ffd] = 0x80

with open("save_42.bin", "wb") as out_file:
  out_file.write(code)  
```
With that done, now we can modify the code part a bit more cleanly.

First, let’s figure out how to configure the W65C22.  Looking at [the datasheet](https://www.westerndesigncenter.com/wdc/documentation/w65c22.pdf#nameddest=3.3%20Chip%20Select%20(CS1,%20CS2B)), we can see in  Section 2 and Table 2-1,  “W65C22 Memory Map of Internal Registers”.

The first thing we want to do is set the data direction for the register for Port B.  We do this by writing to the W65C22’s register select pins.  And since we mapped these pins to the low bits of the 0x6000 address, we just need to select which bits by encoding them in the address.  So let’s see which bits we need to set in order to latch/save some data.

We need to choose which direction we want to use for Port B.  Table 2-1 shows if we set the bit value for the second bit, we’ll be configuring the direction for each of the Port bits using the value from the Data lines.  To do that, we use the address 0x6002.  In table 2-2, it says we use a “1” for each bit to configure it for output.  Since there are 8 bits, 11111111 = 0xff in hex.  So we want to write 0xff to 0x6002 to put it into the correct mode.  Let adjust our program to write 0xff rather than 0x42 and then write to 0x6002 rather than 0x6000.  That should look like:

```python
code = bytearray([
  0xA9, 0xff,       # Store the value 0xff in the Accumulator
  0x8D, 0x02, 0x60,  # Write that value to memory address 0x6002 to configure
                    # the W65C22.  0xff at 0x2 means all Port B bit are for output.
])
...
```
Now at this point, we are ready to write the data to be latched into Port B.

Since each bit of the Port B has an led, let’s use an alternating pattern: 01010101 which in hex is 0x55.  And then let’s do another after that, we’ll do the other alternating patter: 10101010 which is 0xaa.
```python
code = bytearray([
  0xA9, 0xff,       # Store the value 0xff in the Accumulator
  0x8D, 0x02, 0x60, # Write that value to memory address 0x6002 to configure
                    # the W65C22.  0xff at 0x2 means all Port B bit are for output.
  0xA9, 0x55,       # Store the value 0x55 in the Accumulator
  0x8D, 0x00, 0x60, # Write that value to memory address 0x6000
  0xA9, 0x55,       # Store the value 0xaa in the Accumulator
  0x8D, 0x00, 0x60, # Write that value to memory address 0x6000
])
...
```
And one last addition.  Let’s keep doing the same instructions from line 6 through 10 continuously.

We can use the JMP instruction to jump to that part of memory.  The jump opcode is 0x4c and the following bytes are the address to jump to in little endian format.  Since we want to start at the 5th byte, and the CPU has us memory mapped to 0x8000, the jump location is 0x8005.

     0x4c, 0x05, 0x80  # Jump back to 0x8005

And that is it.  Our new lightshow program is:
```python
code = bytearray([
  0xA9, 0xff,       # Store the value 0xff in the Accumulator
  0x8D, 0x02, 0x60, # Write that value to memory address 0x6002 to configure
                    # the W65C22.  0xff at 0x2 means all Port B bit are for output.
  0xA9, 0x55,       # Store the value 0x55 in the Accumulator
  0x8D, 0x00, 0x60, # Write that value to memory address 0x6000
  0xA9, 0x55,       # Store the value 0xaa in the Accumulator
  0x8D, 0x00, 0x60, # Write that value to memory address 0x6000
  0x4c, 0x05, 0x80,  # Jump back to 0x8005
])

rom = code + bytearray([0xea]* ((32*1024) - len(code)))

# Setup init vector to point to the beginning of EEPROM memory
rom[0x7ffc] = 0x00
rom[0x7ffd] = 0x80

with open("light_show.bin", "wb") as out_file:
  out_file.write(rom)  
```
Compile and flash, and if everything is happy, it should look like:

https://github.com/user-attachments/assets/8d7461ef-f592-4acd-95e5-1180a836fcba

If something looks funky and the pattern doesn’t alternate, check your wiring.  I had to!

After you get that working you may wonder how in the world we can write any more interesting programs when we have to manage all these predefined machine codes, offsets and so forth.  There are many tools for generating machine code, but the simplest tools commonly used are called assemblers.  In the next section you'll learn how we can write more readable and manageable programs.

[Section 8: Assembly Language](https://github.com/casten/the6502/wiki/Part-8%3A-Assembly-Language)

If you want to do some debugging and learn another 6502 instruction, ROR, here is an optional exercise:  [Walking LED Example](https://github.com/casten/6502-Debugger/wiki/Walking-LED-Example)

## Follow Up Questions
1.  We are using standard breadboards here.  Do you think it would be easier with pre-wired Printed Circuit Boards that you either plugged or soldered the chips into?
  a. Might you think about what each individual lines does as much?
  b. How about where the signals are for each of the components?
2.  Are your wires more or less messy than the photos in the lesson?
  a.  Does this matter to you?
  b.  Have you had any problems with loose/buggy connections so far?  If so, what solutions might be helpful to reduce the clutter/routing but still allow for a line-by-line understanding of all of the components? 

