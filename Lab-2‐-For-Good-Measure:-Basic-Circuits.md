# Lab 2- For Good Measure: Basic Circuits
***
### By: Will Faulkner and Lauren Lanham
### February 10th 2025
***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; In this lab, we created a series circuit by soldering a protoboard and a parallel circuit on the breadboard. We measured the voltages and currents in both circuits. The measurements were used to verify Kirchhoff's voltage and current law. Then, we applied Thevenin's Theorems and superposition theorems to the parallel circuit to calculate Thevenin Resistance, Thevenin Voltage, and Norton Current. Lastly, we compared the calculated value to the measured value. This allowed us to verify that the theory of superposition and Thevenin's theorems are valid. 

## Materials
* A Soldering station
* A small piece of solder
* Solder protoboard
* Prototyping Breadboard
* Jumper wires
* Resistors: 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ

## Assembly Procedure
&nbsp;&nbsp;&nbsp;&nbsp; For this lab, two setups were needed. For the first part of the lab, we were analyzing a series circuit that was soldered to a Solder Protoboard. Using a soldering iron, the resistors and wires were soldered to the Protoboard to create the circuit seen in Figure 1. When using the soldering iron special precautions need to be taken. Always wear safety glasses and do not touch anywhere metal on the soldering iron. The iron needs to be heated to around 700 degrees Fahrenheit. The iron will be very hot and will burn you in an instant if you are not careful. In the second part of the lab, you are creating a parallel circuit based on the schematic in Figure 2. This parallel circuit is easier and safer to assemble. Since this will be assembled on a prototyping breadboard, no soldering will be necessary. Ensure that each resistor is in the proper place. In a breadboard like the ones seen in Figure 1 and Figure 2, each breadboard has rows marked with numbers and columns marked with letters. Voltage and current travel through rows but not up or down columns. For example, in our final series circuit seen in Figure 1, you will notice there are two resistor legs always in the same row to allow the voltage and current to flow through each resistor thus creating a closed circuit when we hook our power and ground leads from the D.C. Power Supply.
## Test Equipment
* Fluke 87 V True RMS Multimeter
* D.C. Power Supply
## Test Procedures
&nbsp;&nbsp;&nbsp;&nbsp; To start this lab, we measured the resistance of the resistors using the multimeter. We did this for two reasons. We wanted to verify that the resistors are within the tolerance before we use them in the circuits. In addition, also this gave us a more accurate value to use in calculations, which reduced some of the systematic errors in our data. 

&nbsp;&nbsp;&nbsp;&nbsp; The first circuit we built was a series circuit using the solder protoboard. It is important that we were able to solder safely and correctly. We first started with soldering a red wire that would allow us to connect power to the circuit. Then, we soldered the resistors in series. Lastly, we soldered a black wire into the board. The black wire will be where our ground is connected. Next, we set the DC power supply to 10V and connected it to the series circuit that we had created. The circuit diagram and our assembled circuit can be found in Figure 1. We then used the multimeter to measure the voltage drop across each resistor. To measure the voltage drop, we needed to position the multimeter in parallel with the resistor. To do this we attached the power to one side of the resistor and ground on the other side. For example, if you reference Figure 1, if we wanted to measure the voltage drop across R<sub>1</sub>, we would place the positive lead at place 1 and the negative lead at place 2. More explanation about voltage drops can be found in the Series Circuit Discussion section. We did this for each resistor and recorded the data in Table 2. The last thing we did with the series circuit was measure the current. To measure the current, we opened the circuit and placed the multimeter in series with the rest of the circuit. Since this is a simple series circuit, the current through all components will not change. More information on this can be found in the Series Circuit Discussion

&nbsp;&nbsp;&nbsp;&nbsp; The second part of the lab required us to build a parallel circuit as seen in Figure 2. Once we built the circuit on the prototyping breadboard, we connected the DC power supply and set it to 12V. This parallel circuit features a load resistor, R<sub>5</sub>, that we wanted to analyze to get an understanding of how Thevenin and Norton equivalent circuits work. Therefore, we first measured the voltage and current across R5, using the same techniques as in the series circuit, Table 3. We then removed R<sub>5</sub> from the circuit as seen in Figure 3. With this new circuit, we measured the current and voltage through all of the resistors. We recorded the current measurements in Table 4 and the voltage measurement in Table 5. Lastly, we calculated the Thevenin voltage (V<sub>TH</SUB>), resistance (R<sub>TH</sub>, Norton current (I<sub>N</sub>), load voltage (V<sub>L</sub>), and load current (I<sub>L</sub>) using the measured values for the resistors. The results can be found in Table 6.

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/Series.jpg" width="300" height="300"
alt="A schematic of a series circuit">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/SeriesCircuit.jpg" width="300" height="300"
alt="A picture of a series circuit">
<figcaption> <h6> Figure 1. The schematic (left) that was used to create our series circuit on a Solder Protoboard (right).</figcaption>
</figure>
</p>

***

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/Parallel%20w%20load.jpg" width="500" height="300"
alt="A schematic of a parallel circuit">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/ParallelCircuit.jpg" width="300" height="300"
alt="A picture of a parallel circuit">
<figcaption> <h6> Figure 2. The schematic (left) that was used to create a parallel circuit (right) to analyze voltage and current through a load resistor.</figcaption>
</figure>
</p>

***

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/Parallel%20no%20load.jpg" width="500" height="300"
alt="A schematic of a parallel circuit">
<figcaption> <h6> Figure 3. A schematic of our parallel circuit once we removed the load resistor.</figcaption>
</figure>
</p>

## Test Results
<p align="left">
<caption> <h6> Table 1. A table showing that the resistors we used or this lab were<br\>acceptable resistances across each resistor.</caption>
</p>

|Resistance| Tolerance| Measure Value| Acceptable|
|---|---|---|---|
|1000 K-Ohm|5% |985 Ohm| Yes| 
|2.2 K-Ohm| 5%| 2.172 K-Ohm| Yes|
|2.2 K-Ohm| 5%| 2.173 K-Ohm| Yes|
|5.1 K-Ohm| 5%|4.995 K-Ohm| Yes| 
|4.7 K-Ohm| 5%|4.665 K-Ohm| Yes|
|6.8 K-Ohm| 5%|6.7 K-Ohm | Yes|
|15 K-Ohm| 5%|14.71 K-Ohm| Yes|
|220 K-Ohm| 5%|218.6 K-Ohm| Yes|

<p align="left">
<caption> <h6> Table 2. The Series Circuit found in Figure 1 Voltages<br\>Across Resistors and Overall Current
</p>

|Voltage Across..| Voltage| Current|
|---|---|---|
|V<sub>R1</sub>| 1.21 Volts|1.24 mA|
|V<sub>R2</sub>| 2.67 Volts|1.24 mA|
|V<sub>R3</sub>| 6.13 Volts|1.24 mA|

<p align="left">
<caption> <h6> Table 3. The voltage and current measured across<br\>the load resistor (R<sub>5</sub>).
</p>

| | Measured
|---|---
|V<sub>L</sub>(Voltage across R<sub>5</sub>/R<sub>L</sub>)| 3.552 Volts
I<sub>L</sub> (Current across R<sub>5</sub>/R<sub>L</sub>)| 1.64 mA

<p align="left">
<caption> <h6> Table 4. A table of current comparisons for the parallel circuit<br\>(Figure 5) when the load is removed.
</p>

|Current|Measured Current| Calculated Current
|---|---|---|
|I<sub>1</sub> (I<sub>R1</sub>)|0.51 mA| 0.497 mA
|I<sub>2</sub> (I<sub>R2</sub>)|0.46 mA| 0.452 mA
|I<sub>3</sub> (I<sub>R4</sub>)|0.06 mA| 0.0443 mA

<p align="left">
<caption> <h6> Table 5. A table of voltage comparisons for the parallel circuit (Figure 5) when<br\>the load is removed.
</p>

|Voltage|Measured Magnitude| Calculated Voltages
|---|---|---|
|V<sub>1</sub>|2.325 Volts|2.317 Volts
|V<sub>2</sub>|3.035 Volts|3.03 Volts
|V<sub>3</sub>|6.66 Volts|6.653 Volts
|V<sub>4</sub> (same as V<sub>5</sub>)| 9.70 Volts|9.683 Volts 

<p align="left">
<caption> <h6> Table 6. Thevenin and Norton<br\>Calculated Equivalents.
</p>

||Calculated
|---|---
|V<sub>TH</sub>|9.683 Volts
|R<sub>TH</sub>| 3.764 K-Ohm
|I<sub>N</sub>| 1.631 mA
|V<sub>L</sub>| 3.554 Volts
|I<sub>L</sub>|1.630 mA

<p align="left">
<caption> <h6> Table 7. Power dissipated and produced by the<br/>parallel circuit with the load resistor removed (Figure 3).
</p>

|Component| Power
|---|---
|R1| 0.00119 W 
|R2| 0.00140 W
|R3| 0.00306 W
|R4| 0.000581 W
|V1 (see labeled in Figure 3| -0.00612 W
# Discussions
### Series Circuit Discussion
&nbsp;&nbsp;&nbsp;&nbsp; This part of the lab was mainly used to familiarize us with soldering techniques. As previously mentioned in this part we soldered resistors and wires to a breadboard as seen in Figure 1. Using our created circuit we did a quick analysis of the components in the circuit to demonstrate that a series circuit divides voltage throughout resistors but the current is the same throughout the loop. The current being the same makes sense. Since we have a series circuit, the charges can only go along one path, therefore the currents in a circuit must all sum to zero. The voltage on the other hand is divided among components however, when we measured the voltages across the resistors, this is representative of the voltage drop across the resistor. Therefore, similar to current, we can say the sum of all the voltages in a circuit must equal zero. These two phenomena are called Kirchhoff's Laws, specifically Kirchhoff's current law (KCL) and Kirchhoff's voltage law (KVL). We saw this trend happening in our expert. If you combine the voltages we measured across each resistor, you will find we had a total voltage drop of 10.003 Volts. Our D.C. Power Supply was set to 10 Volts, therefore nearly all the voltage we supplied to the circuit was measured with a low amount of error. The results from this part of lab can be seen in Table 2.

### Analyzing A Parallel Circuit Discussion
&nbsp;&nbsp;&nbsp;&nbsp;For the last part of this lab, we wanted to analyze a parallel circuit to perform an analysis of the voltages and currents across resistors. In addition, we wanted to get an understanding of how Thevenin and Norton equivalent circuits can be used to simplify a complex circuit into one voltage source and a resistor in series or one current source and a resistor in parallel. As seen in Figure 2, the first part required us to measure the resistance and voltage across the load resistor. These results can be seen in Table 3. Next we we removed the load to create a circuit that looked like the schematic seen in Figure 3. We then did a similar process to the series circuit and measured the current and voltage through each of the remaining resistors. These results can be seen in Table 3 and Table 4, respectively. In this portion, we also calculated the currents and voltages using KCL and Ohm's Law. We noticed a similar trend with this circuit to the series circuit where the voltage was divided among components in series but the current was the same. New for this circuit we learned and proved that for components in parallel, the voltage is not divided among elements, instead the current is divided. This makes sense because there are more paths or ways for the current to travel. Knowing all the currents and voltages across each resistor we also looked at the power each resistor dissipated, when the load resistor is absent from the circuit. We evaluated this using the equation P=I*V. The results can be seen in Table 7. We know power is labeled positive when going from higher to lower potential. Therefore all the resistors produce power and the voltage source would dissipate power. We also know that the power in a circuit should equal the power dissipated from a circuit. That is exactly the case that we see in our experiment. The last part of this lab involved calculations of Thevenin Voltage and Resistance, Norton Current, and the Voltage and Current across the load resistor. The results of these calculations can be found in Table 6. Using KCL and KCL combined with Thevenin and Norton's Theorems we were able to determine these values. These values can be used to validate our results. Furthermore, we also concluded that Thevenin Current (I<sub>TH</sub>) is equal to the current through the load resistor (I<sub>L</sub>). As seen in Figure 4, Thevenin's Equivalent circuit for this lab has a current of 1.631 mA, which is what the Norton Equivalent Current is also. As mentioned previously, we removed the load resistor from the original circuit (Figure 2) to create the circuit seen in Figure 4. Then using Thevenin's and Norton Theorems, paired with using KCL and KVL we were able to simplify the circuits. 

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/Thevenin%20Equivalent.jpg" width="400" height="300"
alt="Thevenin Equivalent Circuit">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab2/blob/main/Norton%20Equivalent.jpg" width="400" height="300"
alt="Norton Equivalent Circuit">
<figcaption> <h6> Figure 4. Thevenin Equivalent Circuit (left) and Norton Equivalent Circuit (right).</figcaption>
</figure>
</p>


## Conclusion 
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, this laboratory exercise provided hands-on experience in soldering techniques, constructing and analyzing electrical circuits, and verifying fundamental electrical laws and theorems. By building and measuring both series and parallel circuits, we learned to apply Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), Thevenin’s theorem, and superposition theorem. The practical application of these concepts reinforced the knowledge gained in lectures, helping us develop essential skills in circuit analysis and validation. This lab emphasized the importance of accurate measurement and data recording in engineering practices.