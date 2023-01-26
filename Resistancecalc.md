The resistance calculator, located in the misc.js file, is used to calculate the rolling/aerodynamic resistance. It is calculated by:
1. Checking if the speed is above a certain threshold, if it is above, continue to 2, otherwise set the resistance to 0. This is done to prevent the car from accelerating in reverse to infinite speeds. 
2.