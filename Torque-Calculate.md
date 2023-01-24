The torque calculations are done as follows:
***
RegenTorque: Take MG1 torque and subtract 350, then divide it by MG1RPM/500. Take this and if the number you get is below 0 you set RegenTorque to 0, otherwise you set RegenTorque to the number you get by doing the calculation above.
***
MG1Torque: 
* MG1RPM: multiply Speed by 130. (This is a pile of shit and needs to be redone but it might be somewhat accurate) 
* MG1TorqueLimit: This is done by multiply 9.5448 with EngineGeneration plus BatteryMaxPowerDraw, then you divide the product by MG1RPM. If the result is 314 or greater, MG1TorqueLimit will be set to 314, otherwise you set MG1TorqueLimit to the result of the calculations above. This needs to be done because the car could literally output unlimited fucking torque when you start out due to the universe being a bitch, and me being too lazy to implement ANY form of motor efficiency calculations (Electric motors are absolute SHIT at converting electricity to useable power at low speeds).
* MG1Torque: Multiply 9.5488 with 134972, take this number and divide it by MG1RPM. If the number you get is smaller than 314, set MG1Torque to the number you just got, otherwise set MG1Torque to 314. The other thing is some bullshit that just calculates a simple curve that as far as I remember is only used for the accelerator pedal to torque demand.



***

WheelTorque: This calculation is an amazingly efficiently lazy way of getting a lot of shit done; it is also a fucking hack that can behave unpredictably given unexpected values (negative speeds cause the car to do random shit like accelerating to the speed of light). This function basically implements the braking, propulsion force, and resistance all into the wheels. The resistance thing is a real fucking hack as for example the aerodynamic resistance is all implemented at the WHEELS (Probably the most efficient way to do it given the cluster fuck that would be having another instant acceleration calculator. How it works:
1. Calculate the total torque the propulsion unit is generating before gear reduction (this vairable will be called TO BE DETERMINED), add MG1TorqueOutput to EngineTorqueOutput to get this variable.
2. Calculate the torque at the wheels, (CountershaftTorque + FrictionBrakeDemand * -1) * (FinalDrive * Countershaft)- Resistance