We’ve wired up the EEPROM, but there’s nothing on it.  So how do we program it?  And what should we put on it to read.  To get started, let’s reproduce the the behavior we previously had with the resistors that always returned 0xea, the No Op instruction.

The AT28C256 supports 32KB of data.  We’d like to fill up that data up with a bunch of 0xea byte values.  What will we need to do this?  We’ll need:

* a data file fill of 32K of 0xea values.
* a programmer
* a utility that will talk to the programmer and fill the EEPROM with those 32K 0xea values.

First, let’s write a small Python program to generate the our Many EA program.

    code = bytearray([0xea]*(32*1024))
    with open("rom.bin", "wb") as out_file:
        out_file.write(code)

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

2.At the top left File menu, choose Load and then navigate to and choose the rom.bin file you made with the Python program.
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
| <img width="1043" height="881" alt="image" src="https://github.com/user-attachments/assets/033319af-d76c-405b-9fcc-d76553172fea" /> |
|---|
|All the Wires|

Perform the reset sequence and if you’ve wired everything up correctly, and in the Web Debugger, you should see the familiar:
<img width="1000" height="437" alt="image" src="https://github.com/user-attachments/assets/0e1e56ab-0fae-4563-a33b-ac56a6a29cc8" />

And there are our ea’s.  But this time they came from the EEPROM, not the hard coded resistors.

We’ve successfully hooked up the ROM and read a simple program from it.  Let’s make a few more changes to our program to have it make a bit more sense and let us see that we are really programming the 6502 as we expect.

# A Minor Code Change 
Our existing program (what writes code) looks like:

    code = bytearray([0xea]*(32*1024))
    with open("rom.bin", "wb") as out_file:
       out_file.write(code) 


