In the last lesson we got the 6502 running and working, but it was running what is one of the least useful programs possible:  infinite NOPs.  In this lesson we’ll work on hooking up some read-only memory to the 6502.

The read-only memory (ROM) we’ll use is the [Atmel AT28C256 EEPROM](https://ww1.microchip.com/downloads/en/DeviceDoc/doc0006.pdf).  This chip is an Electrically Erasable Programmable Read-Only Memory device.  We must use a special programmer to program it.  In this course we’re using a  ACEIRMC T48 TL866-3G Programmer or similar.  This AT28C256 has 256Kb (kilo-bit) or if you like, 32KB (kilo-byte) of memory in a 28 pin DIP package.  In the data sheet at figure 2.4, we can see the following pinout:

<img width="361" height="291" alt="image" src="https://github.com/user-attachments/assets/a1e058a8-2c2c-400f-93b2-4c66079b989a" />

A quick glance shows:
*  pin 14=ground, pin 28=power
*  pins 10-3,25,24,21,23,2,26,1 are Address 0-14 
*  pin2 11-13, 14-19 are I/O
*  pins 27=Write Enable, 22=Output Enable, 20=Chip Enable

Whereas the 6502 has a 16bit address space (64K total addressable), this is only 15bit, so it can address 32KB. (2^15 = 32768 or 32K)  This also means we only need to use 15 of the 6502 address lines to send data to the chip and we have one extra unused address line.

We could hook the address and data lines up and then use the extra A15 address line to enable the the ROM via the Chip Enable line like this:

<img width="497" height="661" alt="image" src="https://github.com/user-attachments/assets/974d5dee-0bd8-4808-9bae-48e239a6edbb" />

| A note about Overbars |
|:---|
| <img width="37" height="28" alt="image" src="https://github.com/user-attachments/assets/cc6f2fe4-ea8d-4849-9284-8aaf893e810c" />
 On datasheets, some pin labels have an “overbar” above the text, like in the CE or Chip Enable signal above.  For the CE example, we might pronounce it “CE bar“.  This means that the signal is asserted on a low voltage, e.g. 0V / connected to ground.  However, not all software can easily show this.  So in some places, we’ll follow the pin name with an underscore, e.g. “CE_” to denote it should “CE bar”.|

We see the CE_ is marked with the overbar, so the chip is enabled when it is low. If we hook up all the address lines across, and then for A15 to CE, it would be enabled as long as the address was below 1000000000000000b or 0x8000.  For example 0x7999 would be 0111111111111111b, bit 15 is low, so the chip would be enabled.   

However, we have a bit of a problem with the most significant bit needing to be low/0 when tried to Chip Enable.  As we saw when we looked at the output in the debugger, when reset, the CPU wants to read the address 0xfffc and 0xfffd to get the address of the program.  But those have the highest bit, bit 15, set.  And wired above, it would disable the ROM chip.  So we should use an inverter to reverse that logic for that bit.

| <img width="484" height="653" alt="image" src="https://github.com/user-attachments/assets/d3ec9f24-7863-4865-84c4-cb1d407d19e7" /> |
|---|
| With A15 Inverted |


With this project we don’t have any individual single line logic inverters.  However, we do have a quad NAND chip, specifically the 74HC00 Quad 2-input NAND IC.  It has four two input NAND gates in an 8 pin DIP package.  The schematic looks like:

| <img width="396" height="310" alt="image" src="https://github.com/user-attachments/assets/609a6839-43e5-4f73-ac21-25b09817e49f" /> |
|-------|
| The 74HC00 Quad NAND IC | 


We can use this and then can wire A15 to both inputs of one of the NAND gates.  If we look at the truth table for a NOT gate and just part of a NAND, they looks like:

<html>
<!-- Source for image
<html>
<body>
 <table style="border: 1px solid black;border-collapse: collapse;">
 <tbody>
   <tr >
    <td style="vertical-align: top;border: 1px solid black;border-collapse: collapse;">
     <p><strong>NOT</strong></p>
     <table style="border: 1px solid black;border-collapse: collapse;">
      <tbody>
       <tr style="border: 1px solid black;border-collapse: collapse;">
        <th style="border: 1px solid black;border-collapse: collapse;width: 60;">Input</th>
        <th style="border: 1px solid black;border-collapse: collapse;width: 60;">Output</th>
       </tr>
       <tr style="border: 1px solid black;border-collapse: collapse;">
        <td style="background-color: rgb(255, 190, 190);border: 1px solid black;border-collapse: collapse;">0</td>
        <td style="background-color: rgb(190, 255, 190);border: 1px solid black;border-collapse: collapse;">1</td>
       </tr>
       <tr>
        <td style="background-color: rgb(190, 255, 190);border: 1px solid black;border-collapse: collapse;">1</td>
        <td style="background-color: rgb(255, 190, 190);border: 1px solid black;border-collapse: collapse;">0</td>
       </tr>
      </tbody>
     </table>
    </td>
    <td style="vertical-align: top;border: 1px solid black;">
      <p><strong>NAND</strong></p>
      <table style="border: 1px solid black;border-collapse: collapse;">
       <tbody>
        <tr style="border: 1px solid black;border-collapse: collapse;">
         <th style="border: 1px solid black;border-collapse: collapse;width: 60;">Input A</th>
         <th style="border: 1px solid black;border-collapse: collapse;width: 60;">Input B</th>
         <th style="border: 1px solid black;border-collapse: collapse;width: 60;">Output</th>
        </tr>
        <tr style="border: 1px solid black;border-collapse: collapse;">
         <td style="background-color: rgb(255, 190, 190);border: 1px solid black;border-collapse: collapse;">0</td>
         <td style="background-color: rgb(255, 190, 190);border: 1px solid black;border-collapse: collapse;">0</td>
         <td style="background-color: rgb(190, 255, 190);border: 1px solid black;border-collapse: collapse;">1</td>
        </tr>
        <tr style="border: 1px solid black;border-collapse: collapse;">
         <td style="background-color: rgb(190, 255, 190);border: 1px solid black;border-collapse: collapse;">1</td>
         <td style="background-color: rgb(190, 255, 190);border: 1px solid black;border-collapse: collapse;">1</td>
         <td style="background-color: rgb(255, 190, 190);border: 1px solid black;border-collapse: collapse;">0</td>
        </tr>
        <tr>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">1</td>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">0</td>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">1</td>
        </tr>
        <tr>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">0</td>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">1</td>
         <td style="background-color: rgb(200, 200, 200);border: 1px solid black;border-collapse: collapse;">1</td>
        </tr>
       </tbody>
      </table>
     </td>
    </tr>
   </tbody>
  </table>
-->
</html>

| <img width="495" height="223" alt="Screenshot 2025-09-20 122738" src="https://github.com/user-attachments/assets/5283033d-bbbd-4599-bbd0-bc7d22411425" /> |
|---|
| Comparison of Truth/Logic Tables for NOT and NAND |

The output of a NAND gate matches the output of the NOT when the inputs are equal (this could be the same exact signal).  

We can connect the A15 line to both inputs of a NAND in the 74HC00 and get the opposite value out as seen below:

| <img width="470" height="725" alt="6502 Workshop-NAND drawio" src="https://github.com/user-attachments/assets/7d695900-9e9e-4728-8e61-ef9e45d069cd" /> |
|--- |
| Inverting A15 with a NAND from the 74HC00, on to CE_ of 25C256 |

# Adding the ROM
Let’s go ahead and add the EEPROM to the breadboard.  As we conventionally do, we’ll orient the chip to have pin 1 on the lower left corner with the semi-circular side notch in the chip on the left side.

Let’s see that pinout again:
<img width="361" height="291" alt="image" src="https://github.com/user-attachments/assets/f556ff15-b319-4d79-b1e5-b867c0061997" />

### Some initial connections

*  Upper left is VCC/power/+5V - connect that to the power bus
*  Lower right is GND/ground - connect that to a ground bus


Next, let’s take care of the non Data + Address lines of the AT28C256.  A quick peek at the datasheet in section 2 shows the pin configurations:

<img width="735" height="230" alt="image" src="https://github.com/user-attachments/assets/99f83525-a5e9-48ca-804b-00bd6acdc463" />
Section 2 of the AT28C256 datasheet

From the top:

* A0-A14 - The address lines.  Skip for now.
* CE_ - We’ll hook this to the 74HC00 in a bit.
* OE_ - Let’s always let it write to output, so we’ll tie this low so it can always output.
* WE_ - We’ll not be writing to the chip here, so we’ll tie to high.
* I/O-07 - The I/O or data line.  Skip for now.
* NC, DC - No/Don’t connect.  Our package does not have these lines.

After we connect those lines, it should look something like:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2e8982aa-7650-4ef4-ad80-fa459ee81cae" />

Next we’ll deal with A15 and the CE_ line.

## Dealing with A15 and CE_
Let’s put the 74HC00 the board and hook up the up the power and ground. Looking at the pin out for the 14 pin packages, if we rotate pin one to be at the lower left corner in our breadboard, we can see that the power is going to be on the upper left pin and the ground on the lower right.
<img width="358" height="194" alt="image" src="https://github.com/user-attachments/assets/589db605-24c0-4d10-815d-ad2c1ce1e642" />
Pin out for the 74HC00

It should look like:
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/b6d2ecc5-0bbc-404a-8681-ebc6dc44b270" />

Now let’s hook up Address line A15 to the two inputs of one of the NANDs and then the output of that to CE on the 26C256 EEPROM.

| <img width="600" alt="image" src="https://github.com/user-attachments/assets/f9fef619-6e40-438d-95df-b8eda83d6bb1" /> |
|---|
| 65C02 A15 to 74HC00 and then to the 26C256 CE_ |

After that, we can look at the data sheets and connect the rest of the address lines between the 65C02 and the 26C256.  The 65C02 lines are mostly in order, but the 26C256 has some jumps, so be careful!  The diagram below includes some extra line coloring to that might be helpful.

| <img width="946" height="550" alt="image" src="https://github.com/user-attachments/assets/a967e668-0d66-484f-a3f4-14fc520d2354" /> |
|---|
| W65C02 address lines A0-A14 to 26C265 |

And once wired, it should look similar to this:
<img width="1024" height="642" alt="image" src="https://github.com/user-attachments/assets/41ee5b26-fef0-4cdd-adbd-6e6bc50a6fc9" />

Now that we’ve got the address lines taken care of, we can run the data lines.
Don’t forget to remove the resistors that we used to hardcode 0xea!

| <img width="990" height="534" alt="image" src="https://github.com/user-attachments/assets/bb07e884-035f-4da8-a2e9-c1793f49192b" /> |
|---|
|65C02 to 26C256 Data Lines|

It should look something like:

| <img width="1280" height="723" alt="image" src="https://github.com/user-attachments/assets/086cab79-a86b-4f27-a2cf-69bdf4e8e043" /> |
|---|
| EEPROM all wired up |

Now the question remains… how do we program the ROM?

We’ll tackle that in the next lesson.

[Part 6 - Code and ROM](https://github.com/casten/the6502/wiki/Part-6%3A-Code-and-ROM)