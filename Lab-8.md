# Lab 8 - Transistors And Transistor Switches  

# By: Jordan McKinney 
# Summary
The objective of this lab was to learn how transistors may work as switches, and how to use current control devices. We used these components to create 5 different circuits that we used to measure voltages in order to test the transistor. We also utilized the transistor with Arduino to control the fan's speed over a duration of time.

# Materials
1 Computer with Arduino 
1 Bread Board
1 Potentiometer
1 2.2 Ohm resistor
1 270 Ohm resistor
1 1 kOhm resistor
Some Wires 
1 TIP 31C Transistor
1 Diode
1 LED
1 Fan
1 Push Button
1 DMM

# Assembly Procedures

We used the following code to follow delay, ramp up, max speed, ramp down, and repeat process. We then built the circuit as specified by the schematic and made small changes as needed for each iteration.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab%208%20code.jpeg)

# Testing
The first test was to check the value of the resistors by using the DMM to measure the actual resistance across each of the three resistors. For each circuit we took voltage measurements from the specified test points to ground on the schematics and across the specified components in the circuit. From these values we calculated currents and gains. The final testing step was uploading the Arduino code for part 7 onto the board and checking to see if it would follow the required speed control over the specified time. 

# Testing Results

Below are the results from the tests we performed
Resistors:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data.png)

Circuit 1:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data1.png)

Circuit 2:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data2.png)

Circuit 3:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data3.png)

Circuit 4:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data4.png)

Circuit 5:
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/lab8data5.png)

# Discussion
Question 1: The current through the button for circuits 1 and 2 resulted in the exact same values across the LED.

Question 2: When the LED was on in circuit 2, Vce was 0.032V. This much closer to the ideal voltage drop, which is to be a fraction of a volt, for the transistor compared to the 1.2V listed in the data sheet early on in the lab document.

Question 3: The voltage drop, Vce, for circuit 5 was 0.077V. The voltage drop for the motor is about 2.5 times larger than what is was in the LED circuit.

Question 4: Around 2.17 Amps was passing through the motor when the switch was on. If the switch was just barley able to meet the current requirements for the LED, a transistor switch would be necessary in order meet the requirements for the motor because the current needed through the motor is significantly larger than what is required for the LED.

Question 5: The Saturation voltage for circuit 2, 3, 4, and 5 are all very similar when the switch is on or the component is in the high/bright mode. The saturation voltage for the off or dim/low mode are similar for circuits 2 and 3, but circuit 4 is almost 1V larger and circuit 5 is much smaller than the rest. The gain for circuit 5 is also substantially larger than the gain in circuit 3.


