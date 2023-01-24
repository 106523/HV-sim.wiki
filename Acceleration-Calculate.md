This contains the "cookbook" of how the acceleration is calculated. It honestly isn't worth thinking about, just plug in the formulas and your good to go
***
Calculate instantaneous acceleration:
1. Convert wheel torque into newtons: Divide WheelTorque by TireRadius, the number you get will be the newtons pushing the car
2. Calculate the acceleration: Divide newtons by WeightKG, the number you get will be how fast you accelerate. I honestly forgot if its in Gs or whatever.
***
Calculate speed with the acceleration applied:
1. Calculate how much speed your added given the acceleration and steptime: Multiply Acceleration with StepTime divided by 1000. (This is in KMH because the universe is a bitch)
2. Convert the KMH into MPH: Take the number you from above and multiply it by 2.23694. 
3. Calculate the speed with the MPH added: Add Speed with the number from above.
4. Stop the broken ass program from bugging the fuck out in a reverse speed condition: Take the number from above and use math.max to set the speed to 0 if the number from above is in the negatives (full of shit). Otherwise, set the speed to the number from above.