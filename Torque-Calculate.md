The torque calculations are done as follows:
***
RegenTorque: Take MG1 torque and subtract 350, then divide it by MG1RPM/500. Take this and if the number you get is below 0 you set RegenTorque to 0, otherwise you set RegenTorque to the number you get by doing the calculation above.
 