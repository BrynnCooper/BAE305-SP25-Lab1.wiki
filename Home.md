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
4. Connect the black wire on the DMM to the ground terminal of the DC power supply
5. Connect the red wire on the DMM to the positive terminal of the DC Power supply

Setting up the Function Generator
1. Connect a 10KΩ to the output of the Function Generator
2. Set the FG to produce a 2kHz sine wave of maximum amplitude
3. Observe the signal with the oscilloscope
4. Use cursor settings and on-screen settings to find information
5. Attach Fluke DMM red wire and black wire to opposite sides of the resistor to find information


# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures

Resistance: 
* To find the expected value of each resistor, compare the colors of each of the four resistors to the “Resistor Color Code” Table provided in the Lab 1 directions. 
* To receive the measured value of each resistor, place the red and black wire of the DMM on the resistor and see the value.
* To calculate the minimum and maximum values of each resistor, multiply the measured value by the expected plus-or-minus tolerance value.

Capacitance:
* To find the expected capacitance values, compare the provided markings on each capacitor head to the capacitor calculation guide provided in the Lab 1 directions. 
* To receive the measured value of each capacitor, place the red and black wire of the DMM on the capacitor and see the value in Farads.

DC Power Supply:
* To find the voltage values on the DC Power supply, plug the red wire of the DMM into the positive DC terminal and the black wire of the DMM into the negative DC terminal and set the voltage value to the desired value. See the measured value on the DMM.
* To measure the value of the 3.3 / 5V and 12V outputs, change the positive terminal DC to the marked 3.3 / 5V or 12 V output, making sure the switch on the back of the DC is switched to the wanted value. See the measured value on the DMM.

Function Generator:
* To measure the sine wave using the “counting squares” method, we counted the squares on the oscilloscope screen from top peak to bottom peak vertically for amplitude. For frequency, we counted the squares from peak to peak horizontally and found the inverse. Then, we measured the distance of the square using the cursor feature, finding both sides of the square to be 5V. 
* To measure the sine wave using the moveable cursor method, we moved the cursor from the top peak and then to the bottom peak, adding the two voltage values together. To measure the frequency, we moved the cursor from one peak to the next peak horizontally, subtracting these values and finding the inverse.
* To measure the sine wave using the measurement features of the oscilloscope, we simply looked at the bottom left measurement box and noted the amplitude and frequency.
* To measure the sine wave using the Fluke DMM, we connected the red wire of the DMM to one side of the 10KΩ and the black wire of the DMM to the other side. To find amplitude we set the DMM to the voltage setting and multiplied the value by the sqrt(2) times 2. For frequency, we set the DMM to the Hz setting and noted the value.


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

3. The results obtained for step 1.3 of this lab are shown in the table below.
**D.C. Power Supply Readings (V)**
|Expected Value|Actual Value|
|-------------|-------------|
|1.5|1.498|
|7|7.00|
|12|11.99|
|3.3|3.418|
|5|5.218|
|12|12.06|
**D.C. Power Supply Readings (V)**
| Expected Value | Actual Value |
| ------------- | ------------- |
| 1.5 | 1.498  |
| 7  | 7.00  |
| 12  | 11.99  |
| 3.3  | 3.418  |
| 5  | 5.218  |
| 12  | 12.06  |

2. The results obtained for step 1.4 of this lab are shown in the table below.
**Resistor Values Table**
|Color Code|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|----------|
|Brown, green, black, gold|15|15.2|Yes|
|Green, blue, red, gold|5600|5602|Yes|
|Brown, black, red, gold|100|99.2|Yes|
|Brown, black, blue, gold|10M|10.09M|Yes|

# Discussion

Discussion Question 1: Do the instruments agree with each other? Why?

The instruments almost agree with each other because no power supply is perfect, so the output value will always be slightly different than what it says it is supplying. This is why it is important to measure values in circuits. 

Discussion Question 2: Do the instruments agree? Why?

Yes, the instruments agree. The square method was the most inaccurate, but all measurement styles fell between the tolerance range. This is because the function generator is supplying the power and the oscilloscope and DMM are reading this power, so the only difference between these values is the error in each measurement tool. The method of squares was the least accurate because it relies on calculating rough estimates instead of exact readings. 

One thing that we changed in this lab that had an impact on the results was to untangle the wires on the DMM and make sure everything was properly pushed down. This changed our DMM readings slightly and made them more accurate. We also attempted the function generator “counting squares method” and “cursor method” to the most accurate number, but do realize that there is random error present as we could not get the cursor exactly to the center of each peak. The results of these discussion questions highlight that while these methods are very close to exact measurements, every way of measuring has some error present that has to be accounted for.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).
In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.

