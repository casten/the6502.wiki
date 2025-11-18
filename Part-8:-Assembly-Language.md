In the last lesson we hooked up the W65C22 Versatile Interface Adapter to the 6502 and made some LEDs light up and make patterns.  We wrote a Python program to generate the binary image to flash the ROM with our program as well as initialization code for the 6502 to find our program at.

But as our program grows in size and complexity, writing a python program to create an image containing a 6502 machine language program will be very cumbersome.  In the early days of computing, coding was done like to the point of punching holes in cards and stacking them up to provide the computer the program.  Here is a good sized deck of punched cards with a program:

<img src="https://github.com/user-attachments/assets/fdbb42ed-caac-4181-bc30-60fc605e9f5a" width="600">

| [from: commons.wikimedia.org/wiki/File:Punched_card_program_deck](https://commons.wikimedia.org/wiki/File:Punched_card_program_deck.agr.jpg) |
|---|

But as computers became more powerful tools, developers wrote programs called Assemblers that let users write in Assembly Language to make this process easier to read, write and manage.

Let’s convert our existing program into Assembly Language.

The first part of our program loads 0xFF into register A (the Accumulator), and the writes that value out to address 0x6002 to set the configuration of the W65C22.  It looked like:

```python
code = bytearray([
  0xA9, 0xff,       # Store the value 0xff in the Accumulator
  0x8D, 0x02, 0x60, # Write that value to memory address 0x6002 to configure
                    # the W65C22.  0xff at 0x2 means all Port B bit are for output.
```
We can do that same thing in assembly with the following syntax:

<img width="250" alt="image" src="https://github.com/user-attachments/assets/4e91bc96-a1af-4255-a7d0-c2e79f8f8268" />

Some things to notice and know:

* We have some leading whitespace (spaces in this case) before the code on each line.  This has important meaning and can’t be skipped.  Later we’ll put things in without leading whitespace.
* Line 1:
  * “lda” is the LOad A instruction.
  * The argument “#$ff” 
    * The # indicates to use the “immediate addressing”.  Without it, rather than using the A9 opcode, it would use A5 which is NOT what we want!  That # is important for this.
    * The $ means the next digits are in hexadecimal.
* Line 2:
  * “sta” is the STore A, same as the 0x8D instruction
  * $6002 is the hex address 0x6002 

We’ll save these two lines in our program light_show.asm.

# The vasm Assembler

Now that we have our assembly program, we can use a tool called an Assembler to compile the .asm code into a binary file.  We’ll use one called [vasm](http://sun.hasenbraten.de/vasm/).

Let’s get the vasm tool to compile our program.  You can grab compiled versions here:

http://sun.hasenbraten.de/vasm/index.php?view=binrel

Be sure to grab the vasm6502_oldstyle_*.zip for your platform, e.g. vasm6502_oldstyle_Win64

From the command line, execute it as follows:

    .\vasm6502_oldstyle.exe -Fbin .\light_show.s

It will generate an a.out file.  If we look at it with the xxd utility, we see:

    PS C:\Users\caste\Documents\6502\asm> xxd a.out
    00000000: a9ff 8d02 60    

There we have the code from our array.  But we can’t flash this to our board.  It needs to be 32KB and also have the initialization vector.  We also have to tell the tool that the CPU expects this ROM image to start at offset 0x8000.  Let’s handle that last part first.

```asm
  .org $8000
  lda #$ff
  sta $6002  
```

That will let the assembler perform any subsequent calculations properly.

Similarly, we can have the assembler put our initialization vector at the 6502’s starting address, 0xfffc.  We use the .org with a new directive, the .word directive to indicate the word 0x8000, the memory mapped location of the ROM.

That looks like:

```asm
  .org $fffc
  .word $8000 
```

The full program looks like:

```asm
  .org $8000
  lda #$ff
  sta $6002
```
  
  .org $fffc
  .word $8000 

To assemble this, we need to use a slightly different command line syntax so it:

* can recognize the “dot directives”
* will fill in unused bytes with 0xea (note that you need v1.8h for the -pad option to work)

The new command and output should be:

```bash
.\vasm6502_oldstyle.exe -pad=0xea -Fbin -dotdir .\light_show.s
vasm 2.0c (c) in 2002-2025 Volker Barthelmann
vasm 6502 cpu backend 1.0b (c) 2002,2006,2008-2012,2014-2025 Frank Wille
vasm oldstyle syntax module 0.21a (c) 2002-2025 Frank Wille
vasm binary output module 2.3e (c) 2002-2025 Volker Barthelmann and Frank Wille

org0001:8000(acrwx1):              5 bytes
org0002:fffc(acrwx1):              4 bytes
```

Now we can look at the first 16 bytes of output with xxd as follows:

```bash
xxd -l 16 a.out
00000000: a9ff 8d02 60ea eaea eaea eaea eaea eaea  ....`...........
```

We can see our expected data there as well as the additional 0xea padding.

Next we check the end with

```bash
xxd -s 0x7ff0 -l 16 a.out
00007ff0: eaea eaea eaea eaea eaea eaea 0080 0000  ................
```

Here we see 0xea’s leading up to the final 0x8000 and the last 0x0000 word we added.

# Walking the LED

Now that we have a more compact way to write our program, let’s make some changes to it and have it do something different.  We’ll make light up a couple leds and then have them walk down and then reappear at the other side.  We’ll do this by doing what is called a bit-wise rotation of the data in the Accumulator.  The sequence should look like:

```
step 1: 00000101
step 2: 00001010
step 3: 00010100
...
```

When the bits get to the end, they should reappear on the right side.

Let’s look at our updated program and add the setting of the A register with 5 and then writing A to 0x6000.

```asm
  .org $8000
  lda #$ff
  sta $6002
  
  lda #$05
  sta $6000

  .org $fffc
  .word $8000 
```

Next, we’ll add the rotate instruction and then after that have it jump back to the load 0x6000 location with the contents of A (which had been rotated). 

Also, this program is starting to get longer with different parts.  We can add comments in the source code.  These have no effect on what it does.  Comments just make it easier for us to read the file.  Comments start with the semicolon symbol ';'.  After that, everything is ignored.

Here is the code with the jump, rotate right and some comments added.

```asm
  .org $8000  ;Map the program to memory address 0x8000
  lda #$ff    ;Load A with 0xff, the value that means all registers 
              ;  should be outputs
  sta $6002   ;Write A to address 6002.  This will configure the W65C22.
  
  lda #$05    ;Put 5 in A.  Bitwise it looks like 00000101
  sta $6000   ;Write the value in A to the W65C22 to light up the leds.
  ror         ;rotate A by one right. 00000101 would become 10000010 
  jmp $8008   ;continue running at 0x8008 (line 7 here) 

  .org $fffc
  .word $8000 
  .word $0000
```

That looks good, but you’ll notice the jmp location is 0x8008.  We had to calculate that by hand by counting the bytes of the program.  What a pain!

Luckily, assemblers support “labels” that will do the calculation for us.  Then we can just just to the label.  Let’s give that a try.

# Labels

Labels are put all the way to the left with no spaces.  We can use this not only for where we want to jump to, but also for other locations as well.  For example, the beginning of the program that runs after reset.  Let’s add those:

```asm
  .org $8000  ;Map the program to memory address 0x8000

reset:
  lda #$ff    ;Load A with 0xff, the value that means all registers 
              ;  should be outputs
  sta $6002   ;Write A to address 6002.  This will configure the W65C22. 
  lda #$05    ;Put 5 in A.  Bitwise it looks like 00000101
 
loop:
  sta $6000   ;Write the value in A to the W65C22 to light up the leds.
  ror         ;rotate A by one right. 00000101 would become 10000010 
  jmp loop    ;continue running at loop 

  .org $fffc
  .word reset
  .word $0000
```

Let’s assemble this and look at the output.

```bash
PS C:\Users\caste\Documents\6502\asm> .\vasm6502_oldstyle.exe -pad=0xea -Fbin -dotdir .\light_show.s
...
org0002:fffc(acrwx1):              2 bytes
PS C:\Users\caste\Documents\6502\asm> xxd -l 16 a.out
00000000: a9ff 8d02 60a9 058d 0060 6a4c 0880 eaea  ....`....`jL....
```

Analyzing the output and adding come color for easy comparing:

<img width="561" alt="image" src="https://github.com/user-attachments/assets/853958d5-685e-481b-911b-061649de0d94" />

That looks good.

Let’s flash that to the ROM and see what it looks like.  Is it as we expect?

https://github.com/user-attachments/assets/5222ed14-8d24-4da9-8568-cb6cf55f0d2c

It looks pretty good.  But what is going on with the pair of LEDs when they scroll off the side?  It seems to be missing for a cycle after passing the boundary.  Let’s look at the ROR instruction more closely.

In Table 6-4 of the 65C02 datasheet on page 28, we see some details about the ROR operation.

<img width="306" alt="image" src="https://github.com/user-attachments/assets/7ee22195-999f-45e2-b7e0-da9b79a938f2" />

| ROR Detail from the 65C02 Datasheet |
|---|

We see that it rotates from “C” through to 7 down to 0 and then “C” again.  On page 8, it describes the C register.  This the the Carry register.  It is a special register bit used in several operations including arithmetic and logical operations on the Accumulator and elsewhere.

<img width="962" alt="image" src="https://github.com/user-attachments/assets/66cc9079-dbbc-489a-aca1-8d2686e5294a" />

There are special instructions and uses for this.  But in this case, it just acts like an additional bit that doesn’t show up on the Data bus.  Mystery solved.

Now that we are learning how to use 6502 assembly language and the assembler to generate the machine code and binary, we’ll be able to start writing more complex programs.  The next thing we’ll work on is integrating the LCD display so we can show more information than just LED patterns.

[Part 9: The LCD Display](https://github.com/casten/the6502/wiki/Part-9%3A-The-LCD-Display)

# Additional Exercises and Questions

1.  How useful do you find the comments to be?  Do you need more than in the examples?  Maybe you prefer less?  How might the comments make your code more readable to other people?  How about you in 9-12 months?
2.  Do you find using a separate editor and then command line tools and commands like the vasm and xxd cumbersome?  Would a tool that provided a more integrated workflow be better?  What are some options for that?  Might this be suitable as a replacement in this course?
3.  How could we adjust our program to not have the extra shift into the Carry bit?  Is there more than one way?  How do the different methods affect the length of the amount of code generated?  How about the binary rom size?




