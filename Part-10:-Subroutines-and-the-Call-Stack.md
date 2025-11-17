Recall in the previous lesson, when we wanted to send multiple letters to the display, we had to copy and paste nearly identical blocks of code for each letter.  It was repetitive, seems wasteful and made the size of the program larger than we would wish.

Imagine if we wanted to try to create a usable block of code.  Let’s call it a subroutine.  We could use the jmp instruction to go there.  And when we were done, we’d want to jump back to where we started.  But how would we keep track of where we came from so we could get back?  That would need to be stored somewhere.

There are some CPUs that have a special register for that, but the 6502 is not one of those.  And even if you have a dedicated register for that, if you jumped to another subroutine, you’d lost it.  So some sort of mechanism to track where we came from would be very helpful. 

The 6502 has a built in instruction for jumping to a location with a subroutine: “JSR” (JumpSubRoutine)

The JSR instruction does something before it jumps to the subroutine.  It tries to write the return location to the address somewhere.  And this makes sense.  When the subroutine is done, it needs to continue where it left off.  The call to a subroutine, execution of that subroutine, and then return is coded like this:

```asm
my_subroutine:
  ;some instructions 
  ;would go here
  rts #ReTurn from Subroutine
```

And then to call it, you just use the jsr:
```asm
  ; let's call the subroutine 3 times...
  jsr my_subroutine 
  jsr my_subroutine
  jsr my_subroutine
```

If we were to use subroutines for writing the “Hello world!”, might look like this: 

```asm
PORTB = $6000
  PORTA = $6001
  DDRB  = $6002
  DDRA  = $6003
  E  = %10000000
  RW = %01000000
  RS = %00100000
  .org $8000  ;Map the program to memory address 0x8000
reset:
  lda #%11111111    ;Load A with 11111111, all A pins are output
  sta DDRB          ;Write A to address 6002.  This will configure the W65C22.
  lda #%11100000    ;Load A with 11100000, top 3 pins on B are output
  sta DDRA          ;Write A to address 6003/DDRA.
  lda #%00111000   ;8 bit mode, 2 line display, 5x8 font
  jsr lcd_instruction ;call the lcd setup subroutine
  lda #%00001110   ;Display On, Cursor On, No Curdor Blink
  jsr lcd_instruction
  lda #%00000110   ;Entry Mode Set: Increment, No Display Shift
  jsr lcd_instruction
  lda #"H"        ;load 'H' into A
  jsr print_char  ;call the print character subroutine
  lda #"e"
  jsr print_char
  lda #"l"
  jsr print_char
  lda #"l"
  jsr print_char
  lda #"o"
  jsr print_char
  lda #" "
  jsr print_char
  lda #"W"
  jsr print_char
  lda #"o"
  jsr print_char
  lda #"r"
  jsr print_char
  lda #"l"
  jsr print_char
  lda #"d"
  jsr print_char
  lda #"!"
  jsr print_char
loop:
  jmp loop
lcd_instruction: ;The common lcd setup instructions
  sta PORTB
  lda #0
  sta PORTA  
  lda #E
  sta PORTA
  lda #0
  sta PORTA
  rts
print_char:  ;The common instuctions for printing a character
  sta PORTB
  lda #RS  ; Toggle RS , RS|E and then RS again
  sta PORTA
  lda #(RS | E)
  sta PORTA
  lda #RS
  sta PORTA
  rts
  .org $fffc
  .word reset
  .word $0000
```

However, there is a catch…

The JSR and RTS instructions need somewhere to save the information about where the subroutine was called from.  But in our system so far we have:

* CPU with a few registers that temporarily stores values
* ROM with values we can read, but not write
* The W65C22 Versatile Interface Adapter which is used mostly for I/O  

But no writeable memory!  The time has come for some Random Access Writable Memory.

# Adding RAM Memory
The JSR instruction causes the CPU to save the memory address we want to continue from to be written to the data bus at some specific addresses.  Let’s compile our updated hello program and see what is going on.

We compile it and right off the bat we can see it is a lot more compact compared to the version without.

Here are some details about the old HelloWorld program:
```
.\vasm6502_oldstyle.exe -pad=0xea -Fbin -dotdir .\hw.s
...
org0001:8000(acrwx1):            313 bytes
org0002:fffc(acrwx1):              4 bytes
```

So the main body of the code is 313 bytes.  The actual output code is:
```
PS C:\Users\caste\Documents\6502\asm> xxd -l 350 a.out
00000000: a9ff 8d02 60a9 e08d 0360 a938 8d00 60a9  ....`....`.8..`.
00000010: 008d 0160 a980 8d01 60a9 008d 0160 a90e  ...`....`....`..
00000020: 8d00 60a9 008d 0160 a980 8d01 60a9 008d  ..`....`....`...
00000030: 0160 a906 8d00 60a9 008d 0160 a980 8d01  .`....`....`....
00000040: 60a9 008d 0160 a948 8d00 60a9 208d 0160  `....`.H..`. ..`
00000050: a9a0 8d01 60a9 208d 0160 a965 8d00 60a9  ....`. ..`.e..`.
00000060: 208d 0160 a9a0 8d01 60a9 208d 0160 a96c   ..`....`. ..`.l
00000070: 8d00 60a9 208d 0160 a9a0 8d01 60a9 208d  ..`. ..`....`. .
00000080: 0160 a96c 8d00 60a9 208d 0160 a9a0 8d01  .`.l..`. ..`....
00000090: 60a9 208d 0160 a96f 8d00 60a9 208d 0160  `. ..`.o..`. ..`
000000a0: a9a0 8d01 60a9 208d 0160 a920 8d00 60a9  ....`. ..`. ..`.
000000b0: 208d 0160 a9a0 8d01 60a9 208d 0160 a957   ..`....`. ..`.W
000000c0: 8d00 60a9 208d 0160 a9a0 8d01 60a9 208d  ..`. ..`....`. .
000000d0: 0160 a96f 8d00 60a9 208d 0160 a9a0 8d01  .`.o..`. ..`....
000000e0: 60a9 208d 0160 a972 8d00 60a9 208d 0160  `. ..`.r..`. ..`
000000f0: a9a0 8d01 60a9 208d 0160 a96c 8d00 60a9  ....`. ..`.l..`.
00000100: 208d 0160 a9a0 8d01 60a9 208d 0160 a964   ..`....`. ..`.d
00000110: 8d00 60a9 208d 0160 a9a0 8d01 60a9 208d  ..`. ..`....`. .
00000120: 0160 a921 8d00 60a9 208d 0160 a9a0 8d01  .`.!..`. ..`....
00000130: 60a9 208d 0160 4c36 81ea eaea eaea eaea  `. ..`L6........
```
Let’s compare that to the one with the subroutines:
```
PS C:\Users\caste\Documents\6502\asm> .\vasm6502_oldstyle.exe -pad=0xea -Fbin -dotdir .\jsr_hello.s
...
org0001:8000(acrwx1):            121 bytes
org0002:fffc(acrwx1):              4 bytes
```

Just 121 bytes compared to 313.  It’s so much smaller.  The actual output code is: 

```
PS C:\Users\caste\Documents\6502\asm> xxd -l 128 a.out
00000000: a9ff 8d02 60a9 e08d 0360 a938 2058 80a9  ....`....`.8 X..
00000010: 0e20 5880 a906 2058 80a9 4820 6680 a965  . X... X..H f..e
00000020: 2066 80a9 6c20 6680 a96c 2066 80a9 6f20   f..l f..l f..o
00000030: 6680 a920 2066 80a9 5720 6680 a96f 2066  f..  f..W f..o f
00000040: 80a9 7220 6680 a96c 2066 80a9 6420 6680  ..r f..l f..d f.
00000050: a921 2066 804c 5580 8d00 60a9 008d 0160  .! f.LU...`....`
00000060: a980 8d01 6060 8d00 60a9 208d 0160 a9a0  ....``..`. ..`..
00000070: 8d01 60a9 208d 0160 60ea eaea eaea eaea  ..`. ..``.......
```

Let’s look at the debugger to see what is going on with the jsr calls.

We see the previous startup sequence (with annotations based on line numbers  on the right)

```
Addresss bits      Data Buts  hex addr
   |                 |         |   read/write
   |                 |         |   |  hex data
   |                 |         |   |  |   Source Line Number
   |                 |         |   |  |   |     Description
   |                 |         |   |  |   |     |
1111111100000000   11101010   ff00 r ea   0
1111111100000000   11101010   ff00 r ea   0
1111111100000000   11101010   ff00 r ea   0
1111111100000000   11101010   ff00 r ea   0
1111111111111111   00000000   ffff r 00   0
0000000000000000   00000000   0000 r 00   0
0000000100000000   00000000   0100 r 00   0
0000000111111111   00000000   01ff r 00   0
0000000111111110   00000000   01fe r 00   0
1111111111111100   00000000   fffc r 00  75  reset vector low byte
1111111111111101   10000000   fffd r 80  75  reset vector high byte
1000000000000000   10101001   8000 r a9  13. Load A
1000000000000001   11111111   8001 r ff  13.     with 0xff
1000000000000010   10001101   8002 r 8d  14. Store/write A
1000000000000011   00000010   8003 r 02  14.     at address 
1000000000000100   01100000   8004 r 60  14.     0x6002
0110000000000010   11111111   6002 W ff  14. - The CPU performing 
                                                   the write
1000000000000101   10101001   8005 r a9  15. Load A with
1000000000000110   11100000   8006 r e0  15.    11100000
1000000000000111   10001101   8007 r 8d  16. Store A at
1000000000001000   00000011   8008 r 03  16.    0x6003 (DDRB)
1000000000001001   01100000   8009 r 60  16.
0110000000000011   11100000   6003 W e0  16. - The CPU performing
                                                   the write
                                         17  (program white space)
                                         18  (program white space)
1000000000001010   10101001   800a r a9  19. Load A
1000000000001011   00111000   800b r 38  19.    with 00111000 (0x38)
```

Now see the subroutine being called.

```
1000000000001100   00100000   800c r 20  20. jsr (opcode 0x20)
1000000000001101   01011000   800d r 58  20.    Read low byte of subroutine address (0x58)
0000000111111101   01011000   01fd r 58  20.    Busy Cycle*    
0000000111111101   10000000   01fd W 80  20.    Write return address high byte to 0x1fd 
0000000111111100   00001110   01fc W 0e  20.    Write return address low byte to 0x1fe
1000000000001110   10000000   800e r 80  20.    Read high byte of subrouting address (0x80)
1000000001011000   10001101   8058 r 8d  55.  Read 1st subroutine instr a 0x8058
1000000001011001   00000000   8059 r 00  55.       0x8d=STA value 0x6000
1000000001011010   01100000   805a r 60  55. ---|       
0110000000000000   00111000   6000 W 38  55.    |
1000000001011011   10101001   805b r a9  56.    |
1000000001011100   00000000   805c r 00  56.    |
1000000001011101   10001101   805d r 8d  57.    |
1000000001011110   00000001   805e r 01  57.    |
1000000001011111   01100000   805f r 60  57.    |
0110000000000001   00000000   6001 W 00  57.    |   55-61 other subroutine operations
1000000001100000   10101001   8060 r a9  58.    |
1000000001100001   10000000   8061 r 80  58.    |
1000000001100010   10001101   8062 r 8d  59.    |
1000000001100011   00000001   8063 r 01  59.    |
1000000001100100   01100000   8064 r 60  59.    |
0110000000000001   10000000   6001 W 80  59.    |
1000000001100101   10101001   8065 r a9  60.    |
1000000001100110   00000000   8066 r 00  60.    |
1000000001100111   10001101   8067 r 8d  61.    |
1000000001101000   00000001   8068 r 01  61.    |
1000000001101001   01100000   8069 r 60  61.    |
0110000000000001   00000000   6001 W 00  61.----|
1000000001101010   01100000   806a r 60  62. rts (ReTurn from Subroutine)
1000000001101011   10001101   806b r 8d  62.    Busy Cycle*
0000000111111000   11000110   01f8 r c6  62.    Busy Cycle*
0000000111111001   00001110   01f9 r 88  62.    Read from Stack Ptr Low-Byte (garbage)
0000000111111010   10000000   01fa r 88  62.    Read from Stack Ptr High-Byte (garbage)
1000000000001110   10000000   8888 r 80  ??. Continue from bad location (garbage)
...
```

## Listing 10.1

In the output above we notice
* Lines 1-6 are performing the jump to the subroutine
* 7-28 are the normal instructions we put in the subroutine named “lcd_instruction”
* 32 & 33 are attempting to return to the address written out to the address and data buses, 0x800e

However, when reading the buses, the wrong value comes back.  We were hoping for 0x800e, but got 0x8d and 0x8d which mean 0x8d8d.  And the reason is:  there is nothing listen to the address 0x01fd.  Recall our address map from Part 7:

|<img width="429" alt="06c4b434-876c-475c-8827-64a858e7993a" src="https://github.com/user-attachments/assets/247c86d8-5d3e-46e7-90a1-58b130008a99" /> |
|---|
| The Address Map… So Far! |
 
0x01fd is unused.  Nothing is listening to that.  We have nothing listening to the bus, decoding and listening for requests on any address below 0x8000.

We need to do like we did for the ROM and the Versatile Interface Adapter.  But what we’ll add is some RAM.  This will give us the new following abilities:

* Support the 6502’s Stack feature to save return addresses for subroutines.
* Allow the storage of other arbitrary data we may want to use for other tasks.

In Part 11, we’ll hook up a RAM device in way like before with address decoding to let us fully support subroutines and arbitrary memory reading and writing.

[Part 11 - Adding RAM](https://github.com/casten/the6502/wiki/Part-11%3A-Adding-RAM)

## Additional Questions
The outputs from the debugger above are very information dense.  Looking at Listing 10.1:

1.  Under what circumstances are each of the parts of the output useful?
2.  Some of the output is straight from the Debugger Hat.  Others are annotations added after the fact.  
  a.  Would this information be useful for real-time debugging?
  b. How might a tool to help interpret this output work?
3.  If the 6502 could never write to memory, but only read, how might that limit what the computer could do?  Can you think of any complex systems that have Read Only Memory, but has limited ability to store information to use later? 

 

