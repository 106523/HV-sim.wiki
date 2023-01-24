This contains the "cookbook" of how the acceleration is calculated. It honestly isn't worth thinking about, just plug in the formulas and your good to go
***
Calculate instantaneous acceleration:
1. Convert wheel torque into newtons: Divide WheelTorque by TireRadius, the number you get will be the newtons pushing the car
2. Calculate the acceleration: Divide newtons by WeightKG, the number you get will be how fast you accelerate. I honestly forgot if its in Gs or whatever.
***
Calculate speed with the acceleration applied:
1. Calculate how much speed your added given the acceleration and steptime: Multiply Acceleration with StepTime divided by 1000. (This is in KMH because the universe is a bitch)