## setSpeed(int motorSet, int Speed)

### Motor Sets
1: **L1 L2 L3 L4**

Motor Set 1 contains the motors on the left of our robot. These are named by their distance to the front, so L1 is the frontmost motor on the left and L4 is the rearmost motor.

2: **R1 R2 R3 R4**

While motor set 1 contained the motors on the left, motor set 2 contains the group on the right. Just like motor set 1, R1 is the frontmost, and R4 is the rearmost motor.

3: **F1 F2**

Motor set 3 contains our flywheel motors.
### Speed
The speed values setSpeed() expects are between -127 and 127. These should be integer values, as the function will not accept any other datatype. You should cast doubles or floats before passing them along.
## getSpeed(int motorSet)
This method will fetch values from tracking variables. These variables are set to the speeds given upon setSpeed() calls. 
***
For instance, setSpeed(1, 127) will set the tracker for motor set 1 to 127. 127 would be returned if getSpeed(1) was called.
## getVelocity(int motorSet)
This will return a float from the average velocity over the specified motor set. 
***
For instance, if L1 has a velocity of 11 (L2 = 12, L3 = 11, L4 = 12) the output of getVelocity(1) will be 11.5.
## getFastVelocity(int motorSet)
This will return a float from the first motor in the specified motor set. 
***
For instance, if L1 has a velocity of 11 (L2 = 12, L3 = 11, L4 = 12) the output of getFastVelocity(1) will be 11. All values except for L1's velocity of 11 are disregarded. This code should be used if the robot begins to run slowly and will be less accurate than getVelocity().