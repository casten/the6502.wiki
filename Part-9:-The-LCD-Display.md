The time has come for us to integrate the LCD.  We’ll use a 16x2 Character LCD that uses a HD44780/ KS0066 compatible driver.

Let’s plug it into the breadboard.  The pins are labeled on the top of the LCD Display, so let’s also hook up the first two, VSS to ground and VDD to power/+5V.

Here we are:

<img width="1280" alt="6ef06c18-042c-4e2c-b473-67ac6a285c9a" src="https://github.com/user-attachments/assets/a31cdf0d-3bb2-4d66-96ee-6bc7ac72bcc1" />

The next line is:
* V0 - This adjusts the contrast of the display.  We’ll use a potentiometer.  

This is an adjustable 10K Ohm resistor with 3 legs.  

<img alt="726036bf-2ebd-42c9-99a2-acb779e7a692" src="https://github.com/user-attachments/assets/917fa261-1790-4735-ba3a-73624d6bd87d" />

### Hooking up the potentiometer to V0
* We’ll hook the outer pin to the terminal strip with ground on one of the outside legs.  Here we face the knob away from the LCD, so that means we'll use the right-most leg when it is facing that direction.
* On the inner/middle pin, well run a wire from there to the V0 pin on the LCD module.

Here is a diagram for wiring the potentiometer up to the LCD module:

<img width="1255" alt="6502 Workshop-LCD Potentiometer drawio" src="https://github.com/user-attachments/assets/baf303fe-cf43-42d0-930b-9e4c7582a373" />


And here is an example photo:

![PXL_20251115_223124406](https://github.com/user-attachments/assets/70d6da9e-7fe5-44d8-8e5f-1695a4d0bf70)


* The last two are for the backlight.
   * A - This is the anode, so we’ll hook that up to +5V.
   * K - This is the cathode.  That goes to ground.

We can power up the system to see if it lights up.  We can also tune the LCD contrast with the potentiometer.  A good setting is just to where the text blocks are not visible.

Powered on, it should look like:

<img width="1280" alt="a752ddc8-3e3e-403d-a951-8e941455e277" src="https://github.com/user-attachments/assets/b083810a-611a-49d2-8de2-053c9c58581f" />

### Data Lines

Now let’s hook up the data lines between W65C22 Port B (pins 10-17) and D0-D7 on the display.  

Here is a diagram of how these connect:

<img width="1571" alt="LCD - WDC65C22 Port B Data Lines" src="https://github.com/user-attachments/assets/9ffbba99-e360-4a68-b539-fe28980b7f11" />

Be sure that you have a little extra slack in the wires so we can move them around a bit.

Straight across it should look like:

<img width="1280" alt="8a153d4c-2bdb-43ef-ae77-12b7255c7625" src="https://github.com/user-attachments/assets/045549d2-763b-48fd-a07a-2cb8ce3c7f2a" />

| Wires straight across. |
|---|

And then if we tidy them up a bit, it might look like:

<img width="1280" alt="4f359821-6937-4736-8b7c-315d5e2a34ab" src="https://github.com/user-attachments/assets/b9221c8f-45a4-411b-83d7-286bcd81bff0" />

| With Wires Twisted so as Not to Cover Up the Display. |
|---|

Now, what have we got left.  3 more pins.  The RS, RW and E pins. These are additional control signals needed to control the display.  Where will we interface these pins?

Luckily, we have the Port A of the W65C22 that we haven’t used yet.  Let’s use the last few bits of the A port.  Let’s hook up:
* E → Port A7
* RW → Port A6
* RS → Port A5

(we’ll skip the photo as it just 3 more of what we had before)

 
# Adding Port A
We’re going to be writing bits to Port A and B of the W65C22.  Let’s set up Port A and also do a bit of housework to make it a bit more readable.

Let’s review that code in our previous program:

```asm
 .org $8000  ;Map the program to memory address 0x8000
reset:
  lda #$ff    ;Load A with 0xff, the value that means all registers 
              ;  should be outputs
  sta $6002   ;Write A to address 6002.  This will configure the W65C22. 
...
```

On line 3 we load 0xff into A and then write to 0x6002 (Port B).  Let’s use what’s called a symbol to make this a bit easier to read.  We’ll define a symbol PORTB and give it the value 0x6002 ($6002).
And while we are in there, let’s make one for Port A as well.  Next, we’ll use those to initialize Ports B and A.  

0xff set all of the bits of Port B for output.  Let’s to the same for the last three bits of Port A.

00000111 is the value in binary, and in hex that is 0x07.

We’ll also make symbols for the configuration of the data direction addresses of the W65C22.

We previously configured the “Data DiRection” of Port B at address 0x6002.  Let’s do the same for A and give them both named, DDRs, DDRA, DDRB.

```asm
  PORTB = $6000
  PORTA = $6001
  DDRB  = $6002
  DDRA  = $6003

  .org $8000  ;Map the program to memory address 0x8000
reset:
  lda #$ff    ;Load A with 0xff, the value that means all registers 
              ;  should be outputs
  sta DDRB   ;Write A to address 6002.  This will configure the W65C22.
  lda #$07    ;Load A with 0x07, the value that the last 3 registers 
              ;  should be outputs
  sta DDRA   ;Write A to address 6002/DDRA.
```

Actually, it turns out the Assembler understands bit values, so we can convert those to bit patterns to be a little more readable.  The syntax for bits is %bbbbbbbb, like %11111111 for all the bits as ones.

Let’s change a couple of those hex values to be bit patterns.
```asm
  PORTB = $6000
  PORTA = $6001
  DDRB  = $6002
  DDRA  = $6003
  .org $8000  ;Map the program to memory address 0x8000
reset:
  lda #%11111111    ;Load A with 11111111, indicating all registers 
                    ;  should be outputs
  sta DDRB   ;Write A to address 6002.  This will configure the W65C22.
  lda #%11100000    ;Load A with 11100000, indicating the top 3 registers 
                    ;  should be outputs
  sta DDRA   ;Write A to address 6002/DDRA.
``` 

Now, that we’ve got Port A set up, what do we need to do to get things to display?

Let’s refer to the [HD44780 Datasheet](https://cdn.sparkfun.com/assets/9/5/f/7/b/HD44780.pdf) and see what it says.

# Pin Functions
Page 8 shows:

<img width="591" alt="8daf9c0b-975a-4f1e-8abe-c9040a41e141" src="https://github.com/user-attachments/assets/837ed4a9-add4-4eb9-a2d3-2b24ac22e6b8" />

Those are our new pins that we’ve connected to Port A.

And later on pages 24 and 25, Table 6 shows:


<img width="612" alt="464bc819-9434-4f0c-bba6-cc9729379411" src="https://github.com/user-attachments/assets/6ca42245-7ce2-48ba-855c-a7cc42788d4b" />

<img width="597"  alt="ecffbe65-3f14-4fc0-924e-89c64e30d9fc" src="https://github.com/user-attachments/assets/86c193e6-3763-4372-81ca-bd82fa3af8ef" />

This is showing the configuration for all of our Port A and B lines that we need to set data on in order to do things with the display.  

In Table 6, we can see that the first group where the RS group is set to 0 are instructions to configure or manage the display, but not write characters.  And then in the next group where RS is a 1, that is for writing (or reading!) actual character data.  That’s right, you can actually read data from the screen module.  We won’t be using that, but it might be an interesting feature for use another time.

# Example Instructions and Code
If we look through the datasheet on page 43, we find Table 13 with a nice example of a set of commands to get it to initialize the display and write some characters.

<img width="596" alt="913f1cac-ce79-4a9d-b617-945c8cb53940" src="https://github.com/user-attachments/assets/9fbf2e7d-6d5b-4465-8774-8de5de31d46d" />

Let’s look at each instruction and cross reference Table 6 to understand what each is doing.

## 1. Power Supply On
* We’ve got this working!

## 2.  Function Set 
The next line has 0 0 0 0 1 1 1 0  * *  
Here we have 4 leading 0’s and then a 1.  In Table 6, that is the 6th row.  The format of that command is:  
```
0 0 0 0 1        DL            N                F                    *      *
Function set   Data length   Number of lines  Character font       ignored ignored 
```  
So the parameters are:
* Data Length = 1
* Number of lines = 1
* Character font = 0

And looking towards the end of Table 6, we see:

<img width="588" alt="53dd9f0c-cd80-4a24-bfbb-bea028718326" src="https://github.com/user-attachments/assets/ccc1614d-a314-4e29-ad78-c1e4809e275d" />

* DL: 1 = 8bits of data, 0 = 4 bits
* N: 1 = 2 display lines, 0 = 1 line
* F: 1 = 5x10 dots, 0 = 5x8 dots

That means our command requests:

* 8 bits of data
* 2 lines
* the 5x8 dot font

Let’s add this instruction to the display.

The last 8 bits of the 0 0 0 0 1 1 1 0  * * command are:

    0 0 1 1 1 0 * * (we’ll use 0’s for the *'s)

```asm
  lda #%00111000   ;8 bit mode, 2 line display, 5x8 font
  sta PORTB
``` 

The last bits are mapped to Port A.  Recall Port A is mapped as follows
* E → Port A7
* RW → Port A6
* RS → Port A5

In this example, RS and RW are both 0 (the left most bits of our command).  We also want to have E set to zero since we are not reading to or writing from the data right now.  For Port A we want:

*****000

The leading ones are also 0’s, so in the end, it is just zeros
```asm
  lda #%00000000    ;RS, RW get the last two 0 bits, E = 0 and the rest as well 
  sta PORTB
```

So those are the instructions we need to use set up Port A and Port B so the display can be configured correctly.

To actually send the command, we need to toggle the E bit.  Let’s define some new helpers for the configuration registers mapped to Port A to make this more clear.
```
E  = %10000000
RS = %01000000
RW = %00100000
```

Now we’ll use this to toggle the enable bit so the display can read the data and accept the command.  The sequence is: Clear the E bit, set the E bit, and then clear it again. 
```asm
  lda #0
  sta PORTA

  lda #E
  sta PORTA

  lda #0
  sta PORTA
``` 

Combined, everything for Step 2 in the example looks like:

```asm
  lda #%00111000   ;8 bit mode, 2 line display, 5x8 font
  sta PORTB

  lda #0  ;Clear RS/RW/E
  sta PORTA

  lda #E  ; Set E to send the instruction.
  sta PORTA

  lda #0  ;Clear RS/RW/E
  sta PORTA
``` 

## 3. Display On/Off Control
The next line in the example is:  0 0 0 0 0 0 1 1 1 0

The next instruction is to turn on the display.  Looking at Table 6, the format is:
```
0 0 0 0 0 0 1    D                 C                B
Display On/Off   Display On/Off    Cursor On/Off    Cursor Blink On/Off
```
So this is means:
```
0 0 0 0 0 0 1            1                 1                0
Display On/Off Command   Display=On        Cursor=On        Cursor Blink=Off
```
We then uses the same  Port A clearing, enabling E and clearing again to use this command.
```asm
  lda #%00001110   ;Display On, Cursor On, No Cursor Blink
  sta PORTB

  lda #0  ;Clear RS/RW/E
  sta PORTA

  lda #E  ; Set E to send the instruction.
  sta PORTA

  lda #0  ;Clear RS/RW/E
  sta PORTA
```

This will be a familiar pattern.

## 4. Entry Mode Set
The next command int he example is: 0 0 0 0 0 0 0 1 1 0 

Back at Table 6 we see
```
0 0 0 0 0 0 0 1    I/D                 S
Entry Mode Set     Move Direction      Display shift
```  
To understand this, we’ll refer to the page 26 section for Entry Mode Set.

> I/D: Increments (I/D = 1) or decrements (I/D = 0) the DDRAM address by 1 when a character code is written into or read from DDRAM.
>
> The cursor or blinking moves to the right when incremented by 1 and to the left when decremented by 1. The same applies to writing and reading of CGRAM. 
>
> S: Shifts the entire display either to the right (I/D = 0) or to the left (I/D = 1) when S is 1. The display does not shift if S is 0. 
>
> If S is 1, it will seem as if the cursor does not move but the display does. The display does not shift when reading from DDRAM. Also, writing into or reading out from CGRAM does not shift the display.


This display controller has 64 bytes of memory (CGRAM) that is can hold  characters in.  Our display can only show 16x2 or 32 characters at a time.  Where those are put into memory as we incrementally add data and how the view into that memory is shifted (or not) is controlled by this command.  
```
0 0 0 0 0 0 0 1    1              0
Entry Mode Set     1=Increment    0=No Display Shift   
```  
The display controller gives us the option to increment the position of the next character either right (1) or left (0).  This allows us to write the text forwards or backwards.  Here 1 means we increment and put the next character to the right.

It can also shift the viewable characters based on the direction of the Increment.  Or if 0, no shift is made.  Since this is 0, no shifting is done.

The should look like:
```asm
  lda #%00000110   ;Entry Mode Set: Increment, No Display Shift
  sta PORTB
```
And after this command, we again would clear, set E and then clear Port A again.

## 5. Write data to CGRAM/DDRAM 
The next step is actually writing data to the screen.  Finally!

The value given is:  1 0 0 1 0 0 1 0 0 0

Looking at Table 6 on page 25, we see  
```
1 0               0 1 0 0 1 0 0 0
Write data to     Write data
CG or DDRAM
```  
In this case, it is for data=01001000
```
1 0               Data
1 0               01001000
```  
Binary 01001000 = 0x48 hex.  There is a standard called ASCII which is a way to convert numbers from 0-255 (0-0xff) into alpha-numeric characters like “A”, “b”, “c”, “1”, “2”, “!”, etc.  
0x48 is capital “H”.
```asm
  lda #%1001001000   ;Write Data, 0x48 = "H"
  sta PORTB  
```
A nice feature of Assembly is the fact that we can specify ASCII directly without using bits or hex.  This is a lot easier to read.  For this, we put the letter in quotes like:
```
  lda #"H"  
```
And it is self-commenting.  
So we’ll use this command and follow up the the Toggling of E on Port A afterwards.  
But there is a difference between how were were toggling the E before.  
Previously, we were not sending any data, we were just configuring the registers.  But now, we are sending data.  So we need to set the first bit to enable writing of the data, but zero out the E bit.
```asm
  lda #RS
  sta PORTA
```  
Now we need to have both RS and E active.  We can do that with the logical OR operator, the “|” character.
```asm
  lda #(RS|E)
  sta PORTA
```
And then go back to just RS being enabled. 
```asm
  lda #RS
  sta PORTA
```  
Combined, that looks like:
```asm
  lda #RS
  sta PORTA
  lda #(RS|E)
  sta PORTA
  lda #RS
  sta PORTA
 ```

All together, our program is now very long and should look like:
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
  ; 1. Setting up the W65C22
  lda #%11111111    ;Load A with 11111111, all A pins are output
  sta DDRB          ;Write A to address 6002.  This will configure the W65C22.

  lda #%11100000    ;Load A with 11100000, top 3 pins on B are output
  sta DDRA          ;Write A to address 6002/DDRA.

  ; 2. Function Set
  lda #%00111000   ;8 bit mode, 2 line display, 5x8 font
  sta PORTB

  ; Toggle E on the Display
  lda #0
  sta PORTA  
  lda #E
  sta PORTA
  lda #0
  sta PORTA

  ; 3. Display on/off control
  lda #%00001110   ;Display On, Cursor On, No Curdor Blink
  sta PORTB

  ; Toggle E on the Display
  lda #0
  sta PORTA  
  lda #E
  sta PORTA
  lda #0
  sta PORTA

  ; 4. Entry mode set
  lda #%00000110   ;Entry Mode Set: Increment, No Display Shift
  sta PORTB          

  ; Toggle E on the Display
  lda #0
  sta PORTA  
  lda #E
  sta PORTA
  lda #0
  sta PORTA

  ; 5. Display an "H"
  lda #"H"   ;Write Data, 0x48 = "H"
  sta PORTB
  lda #RS  ; Toggle RS , RS|E and then RS again
  sta PORTA
  lda #(RS | E)
  sta PORTA
  lda #RS
  sta PORTA

loop:
  jmp loop

  .org $fffc
  .word reset
  .word $0000
```

If everything goes well, after around 118 cycles(!) you should see the H displayed.

![cd951027-825e-457b-a492-a2d70a4144f7](https://github.com/user-attachments/assets/df36f643-ae94-4840-be94-0dc8d3ca5e41)  
| The H |
|---|

If you got this working, great job!  With the “H” written, writing the rest just requires repeating what we did for the rest of the letters in the phrase “Hello World!”.

| <img width="1280" alt="7a1e4107-6593-417d-884e-3918cd371aa6" src="https://github.com/user-attachments/assets/1d191375-53e4-432f-9b46-5832c0a6e592" /> |
|---|
| Victory!  Hello World! |
 
We’ll not write it out, but you can find a [copy of the program here](https://github.com/casten/the6502/blob/main/code/asm/hello-world.s).
Here is an assembled version: [assembled version](https://github.com/casten/the6502/raw/refs/heads/main/code/asm/hello-world.s.out).

If you had problems with getting the “H” to show up, you can [some debugging tips here]().

# Can We Make the Code Simpler?
If we look at the binary output from our Hello World program, we see:
```
$ xxd a.out | head -n 20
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

We have around 0x40 (64) bytes of setup, and then for each subsequent character, about 16 bytes of code.  That’s a lot of repetition.  Also, remember we had a ton of copy + paste code.  Wouldn’t it be better if we could unify all those common instructions and then just do something like:
```
hw = "Hello World!"
run_code print_letters hw
```
In the next lesson we’ll work on exactly that.  We’ll learn what it takes to write reusable code and get that to work on our system.

[Part 10 - Subroutines and the Call Stack](https://github.com/casten/the6502/wiki/Part-10%3A-Subroutines-and-the-Call-Stack)