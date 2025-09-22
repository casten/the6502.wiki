# Debugging Tips
If you are like me, it did not work the first time!  It turns out in my case I had a loose wire.

Here are some troubleshooting tips.
* Hook up the Arduino + Web Debugger and watch the output to see that things are behaving as expected.  

| ℹ️ Debugger + Wiring Note |
|---|  

If you hooked up the data lines directly from the 6502 to the 65C22, there may be no more room for the Debugger Hat’s Data lines monitoring wires like this:  
![425509a7-b4ee-48b7-a244-e1a44dbfb997](https://github.com/user-attachments/assets/12fa7a41-0d0d-4c82-9177-7a08a896a318)
|The 65C02 to 65C22 data lines.|
|---|  

If that is the case, how can we plug in the Debugger Hat’s wires to monitor the Data line values?    

Since we have the lines running to the ROM, we can share the connections from there.  My wires were too short, so I had to make some longer wires to make the reach.  

![5d50ba03-26fb-4b0f-b553-dbe8dc5a64b7](https://github.com/user-attachments/assets/0bd2bd17-b95d-40b9-8d27-ab688ab36d91)
| Rerouting the Data lines to make room for the Debugger Hat data monitor wires. |
|---|  

* You can look at[ the output here](https://github.com/casten/the6502/wiki/Show-%27H%27-Debugger-Output) to compare what you get against what we expect. 

* Reflash your ROM with the “all 0xeaea” image and see if that output matches what we got earlier.  If that is not looking right, you can work backwards until that is working properly.  It’s usually a matter of a loose wire.
