Making Connections: Breadboarding 

# How Breadboards Work
A breadboard is a construction base for semi-permanent electronics projects.  They provide a physical foundation for anchoring and electrically connecting electronics components.

A typical one might look like this:

<img width="600"  alt="88e4c3e9-82dd-4f53-b23f-5aeafd57c75f" src="https://github.com/user-attachments/assets/2406c0ed-f3e9-44fe-8900-56d95d3bdf27" />

Footprints vary, but there are two main features.

# Busses
The busses typically run (horizontally in the image above) along the top and bottom and are normally used for power and ground lines as these are the mostly frequently used lines.  In the image above, there are 4 busses, 2 sets of which typically used for power (+) and ground (-).  Some breadboards have separate connections on the side for connecting the busses.  Anything connected anywhere along the bus is interconnected.  You can think about the busses as being long wires with connectors at each hole.

# Terminal Strips
The rest of the board is made of columns of terminals.  These allow multiple signals or wires to be connected to each other.  The terminal strips typically run perpendicular to the busses. In this example, they run vertically and can accept five connections.  In the example above, the terminal strips down each column go from ‘a' though ‘e’.  Down the middle of the board is a notch.  Terminal switches typically are not connected across the notch.  In this example, the rows are lettered and the columns are numbered.  Column 1 has rows ‘a’ through ‘e’ connected.  Then column 1 is separated by the notch and then the letter continue with ‘f’ though ‘j’.  ‘a' through ‘e’ are connected.  ‘f' through ‘j’ are connected.  But the ‘a-e’ strip is not connected to the “f-j” strip.

# Example Connection
In the diagram below, we have a simple circuit that lights up an LED.  The connections are as follows:

* Battery (B1)
  * + goes to the top bus (red wire, red bus label)
  * - goes to the lower bus (black wire, blue bus label
* Jumpers (Red/Black lines)
  * Black connects the - bus to terminal strip(column) 27
  * Red connects the + bus to terminal strip 26
* Green LED (D1)
  * anode side plugged into terminal strip 26
  * cathode plugged into terminal strip 24
* Resistor (R1)
  * left side plugged into terminal strip 27
  * right side plugged into terminal strip 24

<img width="400" alt="Diagram 1.  An LED wired up on a breadboard." src="https://github.com/user-attachments/assets/b9900cf6-3aa7-46dd-a04e-fb4449f36d61" />

Below is a photo of a very similar wiring.

<img width="600" alt="A photo of an LED wired up on a breadboard." src="https://github.com/user-attachments/assets/823d3dbf-6716-47f5-a96f-b7cebb52fd10" />


# Some Handling and Wiring Tips!
* Remove the power while wiring!  
  * Some components are sensitive to power and you can damage some parts if they are connected to power.
* ICs, here especially ones in DIP packages, are sensitive to static electricity.  If you walk across a carpet, build up a charge, and then touch one of the pins with a spark, that could kill a chip.
  * Avoid touching the pins!
  * Try to ground yourself occasionally.  
  * For more info, see google or Linus here: https://www.youtube.com/watch?v=jQRIzgEVsjI  

# Exercise 1 - Adding a Switch
Given the circuit above, how would we add a switch so that the LED was not always lit, but when the switch was activated, the light would turn on?

[[Exercise 1 Answer]]