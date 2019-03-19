# Lab 7 - Sensors and Feedback Control

# By: Jordan McKinney 
# Summary
The objective of this lab was to use the light sensors to follow the line and turn around. The robot that we built in a previous lab was the main focus of this lab. Similar to lab 6, we used the Arduino to program the line sensors on the robot. We used the previous found voltage values to program the robot to sense where the floor had tape on it. However, in this lab we had the robot follow tape in the shape of a U, complete a 180 degree turn once it reached the end, and repeat the process four times. 
# Materials
1 Computer with Arduino 
1 Robot 
1 Black U on the floor
# Assembly Procedures

We used the following code to get the sensors on the front of the robot to read voltage. We received measurements from three different types of light, ambient, flashlight, and black. Then we used the same procedure, but on the tie floor versus the black tape. We found that the voltage ranges were all different, and were able to use these measurements in the next part of our lab.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/data%20collect.PNG)


Part 2- Move It, Move It
Objective: Use the Arduino to control the movement of the robot.

In this section of the lab, we programmed the Arduino to move the robot forward at different speeds (slow, medium, fast). Using this code we were able to time how long it takes for the robot to travel 10 feet at each speed, which we used in the next step of the lab.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/slow.PNG)

This is the coding we used for the slow speed.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/forewarrd.PNG)

This is the coding we used for the medium speed.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/fast.PNG)

This is the coding we used for the fast speed.

The values we obtained from the procedure above helped us to create a program that caused the robot to travel forward for 10 feet, reverse, and travel backwards for 10 feet. We then were instructed to build a program that would sense when the robot was near black tape and would send a signal to the wheel motor to stop the robot where the black tape started. This coding is shown below.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/stop.PNG)

# Testing
We used a black piece of tape on the floor to signal where the robot should stop. Ideally, the sensors on the front of the robot would sense when the robot was near the black tape and would send a signal to the wheel motor to stop the robot where the black tape started. However, we had some troubles choosing the correct sensor values and performed part 1 of the lab several times before we finally selected the values shown in the code above. 
We also tested different PWM values for the first portion of part 2 of the lab. When we changed the PWM values, it changed the speed at which the wheel motors turned, and increased or decreased the speed of the robot. In doing this, we were able to find the slowest and fastest possible speeds of the robot.


# Discussion
Question: What is your cutoff value to distinguish between tape and no tape?
The cutoff value we decided on was 3.3 volts. The sensors would read above 3.3V when placed above the black tape, and when above the plain tile they would read much smaller values.
Question: What is the minimum output for the robot to move forward?
The slowest speed we were able to get our robot to move forward at was 55.



Do you want to set the speed based only upon the current sensor readings, or do you want to use the sensor readings to incrementally change the speed of the wheels, or some combination of both?


How can you keep the robot from zigzagging back and forth across the path, rather than smoothly converging on the path?
