# Lab 6 - Simple Robot Sensing and Movement

# By: Jordan McKinney 
# Summary
In this lab we had two objectives; to learn how to use the line sensors on the robot, and how use the Arduino to control the movement of the robot. Our group coded the Arduino to measure and print out the voltage that the line sensors read. We did this several times under varying types of light.  We then used the values of these measurements to program the robot to sense when the floor changed color. We also used the Arduino to control the speed and movements of the robot. These exercises helped us to familiarize ourselves with the Arduino coding software, which we will find useful in the future. 

# Materials
1 Computer with Arduino 
1 Robot 
# Assembly Procedures
Part 1- 20/20 Vision
Objective: Learn how to use the line sensors on the robot.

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




![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/stop.PNG)

# Test Procedures
We used a black piece of tape on the floor to "steer" the robot. Ideally, the sensors on the front of the robot would sense when the robot veered off course and would send a signal to the wheel motor in order to correct the path of the robot.

# Test Results
We assembled the robot and connected the arduino to a computer that had been preprogramed to control the robot. The first time we tested it, our wheels spun two different ways. The solution for this was to switch the black and red wires of the wheel that was spinning the wrong way. The second time we tested the robot we found that the sensors were a bit too far off the ground.
# Discussion
We found that we may need to make a few modifications to the height of the sensors on the front of the robot.