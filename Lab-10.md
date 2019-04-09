# Lab 10 - Android Programming

# By: Jordan McKinney 
# Summary
The objective of this lab was to learn how to create apps for androids using a simple, online program. This exercise was intended to help us improve our programming skills.
# Materials
1 Computer 
1 Android cell phone( we used a real device)
# Assembly Procedures

We used the following code to get our app to sense when the cell phone had bee dropped. The app would then tell the cell phone to send a text message to another person and also notify the user that the phone had "fallen". We defined fallen to be a displacement magnitude greater than 20. 

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/Screenshot%202019-04-01%2016.19.53.png)
![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/Screenshot%202019-04-08%2020.27.46.png)

# Testing
We used the app to print the values of the x, y, and z displacements. We then had the app find and print the magnitude of these values. Using these printed values we were able to test how dropping the device would change them and based off of this we determined what value to set the magnitude to be less than. We tested several different values for this number and finally decided on 20. We also did several test runs of the notifying part of the program and found we needed a code to stop the app from sending more than one notification at a time.


# Discussion
We intended the use of this app to notify an individual if someone has fallen. Ideally the app would be installed on an older persons' cell phone and if they were to fall, the app would send a text message to another person to let them know.

*note: I do not have screenshots of the android screen, Stephen did not send them to me. 

![](https://github.com/jordanmckinney/BAE305-Sp19-Lab1/blob/master/Lab10.aia)
