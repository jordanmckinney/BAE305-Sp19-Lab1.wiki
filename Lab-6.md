# Lab 6 - Simple Robot Sensing and Movement

# By: Jordan McKinney 
# Summary
In this lab we had two objectives; to learn how to use the line sensors on the robot, and how use the Arduino to control the movement of the robot. Our group coded the Arduino to measure and print out the voltage that the line sensors read. We did this several times under varying types of light.  We then used the values of these measurements to program the robot to sense when the floor changed color. We also used the Arduino to control the speed and movements of the robot. These exercises helped us to familiarize ourselves with the Arduino coding software, which we will find useful in the future. 

# Materials
1 Computer with Arduino 
1 Robot 
# Assembly Procedures
Part 2- Build
Steps:
1. Motors and Wheels
* Locate the two motors, black rear motor mounts, front motor mounts, bottom chassis plate, and wheels. 
* Holding the motor wires, gently snap the rear motor mount in place on the motor. Make sure the wires are centered in the gap of the motor mount, be sure that they are clear of the edges of the motor mount.
* Slide a front motor mount onto the protruding eyelet on the front of the motor. 
* Snap the motor assembly into the left 2 horizontal slots of the bottom chassis plate. Make sure that the rounded edge of the motor mount and the wires are facing toward the center of the chassis.
* Slide one wheel onto the plastic shaft of the motor. Make sure to line up the flat edges of the motor shaft with the flat edges of the wheel.
* Repeat the process for the second motor. Ensure the rounded sides of the motor mounts are facing the same way.
2. Line Follower
* Locate the two line follower boards, the line follower mount, the line follower mount plate, two red wires, two black wires, and two white wires.
* Attach the two line follower boards to the line follower mount so the rectangular pegs in the line follower mount poke through the mounting holes in the line follower boards. Make sure the sensors are facing down from the clip of the mount.
* Place the line follower mount plate on top of the line follower mount so that the center clip of the mount is poking through the center slot of the plate.
* Attach one red wire to the VCC, one black wire to the GND, and one white wire to the OUT on the line follower boards. Repeat for the other line follower board. 
* Locate the wide, rectangular slot near the front of the chassis and snap the line follower assembly in from the bottom side of the chassis. The cables should poke through the large hole in the bottom plate.
3. Chassis
* Locate the nub caster, four side struts, and top chassis plate.
* Snap the nub caster into the slot on the back of the bottom chassis plate. Make sure the nub caster is on the bottom side.
* Snap the four side struts into the diagonal slots on the four corners of the bottom chassis plate.
* Position the top chassis plate over the bottom chassis plate – but do not snap the two plates together yet. Make sure that the front sides of each plate line up.
* Route the wires and cables through the left and right oval slots in the top chassis plate. For the center line follower sensor, route this cable through the right oval slot. 
* Line up the top chassis plate on top of all the struts, and carefully snap the top chassis plate onto the side struts and motor mounts. Snap each side strut individually into place. 
5. Batteries
* Locate the AA batteries, the battery holder, and battery pack clip.
* Insert the AA batteries into the battery holder. 
* Insert the battery holder with batteries into the back cavity of the robot. Position the battery holder so that the barrel jack cable comes out on the left side of the robot.
* Insert the battery pack clip on top of the battery pack.
* Twist and position the clip so that it rests on top of the battery pack.
* Push the clip down into the vertical slots in the bottom chassis plate so it snaps in place.
* Route the barrel jack cable out of the left side of the robot and up to the mainboard. 
* Plug the barrel jack cable into the connector labeled v_in.
6. Bread Board
* Place the power supply stick on the half bread board. 
* Place the TB6612 h-bridge on the mini breadboard.
* Remove the paper from the sticky side and place the breadboards on the robot.
* Install Arduino on Robot Chassis.
* Connect the components as specified in the pictures below.

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file[1].jpeg)      
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file1[1].jpeg)      
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file2[1].jpeg)      
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file3[1].jpeg)   
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file4[1].jpeg)     
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/file5[1].jpeg)      
 
# Test Procedures
We used a black piece of tape on the floor to "steer" the robot. Ideally, the sensors on the front of the robot would sense when the robot veered off course and would send a signal to the wheel motor in order to correct the path of the robot.

# Test Results
We assembled the robot and connected the arduino to a computer that had been preprogramed to control the robot. The first time we tested it, our wheels spun two different ways. The solution for this was to switch the black and red wires of the wheel that was spinning the wrong way. The second time we tested the robot we found that the sensors were a bit too far off the ground.
# Discussion
We found that we may need to make a few modifications to the height of the sensors on the front of the robot.