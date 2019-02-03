# Lab 3 - Circuit Simulation

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)

# Assembly Procedures
Provide basic summary of steps performed in lab (Do not copy and paste from lab assignment.) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.
1. This is step 1.
2. This is step 2.
3. This is step 3.
I am now including an image as an example: 
![](https://github.com/joedvorak/BAE305-Sp19-Lab1/blob/master/Repository%20Creation.png)

# Test Equipment
1. Breadboard
2. PartSim
3. Fluke Multimeter (#89)
4. DC Power Supply Model 1301A

# Test Procedures
### Manual Testing

To measure the voltage drop across a resistor, the multimeter had its two wire ports in COM and VOhms, and was placed in parallel with the resistor. 

To measure the current through a resistor, the multimeter had its two wire ports in COM and mA, and was placed in series with the resistor.  

### PartSim
Once the circuit has been constructed in PartSim, 'Probes' in the top right corner was selected, and a probe was added to all resistors in the circuit and at least one net. The program was ran under Transient Response. 

To determine the voltage drop across each part, the net voltages (found in the 'Report') were subtracted from one another based on their locations to the resistors. 

**Example from Part 1:**

Net1000 10V

Resistor 1 = 1K

Net1001 = 8.80V

Vdrop R1 = 1.2V

*Resistor 1 had Net1000 to the left and Net1001 to the right of the resistor

To determine the currents passing through the resistors, we selected 'Transient Analysis' located next to the 'Report' tab. Since we put a probe on all resistors, we hovered over each probe line on the Time vs. Current graph, and the current was listed for each resistor. 

**How did you test the system to get your results**

# Test Results

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part1results.PNG" align="center" height="95"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part2results.PNG" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part3results.PNG" align="center" height="120"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-01-31%20at%204.31.24%20PM.png" align="center" height="400"  ></a>


# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

