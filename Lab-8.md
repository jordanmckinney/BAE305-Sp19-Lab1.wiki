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
Question 1: 
We found that the current through the button for circuits 1 and 2 resulted in similar values across the LED.

Question 2: 
When our LED was turned on in circuit 2, Vce was 0.030V, which is a lot closer to the ideal voltage drop. Which is supposed to be a fraction of a volt for the transistor compared to the 1.2V listed in the data sheet early on in the lab document.

Question 3: 
The voltage drop for circuit 4 was 0.075V. The voltage drop for the motor was about 2.5 times more than the voltage drop in the LED circuit.

Question 4: 
Approximately 2.18 Amps were passing through the motor while the switch was turned on. If the switch was just barley able to meet the current requirements for the LED, a transistor switch would be necessary. It would be necessary in order meet the requirements for the motor because the current needed through the motor is much larger than what is needed for the LED.

Question 5: 
The Saturation voltage for circuits 2, 3, 4, and 5 are very similar while the switch is turned on or the component is in the high/bright mode. The saturation voltage for the dim/low modes are similar for circuits 2 and 3, however circuit 4 is almost one volt larger and circuit 5 is a lot smaller than the rest. Also, the gains for circuit 5 are much larger than the gains in circuit 3.


