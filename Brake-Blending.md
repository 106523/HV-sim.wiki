The brake blending system implemented here is very similar to that used in the Honda clarity. The basic way the brake splitting is done is as follows:
1. If a vehicle stability/control function such as ABS is in use, only use friction brakes for maximum control for each wheel, otherwise go to 2.
2. Is the battery able to accept charge? If no, only use friction brakes, otherwise continue to 3
3. Is the brake demand below or equal to the maximum amount of regenerative torque available? If yes, request the motor to regenerate a torque equal to the brake demand, otherwise continue to 4.
4. Set the friction brake demand to the brake demand - max regen torque