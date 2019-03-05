Lab 4- Op Amps
By: Lukas Banhidy and Jordan McKinney
Summary
The goal of this lab was to use a potentiometer and OP-Amp chip to find actual voltage gain values that could be used in a comparison to theoretical values. A secondary goal was to observe the output of voltage follower as well as an integrator amplifier and a differentiator amplifier.

Materials
Materials used were a bread board, resistors and wires, a potentiometer, an 8-pin Op-Amp chip, and a DMM.

Assembly Procedures
The only assembly for this lab was building the circuit as specified by the schematic and changing out the resistors as needed for each circuit iteration.

Test Procedure
For each circuit, voltage was taken across the resistor that was going from the output voltage into the input and from the output of the potentiometer to ground on the bread board. After voltage was taken, the potentiometer was adjusted and another set of voltages was to be found. This was done repeatedly to achieve multiple results for comparison purposes.

Test Results
The results from the testing can be found in the images below:      

Discussion
1.) The performance of each amplifier circuit was on par with what was expected theoretically. The difference between the actual and theoretical gain values was in less than 1% of error. Some of this error could come from losses in the wires used. The comparison can be seen below:



2.) The limit of op amp circuits in respect to maximum closed loop gain is that the ideal closed loop gain is infinite, but no device is ever truly ideal. Another limit is the fact that small gains may be unstable in the circuit.

3.) The LM741 Op-Amp is symmetric in voltage until it reaches the frequency limit of the component. When the frequency limit is reached, the output voltage will begin to decrease until it reaches zero.

4.) The integrating and Differentiating circuits performed the mathematical operations expected. When viewing the output signal of the integrating circuit, the op-amp integrator converted the output signal into a smooth sine wave from the original square and saw tooth waves, meaning it gradually increased the fluidity of the slope. The differentiator op-amp did the exact opposite of its counterpart, making a sine wave into a saw tooth and the saw tooth into a square wave, decreasing the slope between intervals.

