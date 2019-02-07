# Lab 3 - Circuit Simulation

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
The objective of this lab was to use PartSim, a simulation software, to verify Kirchoff's voltage and current law while also applying  and verifying Thevenin's and superposition theorems to analyze specific electrical circuits. The lab was divided into four parts. Part 1 consisted of using PartSim to create a simulated series circuit to find the voltage drops and currents across each resistor and testing our simulated values by using a breadboard circuit. In Part 2, we  built a parallel circuit in PartSim, and using another breadboard circuit, found the currents in each branch of the circuit, a process which verified Kirchoff's Current Law. using the same method, but for voltage, we verified Kirchoff's Voltage Law. In Part 3, We used various equations to find sensor resistances, a process normally done by Potentiometers. In Part 4 of this lab, we experimented with TinkerCAD to create a circuit that had an Arduino which will be a helpful aid in complicated circuit simulation.  

# Materials
* Multiple jumper wires
* Resistors with color code: 
  * brown, black, red (1 kOhm)
  * red, red, red (2.2 kOhm)
  * green, black, red (5 kOhm)
  * yellow, violet, red (4.7 kOhm)
  * red, red, brown (220 Ohm)
  * blue, grey, red (6.8 kOhm)
  * brown, black, orange (10 kOhm)
  * yellow, violet, yellow (470 kOhm)
  * orange, orange, orange (3.3 kOhm)  

# Assembly Procedures

### Part 1
We needed to build the following circuit:
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Lab3p1.PNG" align="right" height="300"  ></a>

1. Connect the voltage and ground wires from DC power supply to the breadboard. 
2. Connect the voltage wire to the horizontal power rail and ground wire to the horizontal ground rail.
3. Connect a jumper wire from the horizontal power rail to one of the vertical power rails. 
4. Connect the resistor for R1 in the power rail in line with the jumper wire to hole B13.
5. Connect the resistor for R2 in hole C13 to hole G12. 
6. Connect the resistor for R3 in hole I12 to the vertical ground rail.
7. Connect a jumper wire from the vertical ground rail in line with the resistor for R3 and the horizontal ground rail.


<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-02-05%20at%209.54.16%20AM.png" align="center" height="300"  ></a>



### Part 2
We needed to build the following circuit:
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Lab3p2.PNG" align="right" height="300"  ></a>
1. Connect the voltage and ground wires from DC power supply to the breadboard. 
2. Connect the voltage wire to the horizontal power rail and ground wire to the horizontal ground rail.
3. Connect a jumper wire from the horizontal power rail to one of the vertical power rails. 
4. Connect the resistor for R1 in the power rail in line with the jumper wire to hole A12.
5. Connect the resistor for R2 in hole B12 to hole C17.
6. Connect the resistor for R3 in hole D17 to C21.
7. Connect a jumper wire from A21 to the vertical ground rail.
8. Connect the resistor for R4 in hole E12 to hole H21.
9. Connect a jumper wire from hole F21 to hole E21
10. Connect the resistor for R5 in hole C12 to hole F12.
11. Connect a jumper wire from hole I12, across the vertical rail, to A12.
12. Connect the resistor for R6 in hole B12 to hole B21.
13. Connect a jumper wire from hole A21, across the vertical rail, to J21.
14. Connect the resistor for R7 in hole C12 to hole D17.
15. Connect the resistor for R8 in hole E17 to hole D21. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Image-1.jpeg" align="center" height="350"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/IMG_4644.jpeg" align="center" height="300"  ></a>  

### Part 3
We needed to build the following circuit on part sim:

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-01-31%20at%204.18.36%20PM.png" align="right" height="350"  ></a>
1. From 'Generic Parts,' find 'Ports,' select the 'GND,' and drag it to the workspace.
2. From 'Generic Parts,' find 'Sources,' select the 'Voltage Source (DC),' and drag it to the workspace, above the GND.
3. From 'Generic Parts,' find 'Passives,' select the 'RESISTOR GENERAL,' and drag one on to the workspace, next to the voltage source. 
4. Drag another resistor to the workspace and place it below the previous resistor. 
5. Drag another GND to the workspace and place it below the second resistor.
6. Drag another voltage source to the workspace and place it between the two resistors and to the right.
7. Drag another GND to the workspace and place it to the right of the voltage source just placed. 
8. Connect the first GND to the first voltage source.
9. Connect the first voltage source to the first resistor.
10. Connect the first resistor to the second resistor.
11. Connect the second resistor to the second GND.
12. Connect the third voltage source and the line connecting the two resistors.
13. Connect the third GND to the third voltage source.  

### Part 4
We needed to run the Analog Input on TinkerCAD
1. Start a simulation.
2. In the components drop down, find 'Starters,' 'Arduino,' select 'Blink,' and drag it on to the workspace.
3. In the components drop down, find 'Starters,' 'Arduino,' select 'Analog Input,' and drag it on to the workplace.
4. Connect 'RX0' on the Analog Input to 'A0' on Blink.  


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

For Part 3, we used the equation: Vout = (R2/(R1+R2))*Vin    & the circuit below to find the answers for Q4-Q7.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-01-31%20at%204.18.36%20PM.png" align="center" height="250"  ></a>



# Test Results

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part1results.PNG" align="center" height="95"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part2results.PNG" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-01-31%20at%204.31.24%20PM.png" align="center" height="400"  ></a>  

# Discussion
## **Part 2.1**
**Q1:Nodal Equations** 

* I1 = Iv1
* I2 = I1 - I3
* I4 = I1 + I5 
* I5 = I6 + I7
* I6 = I5 - I7
* I7 = I5 - I8

## **Part 2.2**
**Q2:Branches with same and different voltages**
Based off of our DMM measured values, branches Vr3 & Vr4 are about 7.7V, Vr6 & Vr7 are about 7.2V, Vr2 & Vr8 are about 0.2V. Branches Vr1 and Vr5 are different. 

**Q3:Why is there a difference in the voltage in some branches?**
There is a difference in some of the branches because of Kirchoff's Voltage Law. Additionally, voltage is constant in parallel circuits, but is summed in series circuits hence Vr2 +Vr3 = Vr4.

## **Part 3**
**Q4-Q7**
* Q4: What is the sensor resistance (R1) when the sensor reads 3.63V?
* Q5: What is the sensor resistance (R2) when the sensor reads .354V?
* Q6: What is the sensor resistance (R3) when the sensor reads 1.09V?
* Q7: If the maximum current for the sensor is 0.4mA, will the sensor work with this circuit? What is the maximum current for this circuit?   

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part3results.PNG" align="center" height="120"  ></a>

* If the max current for the sensor is 0.4mA, the sensor will blow out because the circuit's max exceeds the sensor's. 

## **Difficulties**   

In Part 2, we encountered some difficulties with the breadboard circuit configuration. During the first assembly, we correctly placed the resistors in parallel and series as referenced in the circuit, but we failed to connect each resistor to their respective nodes. Once we realized that was incorrect, we reconfigured the breadboard to correctly display the circuit. 

In Part 4, we had some difficulty with TinkerCAD beginning our simulation, so we had to experiment a little with the software to find the correct starting point. The key to our success in this exercise was to begin in the Circuits section, rather than in the 3D Designs. 
