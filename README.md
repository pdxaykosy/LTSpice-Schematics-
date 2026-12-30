Bridge Rectifier:
A simulated bridge rectifier showing the creation a low varying ac signal to simulate dc results

Completed Counter and Decoder:
This is an LTSpice schematic of a 4 part counter and decoder. The first part functions as a clock, using a 5 inverter based configurated, 2 more inverters, resistors and capacitors to create a periodic signal for the rest of the system to read. The 2nd part of this system is composed of two parts, the counter bit 0 and the counter bit 1, whose jobs are to create binary outputs corresonding to the clock and/or one another. The last stage takes the binary inputs and then decodes them into decimal values. 

Counter Decoder Outputs:
Here is a graph of what the outputs look like from the decoder. The separate colors aligning the bottom show when it reads a low input. The LEDs configured in active low mode turn on when a low input in read. This shows me that it is working

Counter and Decoder on Breadboard:
A built version of the whole counter decoder system

Current Mirror:
A LTSpice schematic of a current mirror whose job is to regulate voltage 
