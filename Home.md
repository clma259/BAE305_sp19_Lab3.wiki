# Lab 3 - Circuit Simulation

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
Lab goal; summary of work performed; summary of outcome
Lab 1 will be somewhat different since this is an introduction to the equipment.

# Materials
List materials used in the lab (not the testing equipment, but that used to build the lab project)

# Assembly Procedures
Before assembling the line follower robot, begin by practicing soldering on old circuitry making sure the iron is properly tinned. Once you can solder without shorting the practice circuit, you may solder ten pins onto the power supply stick like the image below. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_5588.JPG" align="center" height="300"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/IMG_4634.jpeg" align="right" height="300"  ></a>
1. Grab the two front motor mounts, two rear motor mounts from the shadow chassis kit, and the two motors. 
2. Insert the motors into the mounts being sure not to snag any wires. 
3. Attach the two motors to the bottom chassis like shown below. (Hint: the rounded part of the motor mounts must face inward.) 
4. Attach the wheels to each motor making sure the flat edges of the motor shaft align with the flat edges of the wheel. 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55901.jpg" align="right" height="350"  ></a>
5. Obtain the line follower mount, line follower mount plate, two line follower boards and two sets of 3x3 wire jumper cables. 
6. Place the two line follower boards on the mount with the sensors facing away from the two long prongs. One line follower should be placed on each end with the middle location left empty. 
7. Secure the sensors by placing the mount plate on the line follower mount by sandwiching the sensors between the two. 
8. Attach the jumper cables so that black goes to GND, red goes to VCC, and white goes to OUT.
9. Clip the whole assembly to the bottom of the front chassis (The side with the largest hole closest to the edge - see image right). 
10. Obtain the battery pack clip, battery holder, and 4 - AA batteries. 
11. Place the four AA batteries in the battery holder following the diagram on the bottom of the holder for proper orientation. 
12. Place the battery holder near the middle back of the chassis located over the rectangular cut out. (The batteries should run parallel with the front and back of the chassis). 
13. Match the ridges in the battery clip to the batteries in the holder, and clip into the bottom chassis. 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55912.jpg" align="right" height="350"  ></a>
14. Obtain four side struts and one nub caster. 
15. The nub caster clips into the bottom chassis (rounded part facing the ground) in front of the battery clip (closest to the edge of the chassis). 
16. Take the four side struts and clip them into the four "corners" (the shortest sides of the octagon) of the bottom chassis. 
17. While aligning the top chassis so that the smaller rectangle is on the side with the line sensors, thread the cables through the oval holes. (The left line sensor wires and left motor wires thread through the left oval and vise versa for the right side - see image to the right). 
18. Press down on the chassis to clip in all 8 contact points. 
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/pins1.PNG" align="right" height="250"  ></a>
19. Remove the paper backing on the white breadboard and stick it on the back right corner of the top chassis.
20. Remove the paper backing on the smaller blue breadboard and stick it towards the middle front of the top chassis.
21. Place the TB6612 h-bridge on the mini breadboard.
22. Place the power supply stick that you soldered earlier on the white breadboard so that GND aligns with (-) and VCC aligns with (+). 
23. Place the arduino on the bottom left corner of the top chassis using tape.
24. Wire everything using the guide on the right. Example on how to read it: Arduino pin 5 gets directly wired to the TB6612 h-bridge PWMA pin.
25. Plug in the battery to the power supply. 
26. Verify with the instructor or TA that the components are wired correctly. 
27. The finished product resembles the pictures below.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55931.jpg" align="center" height="400"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_4559.jpg" align="center" height="400"  ></a>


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


**Q1:Nodal Equations** 
* I1 = Iv1
* I2 = I1 - I3
* I4 = I1 + I5 
* I5 = I6 + I7
* I6 = I5 - I7
* I7 = I5 - I8

**Q2:Branches with same and different voltages**
Based off of our DMM measured values, branches Vr3 & Vr4 are about 7.7V, Vr6 & Vr7 are about 7.2V, Vr2 & Vr8 are about 0.2V. Branches Vr1 and Vr5 are different. 

**Q3:Why is there a difference in the voltage in some branches?**
There is a difference in some of the branches because of Kirchoff's Voltage Law. Additionally, voltage is constant in parallel circuits, but is summed in series circuits hence Vr2 +Vr3 = Vr4.

**Q4-Q7**
* Q4: What is the sensor resistance (R1) when the sensor reads 3.63V?
* Q5: What is the sensor resistance (R2) when the sensor reads .354V?
* Q6: What is the sensor resistance (R3) when the sensor reads 1.09V?
* Q7: If the maximum current for the sensor is 0.4mA, will the sensor work with this circuit? What is the maximum current for this circuit?
* If the max current for the sensor is 0.4mA, the sensor will blow out because the circuit's max exceeds the sensor's. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Part3results.PNG" align="center" height="120"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab3/blob/master/Screen%20Shot%202019-01-31%20at%204.31.24%20PM.png" align="center" height="400"  ></a>

# Discussion
Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?