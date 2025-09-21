I had a mis-wired data line, so my the pattern on the LED was not quite right.

To help debug it, I wrote a small program to light a single LED and then walk it across and then around the 8 LEDs.

To do this, I looked up the instruction ROR, ROtate Right.  It rotates the bits in the accumulator right by one.  The opcode is 0x6a.  So rather than alternate the two patterns like before, we do the ROR afterwards, and then jump back to the previous write to 0x6000 with the value in the accumulator.

```python
code = bytearray([
  #First, configure the W65C22
  0xa9, 0xff,       # LDA (LoaD A) write 0xff to register A
  0x8d, 0x02, 0x60, # STA (STore A) to address 0x6002 
                    # That means write A (0xff) to the address 0x6002
                    # which is where we mapped the W65C22's Register
                    # Select pins.
  0xa9, 0x01,       # LDA (LoaD A) write 0x55 to register A
  0x8d, 0x00, 0x60, # STA (STore A) to address 0x6000
  0x6A,             # Rotate A right
  0x4c, 0x07, 0x80   # Jump back to 0x8007
])

rom = code + bytearray([0xea]* ((32*1024) - len(code)))

# Setup init vector to point to the beginning of EEPROM memory
rom[0x7ffc] = 0x00
rom[0x7ffd] = 0x80

with open("walk_led.bin", "wb") as out_file:
  out_file.write(rom)   
``` 

This showed one of the LEDs lighting out of order which let me track it and and fix.

Here is the result where I adjusted the Hz up and down a bit after resetting.

https://github.com/user-attachments/assets/f44c9d87-d393-455f-8109-a2bd8cfc1c07

