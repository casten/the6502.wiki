In the last lesson we attempted to simplify our Hello World! program by using subroutines.  Unfortunately, we ran into a problem when the JSR instruction tried to write to memory to keep track of where it needed to return to.  We had no writable memory.  In this lesson, we’ll work to remedy that by adding some memory.

The memory we’ll use is a AS6C62256 32k SRAM IC.  The datasheet [can be found here](https://www.alliancememory.com/wp-content/uploads/AS6C62256-23-March-2016-rev1.2.pdf).  Some details about it:

Made by Alliance Memory Inc

Stores 262,144 bit or 32KB of memory.

We’re using a 28 pin PDIP (Plastic Dual Inline Pin) package.

We’ll refer to it as 6C62256 from here on out.  The pin configuration is as follows:

| <img width="264" alt="0b83584c-f77b-451d-a405-432b9b217ee5" src="https://github.com/user-attachments/assets/57bb0bec-0aa6-40bd-9d9b-b5e41436f6be" /> |
|---|
| AS6C62256 RAM Pin Out |

| Pin Name | Pin # | Description |
|---|---|---|
| A0-A14 | 10-7, 25, 24, 21, 23, 2, 1 | Address Pins |
| DQ0-DQ7 | 11-13, 15-19 | Data Lines |
| Vss | 14 | Ground |
| Vcc | 28 | =5v / Power |
| CE# | 20 | Chip Enable, Active Low |
| OE# | 22 | Output Enable, Active Low |
| WE# | 27 | Write Enable, Active Low |

The Vss (Ground), Vcc (+5V) connections are straightforward.

# A Diversion into Breadboard Land
If our breadboard had more rows, we could just connect the RAM in the next row for each respective pin column.  However when we run the PDIP packages across the gaps in the breadboard, we only have 2 or 3 available rows on each side.  But we keep adding ICs.  In the configuration we have shown in this workshop, the bottom row, we have only two rows.  But to some of those address lines, we’ve wanted to connect:

* The 28C256 ROM
* The 65C22 Versatile Interface Adapter
* The Debugger

and now

* The 6C62256 memory chip.

To fit them all side by side, our breadboard would need to support +2, or 7+ rows.  The standard is 5, and there exist 6 row versions, but they are uncommon.  K&H Manufacturing makes them, but you have to inquire about price!

| <img width="964" alt="89600922-ace2-4d2d-b22b-81d3b3ec4e78" src="https://github.com/user-attachments/assets/188a2a9b-48b5-4f9a-87c4-84a8d6830499" /> |
|---|
| A Rare 6-Row Breadboard from https://www.kandh.com.tw/ad-series-ad-series.html |

Ones with 7 or more rows may have never been manufactured.

So the way we have been dealing with this is by daisy chaining across the terminal strips of subsequent components.  The 6502’s addresses connect to the ROM, the Versatile Interface Adapter (VIA) connects to the terminal strips of the ROM.  We’ll continue this with the RAM.  But since the RAM needs to be connected to more address lines than the VIA, we’ll connect the RAM to the ROM and then the VIA to the RAM.  For all the Address and Data lines, everything more or less goes straight across.

<img width="791" alt="image" src="https://github.com/user-attachments/assets/097c94cf-1e6c-4c63-ac3d-77e5dd8c7561" />

So far it should look something like:

| <img width="1024" alt="image" src="https://github.com/user-attachments/assets/7c00f5b7-bfeb-4542-90d1-a41688c763a1" /> |
|---|
| Address and Data between ROM and RAM. |

# WE#, CE#, OE# and

The last three lines are Write Enable, Chip Enable, and Output Enable.

The write enable for the 6C62256, as evidenced by the #, is active low.  That means when it is low, it expects to be written to.  And coincidentally(?), when the 6502 has the read/write pin low, it is expecting to write the data out.  Since these are the same, we can wire the WE# right to the Read/Write pin of the 6502.

What about CE and OE?  We only want it to be enabled when we are reading the desired range of the memory address space.  As we saw at the end of Part 10, the 6502 wanted to write to 0x01fd and 0x01fc.  Let’s look at the data sheet to understand what the expectation is for the stack memory operations of the system.

Section 4.10 of the 65C02 Data sheet says:

<img width="663" height="166" alt="61e42694-525d-4ccc-b191-91934d597323" src="https://github.com/user-attachments/assets/30a6af5a-51a5-44d2-bd74-82a161eec613" />

We should definitely support that range of 256 bytes between 0x100 and 0x1ff.  We also would like to support more memory than just the stack.  Looking back at our current memory map from Part 10.

<img width="429" alt="438983a1-5675-45ea-a924-b74b01bcf462" src="https://github.com/user-attachments/assets/ea8d6b88-0936-4964-acc0-589ace383667" />  

| The Memory Map So Far |
|---|

Let’s go ahead and plan to to use 0x0000 through 0x3fff.  This will give us:

| Mapped Range | Size in Bytes | Our Use |
|---|---|---|
| 0x0000 - 0x00ff | 256 | Normal Memory |
| 0x0100 - 0x01ff | 256 | Stack Memory |
| 0x0200 - 0x3000 | 11K | More Normal Memory |

Now let’s update out memory map with this info.  
We can also add some more info to the table to help make it a bit more readable.

<img width="558" alt="14f4d97c-ec9b-48aa-8dda-0faf8dded06f" src="https://github.com/user-attachments/assets/5136f262-6994-49ea-b144-780c1d5d904b" />

| The Memory Map with RAM Added. |
|---|

To have the RAM respond to 0x0000 through 0x3FFF, the bits look like:

```
0x0000 = 0000 0000 0000 0000
0x3fff = 0011 1111 1111 1111
```

We want to enable the chip when the top two bits, A14 and A15, are low.  If that were it, we’d just run those wires across and be done.  Unfortunately, there is a complication.

# Timing is Everything
It turns out that when the CPU is writing data to the address lines, it takes some time for it to get everything in order.  As it is setting the addresses and data, just looking at the values of the lines is not enough.  The CPU needs some time to flip all the bits for the address and data and it may not be clear when it is ready for the data to be read.

Image the case where it wants to write some data to the bus and it starts doing its internal work to update the values of the address and data.  It might update the Address lines first, and then the Data lines next.  If this was the case, if the RAM chip saw the address lines get into the right state, it might start reading before the data had been written to the data lines, so the wrong value would be written to memory.  Or perhaps the previous instruction was a read from RAM, the RAM was paying attention to the address lines, and then the data was written before before the address had been updated.  The same goes for the read/write signal.

The way this is solved is by including the clock signal in our logic to determine when the RAM chip should start doing work.  After examining the timing diagrams for the 65C02 and the 6C62256, we can determine that as long as we wait for the clock signal to be high, the CPU will be ready.

For a detailed explanation of all of this, see Ben Eater’s excellent video, [RAM and Bus Timing on YouTube](https://www.youtube.com/watch?v=i_wrxBdXTgM).

The solution we’ll use is to ensure that we don’t set the 6C62256’s Chip Select to low unless the clock signal is high.  We’ll again employ one of the NAND gates in our trusty 74HC00 Quad NAND IC and use Address 15 + the Clock signal as inputs.   We want the following logic:

| Clock| Address 15 | Output to CE# (1=disabled) |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Clock NAND’s with Address 0 looks like:

| Clock| Address 15 | Clock NAND Addr0 |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

So we’d like to switch the last two cases.  We can do that by inverting Address 0 by NAND'ing with itself.

| Clock| Address 15 NAND Address 15 | Clock NAND (Addr0 NAND Addr0) |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 0 | 1 |
| 1 | 1 | 0 |
| 1 | 0 | 1 |

<img width="805" alt="388902c1-c01c-4889-8308-0a13e867e773" src="https://github.com/user-attachments/assets/8ee9724b-c8b7-4f67-853a-6e98db9d1e80" />

Again, we don’t have room above the 65C02 for the line from A14 to OE#.  But we can run it from the A14 line of AS6C62256 pin on the lower left corner.

Similarly for A15, but conveniently, we already have that brought down for the Versatile Interface Adapter.  The yellow wire circled in the image below is a reminder of where you can get that signal from.

<img width="729" alt="a9013d70-6f00-4e7d-b536-e1e22c6ee97c" src="https://github.com/user-attachments/assets/b7cbb874-d422-4376-a2f4-16b0d35f7f72" />

We can use the NAND gate just to the right in the upper right corner of the 74HC00.   One input will reuse the output from its neighbor the #4 NAND gate that is inverting A15.  The other input is the clock signal which you can see in the above photo as the white wire.  We can cut that wire, plug that into the row for the #3 NAND gate and then run a new wire from the same row out to where this wire was originally going, pin 34 of the W65C22.

Finally, it’s a good practice to tie any unused inputs down.  We’ll connect the unused NAND 1 to Vcc/+5V.

Hooking it all up, we should have something like:

![59019853-4631-462a-af62-5d23f0cde443](https://github.com/user-attachments/assets/76397006-f3bf-46ea-a178-0aa2bf535252)
| RAM Fully Wired Up |
|---|

Here’s a close up of the NAND decoding wiring:

![ba5f550e-f8e7-4fac-8d1c-69aee6be1d1e](https://github.com/user-attachments/assets/f5dcb5ed-5242-4927-97b3-0b3a8a054a61)

With that done, we should have everything we need to be able to return from our subroutines.

Previously when we read from the stack, we got garbage, but now:

```
1000000001101010   01100000   806a r 60  62. rts (ReTurn from Subroutine)
1000000001101011   10001101   806b r 8d  62.    Busy Cycle*
0000000111111000   11000110   01f8 r c6  62.    Busy Cycle*
0000000111111001   00001110   01f9 r 0e  62.    Read from Stack Ptr Low-Byte
0000000111111010   10000000   01fa r 80  62.    Read from Stack Ptr High-Byte
1000000000001110   10000000   800e r 80  21. Continue from calling code
```

So it’s all working.

# Some Code Improvements

One of the problems you might notice with the display is that if you reset the board, the display doesn’t reset.  There is no reset pin, so when we reset, it maintains its previous state.  If you run the program again, it starts writing again where it left off.  Here is a photo where it was run twice:

<img width="838" alt="186d9fc0-1bb5-4060-acea-b562500c0dff" src="https://github.com/user-attachments/assets/217bfd06-a886-43ca-9fbe-b8d41fb1d560" />
| Hello World He? |
|---|

If we look at the datasheet for the LCD Controller, the first instruction in Table 6 shows “Clear display” which is 0 0 0 0 0 0 0 1.  So we can add that to our program’s startup code:

<img width="721" alt="9737d9e1-849e-49cd-8e37-1a4bcebc4766" src="https://github.com/user-attachments/assets/3b8eb091-3294-465a-8987-b1aaf141010d" />

If you compile and reprogram the ROM, when you hit the reset button, the screen will clear at the beginning.

Here it is:  
![helloworld](https://github.com/user-attachments/assets/784c2556-b38c-4b3e-b8c4-49221dd8a53e)

We've made it to the end of the workshop!  
We'll wrap everything up in the last section.
[Part 12: Conclusion](https://github.com/casten/the6502/wiki/Part-12%3A-Conclusion)


# Follow Up Questions 

1. Looking at our final memory map, we’ve got some big chunks of the address space unused.  
   a. How could we shrink those spaces given the techniques we have been using?  
   b. For what our computer is capable of now, how useful would that extra memory be?  

2. Recall the Stack memory range is 0x0100 through 0x01ff.  How many bytes is this?  
   1. Each time we call JSR, the return address is pushed on the stack.  How many times can we call a subroutine safely?  Why?  
   1. Could we have a subroutine call itself?  
      1. If so, could we do it safely?  
      1. Could we write a program that was aware of the remaining stack and determine if it was safe to make a subroutine call?  

3. The kit comes with a 1Mhz oscillator.  That’s one million cycles per second!  
  a. Does the current program work properly at that clock speed?  
  b. What factors might contribute to instability of our system at this speed?  

4. Rather than spanning the busses from component to component in a daisy-chain manner, what might another wiring strategy be?  
  a. Is there enough room to pull that off with just two boards?  
  b. Would any additional resources be needed?  
