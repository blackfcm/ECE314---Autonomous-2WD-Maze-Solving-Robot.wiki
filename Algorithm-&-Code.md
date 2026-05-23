### Pledge Algorithm
The Pledge Algorithm was used to help the robot navigate around obstacles while still maintaining an overall heading toward the goal. The robot continuously checked:

* Obstacles in front of the robot
* Openings on the right side
* Current heading and turning direction

Using this information, the robot could decide whether to:

* Continue moving straight
* Turn left to avoid an obstacle
* Turn right when detecting an opening
* Exit loops and continue toward the goal

### PID Control
To improve straight driving, we implemented a PID controller using encoder feedback from both motors. The PID controller continuously corrected motor speed differences to keep the robot moving straight.

The PID controller helped reduce:

* Motor imbalance
* Drifting
* Inconsistent straight-line movement

### Important Functions
Some important functions in our code included:

* moveForward()
* turnLeft()
* turnRight()
* readSensors()
* PIDControl()
* pledgeDecisionLogic()

