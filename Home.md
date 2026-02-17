# BAE305-SP26-Lab3

# Basic Circuits

Tom Beresnyak and Brandon Rutland

## Introduction

The purpose of this lab was to develop basic circuit construction and measurement skills by building and testing DC resistor networks. A soldered series circuit and a breadboard parallel/series circuit were constructed and measured using a digital multimeter and DC power supply. Voltage and current measurements were collected to experimentally verify Ohm’s Law, Kirchhoff’s Voltage Law (KVL), and Kirchhoff’s Current Law (KCL).

Additional measurements were performed to determine Thevenin and Norton equivalent values and compare calculated results with measured data. The lab emphasized proper meter usage, resistor verification, and safe soldering techniques while reinforcing fundamental circuit analysis principles.

## Methods/Tests

Resistor values were first verified using a digital multimeter before circuit construction. A series circuit was soldered onto a protoboard using the specified resistor values and connected to a regulated DC power supply. Voltage drops across each resistor and total circuit current were measured using proper DMM settings and lead placement.

A second circuit consisting of series-parallel resistor branches was built on a solderless breadboard. Supply voltage was verified to be within tolerance before measurements were taken. Currents through each branch and voltages across each resistor were measured and recorded. The load resistor was then removed to measure open-circuit voltage, short-circuit current, and equivalent resistance for Thevenin/Norton analysis using the procedures defined in the lab manual.

Schematics and circuit drawings were used to guide construction and measurement points.

### Schematics:

> * Diagram 1

<img width="282" height="292" alt="Screenshot 2026-02-16 212511" src="https://github.com/user-attachments/assets/ebfb5fa8-0b58-41d4-ac0c-4208a77d2589" />

>* Diagram 2

<img width="563" height="262" alt="Screenshot 2026-02-16 212602" src="https://github.com/user-attachments/assets/b2202421-43bf-4a77-89c0-c7dd5d49da6b" />

>* Diagram 3

<img width="447" height="291" alt="Screenshot 2026-02-16 212638" src="https://github.com/user-attachments/assets/07be2dd4-9f59-4faf-88c1-bf199673cee6" />

## Results

Measured resistor values, circuit currents, and voltage drops were recorded in tables and compared with calculated values derived from Ohm’s Law and circuit analysis. Separate tables were completed for:

* Verified resistor values

* Series circuit voltage and current measurements

* Parallel/series circuit branch currents

* Voltage comparisons (measured vs calculated)

* Thevenin and Norton equivalent values

Measured and calculated values were then used for KVL, KCL, and power balance verification.

### Data Tables:

>* Table 1: 

<img width="776" height="572" alt="Screenshot 2026-02-16 214847" src="https://github.com/user-attachments/assets/2ed12e69-2efc-4c29-9ac4-d0f15ab4c2bc" />

## Discussion

Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law? 

Yes, 
∑Itotal=0=I1−I23−I4−I5
∑
I
t
o
t
a
l
=
0
=
I
1
−
I
2
3
−
I
4
−
I
5
 
, which is true. If you take into account that our precision is only two decimal places and it comes out that current one is equal to the rest of the currents summed. 

Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law? 

Yes these values also agree with the calculated and Kirchhoff’s Voltage Law. The equation 
∑Itotal=0=Vtotal−V1−V2−V3−V4+V5
∑
I
t
o
t
a
l
=
0
=
V
t
o
t
a
l
−
V
1
−
V
2
−
V
3
−
V
4
+
V
5
 
 which does work with the measured values. The expected values are found by V=IR, so V1=(4.7K ohms)(1.82mili Amps)=8.554 volts, V2=(6.8K ohms)(.17mili Amps)=1.156 volts, V3=(15K ohms)(.17mili Amps)=2.55 volts, V4=(220K ohms)(15.5 micro Amps)=3.41 volts, V5=(2.2K ohms)(1.64 mili Amps)=3.608 volts. All of these make sense with what was measured. V4 and V5 are the same in measuring because they are in series making them the same voltage. 

Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated? 

Power is defined as P=VI or V2/R. The power delivered by the power supply is (12 volts)(1.51 mili Amps)= .01812 Watts. 

The total power dissipated is (8.48 Volts)2/(4.691K Ohms)+(1.14 Volts)2/(7.09K Ohms)+(2.368 Volts)2/(14.7K Ohms)+(3.511 Volts)2/(227.3K Ohms)+(3.511 Volts)2/(2.149K Ohms)=.0214 watts. 

This is not exactly the same values as the dissipated power. This could be due to accuracies of the measurements, only so many decimals are given. It also could be due to things like loss of voltage over wires due to heat which leads to a different calculated loss. 

Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values? 

RTH=4.7K(6.8K+15K)4.7K+6.8K+15K=3.866K Ohms
R
T
H
=
4
.
7
K
(
6
.
8
K
+
15
K
)
4
.
7
K
+
6
.
8
K
+
15
K
=
3
.
866
K
 
O
h
m
s
 
, 
VTH=12V(6.8K Ohms+15K Ohms4.7K Ohms+6.8K Ohms+15K Ohms)=9.87 Volts
V
T
H
=
12
V
6
.
8
K
 
O
h
m
s
+
15
K
 
O
h
m
s
4
.
7
K
 
O
h
m
s
+
6
.
8
K
 
O
h
m
s
+
15
K
 
O
h
m
s
=
9
.
87
 
V
o
l
t
s
 
, 
IN=9.87 Volts3.866 Ohms=2.55 micro Amps
I
N
=
9
.
87
 
V
o
l
t
s
3
.
866
 
O
h
m
s
=
2
.
55
 
m
i
c
r
o
 
A
m
p
s
 
. These are the calculated values which are extremely similar to the ones found in part 2.3. 
