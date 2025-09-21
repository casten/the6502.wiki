We’ve wired up the EEPROM, but there’s nothing on it.  So how do we program it?  And what should we put on it to read.  To get started, let’s reproduce the the behavior we previously had with the resistors that always returned 0xea, the No Op instruction.

The AT28C256 supports 32KB of data.  We’d like to fill up that data up with a bunch of 0xea byte values.  What will we need to do this?  We’ll need:

* a data file fill of 32K of 0xea values.
* a programmer
* a utility that will talk to the programmer and fill the EEPROM with those 32K 0xea values.

First, let’s write a small Python program to generate the our Many EA program.

```python
    code = bytearray([0xea]*(32*1024))
    with open("rom.bin", "wb") as out_file:
        out_file.write(code)
```

This program makes an array of bytes with the byte value 0xea 32K times and writes it to a file named rom.bin.  We’ll save this program as 32K0xea.py.
Let’s run with program from the command line with the command:

    python 32K0xea.py

When we are done, we’ll see the file rom.bin.  We can inspect it with a hex editor or use a command line tool to view it.  Some examples include:

    linux + max: xxd rom.bin
    windows power shell: Format-Hex rom.bin

For flashing the file to the EEPROM, you can use Mini Pro for Linux or Mac. 

For Windows, you can use the driver that came with your T48 programmer.  If you have a XGecu, you can grab it here: http://the6502.com/bin/XgproV1296_Setup.exe

To flash:
1.  Be sure the programmer is detected and shown at the bottom of the screen like:
<img width="822" height="67" alt="image" src="https://github.com/user-attachments/assets/c95e3b44-42f6-4652-844c-6494cf98e775" />

If it doesn’t show up, be sure the USB cable is properly connected.  After that, check that the driver is installed properly.

2.  At the top left File menu, choose Load and then navigate to and choose the rom.bin file you made with the Python program.
After successfully loading, you should see the preview show all the EA data values.  It should look like:
<img width="1185" height="889" alt="image" src="https://github.com/user-attachments/assets/86a86676-5d33-4bd6-834a-f378099d10c8" />

3. Unlatch the ZIF lever, place the EEPROM in the ZIF socket in the orientation shown on the programmer, and then gently return the latch to the closed/locked position.

4. Click the “PROG.” icon to show the programming dialog.  Click “Program”. When it is done, it should look like:  
<img width="1184" height="883" alt="image" src="https://github.com/user-attachments/assets/aad1af3a-e248-4593-9ee7-7ecd9feed67e" />

5. Unlatch the ZIP lever, remove the AT28C256, and reinsert it back into the breadboard.  Be sure it is properly oriented (notch to the left) and aligned with the power and ground in the upper left and lower right corners. 

# And… Drum Roll…

After putting the AT28C256 back in the breadboard, hook back up the debugger.  This will include:
* The 16 total address watching lines
* The 8 data watching lines
* The power, ground, clock and r/w watch.

It may start to become a bit of a rats nest.  Hopefully we’ll get better at this as we practice!

It should look something like:
<img width="1043" height="525" alt="image" src="https://github.com/user-attachments/assets/52b0e100-0081-4be7-9d0f-428fe815d3a9" />

| All the Wires |
|---|

Perform the reset sequence and if you’ve wired everything up correctly, and in the Web Debugger, you should see the familiar:
<img width="1000" height="437" alt="image" src="https://github.com/user-attachments/assets/0e1e56ab-0fae-4563-a33b-ac56a6a29cc8" />

And there are our ea’s.  But this time they came from the EEPROM, not the hard coded resistors.

We’ve successfully hooked up the ROM and read a simple program from it.  Let’s make a few more changes to our program to have it make a bit more sense and let us see that we are really programming the 6502 as we expect.

# A Minor Code Change 
Our existing program (what writes code) looks like:

```python
    code = bytearray([0xea]*(32*1024))
    with open("rom.bin", "wb") as out_file:
       out_file.write(code) 
```

We are filling up the entire 32K of data and if we think about that as offsets from the data file, it goes from 0x0000 to 0x07fff.  But to make sure it is available we hooked up the highest bit, bit 15 so CE.  So the processor is accessing 0x8000 to 0xffff, but since there is no bit 15 on the ROM, it just sees it as 0x0000 to 0x07fff.  This is kind of tricky, but it means when the processor accesses 0xfffc (1111111111111100 in binary), the rom only sees the last 14 bits, e.g. 0x7FFC (111111111111100 in binary).

Another way to think about this is by what is typically called a memory map.  One program or system has a memory address space it uses, but that maps to another used by another program or system.

It can be visualized like this:

<img width="654" height="475" alt="image" src="https://github.com/user-attachments/assets/1f5fe8d6-69ab-4bf8-8fca-d8ca33353101" />

| 6502 to AT28C256 Memory Map |
|---|

That means if we want to access the memory of the AT28C256, we need to translate the address back and forth.  For example, the 6502 will look at address 0xfffc and 0xfffd for the starting program address.  This will read the memory location 0x7ffc and 0x7ffd.

If we want to write a program at the beginning of the memory of the ROM (0x000 of the ROM memory map), that address would be at 0x8000 of the 6502.

Let’s adjust our program to do the following:

* Fill in the reset vectors to tell the 6503 to read from the beginning of memory of the AT28C256, e.g. 0x0000 for AT28C256 and 0x8000 for 6502.
* Write a program starting at 0x000 of the AT28C256 (6502 address 0x8000)

```python
   # Still initialize everything to 0xea
   code = bytearray([0xea]*(32*1024))
   # Adjust a couple areas of the ROM data.
   # The 6502 reset vector location is 0xfffc, so for the AT28C256, that is 0x7ffc and 0x7ffd  
   # We do this as 0x00 and then 0x80 as 6502 stores integers in a little endian format
   code[0x7ffc] = 0x00
   code[0x7ffd] = 0x80
   with open("rom.bin", "wb") as out_file:
      out_file.write(code)
```

For the program, let’s do something fairly simple.  Let’s start by loading the value 42 into a register named the accumulator.  This is done with the LDA (LoaD A) instruction, and we’ll use the version that uses an immediate value since we are going to just specify 0x42.

Looking at the datasheet in Table 6-4 on page 28, we can find that LDA for immediate, indicated by the # column) is the hex value 0xA9.  Those lines in our program would look like:

```python
    code[0x0000] = 0xA9
    code[0x0001] = 0x42
```

Next, let’s store that value to a memory address.  That is the STA (Store from A) instruction.  We want to store it at a specific absolute memory address, so that is using the ‘a' column and the opcode is 0x8D.  Then the next two bytes are the memory location.  Let’s store it at memory location 0x6000.  So it would look like:

```python
    code[0x0002] = 0x8D
    code[0x0003] = 0x00
    code[0x0004] = 0x60
```

Combined it looks like:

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
    with open("write_42.bin", "wb") as out_file:
       out_file.write(code)
```

Run our python program to generate a new program file, write_42.bin.  Loading in Xgpro we can see our program at address 0x0000:
<img width="738" height="64" alt="image" src="https://github.com/user-attachments/assets/b9cd0b81-b2a4-4f69-a4ca-5d08f25918cf" />

Scrolling down to 0x7fff, we can our reset vector address pointing to our program:
<img width="736" height="40" alt="image" src="https://github.com/user-attachments/assets/4ae260c9-0d74-430d-b222-72c6cab27286" />

Flash write_42.bin to the EEPROM and fire up the debugger.  We see:
<img width="990" height="540" alt="image" src="https://github.com/user-attachments/assets/1f9e571f-b432-49db-8dbe-05ecde313942" />

| The output of the write_42.bin program. |
|----|

Looking at the output for each lines we see:

*  1-7: the normal reset sequence
*  8-9: the program start location we coded
*  10-11: our instruction for the CPU to load 0x42 into the accumulator register
*  12-14: the instruction to save the value in the accumulator to memory location 0x6000
*  15: The CPU making a request on the bus to store the value 0x42 at address 6000

And then it goes back to executing 0xea No Ops.  So that looks good.  But what about this line 15, what is going on there?

Since we requested the CPU to write the value in the accumulator to memory, it did so.  And you’ll notice we have a W or write there.  Up until now, everything has been reads, but now we’ve had it perform a write.

But what was the result?  Well, as you may recall, the only thing we have mapped to the bus is the EEPROM which is only mapped to and listening for requests with the highest bit, A15 high. 0x6000 doesn’t have that bit set, so nothing happens.  Nothing is listening to the bus when that bit is low.  So for now, nothing happens.

But we’ve got all that unmapped address space below 0x8000 available to be used.  So let’s use it to do something.  In the next lesson we’ll hook up something to listen to a part of that address space.