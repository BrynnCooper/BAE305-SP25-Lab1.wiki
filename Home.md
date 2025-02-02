# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Well-Equipped
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: 2/3/2025

# Summary

The goal of this lab is to learn how to operate different pieces of electronic testing equipment. We measured resistance, capacitance, and voltage using the oscilloscope, function generator, and digital multimeter. Finally, we created a repository in github to store the lab reports. This report is stored in this repository as a wiki.

# Materials

4 Resistors, 4 Capacitors

# Assembly Procedures
 
This lab included minimal assembly procedures, since the purpose was to use and read the different testing equipment. 

Testing the Resistors and Capacitors using the DMM: 
1. Attach the red wire of the DMM to one terminal of the resistor/capacitor
2. Attach the black wire of the DMM to the other terminal of the resistor/capacitor

Setting up the D.C Power supply
1. We began this task by setting the output current to a minimum. 
2. Next, we set the voltage to 1.5V, then 7.0V, then 12.0V to be tested by the DMM. 
3. We set the front dial to read D.C voltage. 

# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.
**Resistor Values Table**
|Color Code|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|----------|
|Brown, green, black, gold|15|15.2|Yes|
|Green, blue, red, gold|5600|5602|Yes|
|Brown, black, red, gold|100|99.2|Yes|
|Brown, black, blue, gold|10M|10.09M|Yes|
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**

|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|0.001|0.00105|Yes|
|2.2*10^-5|3.3*10^-4|No|
|1|1.05|Yes|
|100000|105000|Yes|
3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX
# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

Discussion Question 1: Do the instruments agree with each other? Why?

The instruments almost agree with each other because no power supply is perfect, so the output value will always be slightly different than what it says it is supplying. This is why it is important to measure values in circuits. 

Discussion Question 2: Do the instruments agree? Why?

Yes, the instruments agree. The square method was the most inaccurate, but all measurement styles fell between the tolerance range. This is because the function generator is supplying the power and the oscilloscope and DMM are reading this power, so the only difference between these values is the error in each measurement tool. The method of squares was the least accurate because it relies on calculating rough estimates instead of exact readings. 


Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?
Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).
In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.

