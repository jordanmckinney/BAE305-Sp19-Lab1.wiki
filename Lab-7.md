# Lab 7 - Sensors and Feedback Control

# By: Jordan McKinney 
# Summary
The objective of this lab was to use the light sensors to follow the line and turn around. The robot that we built in a previous lab was the main focus of this lab. Similar to lab 6, we used the Arduino to program the line sensors on the robot. We used the previous found voltage values to program the robot to sense where the floor had tape on it. However, in this lab we had the robot follow tape in the shape of a U, complete a 180 degree turn once it reached the end, and repeat the process four times. 
# Materials
1 Computer with Arduino 
1 Robot 
1 Black U on the floor
# Assembly Procedures

We used the following code to get our robot to follow the tape. The code tells the Arduino to read the voltage from the sensors on the front of the robot, determine if that voltage is below the threshold we determined in lab 6, and based on the result either turn the motor on or off. 

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/Lab%207%20Code.PNG)
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/Lab%207%20Code%20pt%202.PNG)

# Testing
We used a black piece of tape on the floor to signal where the robot should stop. Ideally, the sensors on the front of the robot would sense when the robot was near the black tape and would send a signal to the wheel motor. Based on this signal the robot would correct its direction in order to keep the black tape between the two senors on the robot. We tested several different values of the wheel speeds until the robot smoothly followed the tape.
We also had some trouble with getting the robot to follow the line exactly. However, the most challenging part of this lab was getting the robot to complete the 180 degree turn once it reached the end of the black tape. We tested several different delay values and individual wheel speeds before we found a balance that worked. 


# Discussion
Question: Do you want to set the speed based only upon the current sensor readings, or do you want to use the sensor readings to incrementally change the speed of the wheels, or some combination of both?
We used a combination of both to set the speed. We used the sensor values to help us set the speed of the wheels while the robot was supposed to be following the U shape. Then, as we tried to smooth out the movements of the robot, we changed the speed of the slow wheel until the movements of the robot stopped being so jerky. Then, based off of those speeds, we were able to set the speed needed to complete the turn. 

Question: How can you keep the robot from zigzagging back and forth across the path, rather than smoothly converging on the path?
In order to keep the  robot on the path of the tape we set the robot to correct itself by slowing one wheel while keeping the opposite wheel the same speed, this caused the robot to turn towards the slower wheel. In order to keep the robot from zigzagging back and forth across the path we set the slower wheel to a slower speed, but not drastically slow. In the last lab, the slowest speed we were able to get our robot to move forward at was 55. So instead of setting the speed of the robot to zero, we chose 50.







