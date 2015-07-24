There are two recommended robot implementations. These are the IterativeRobot and CommandBasedRobot templates. CommandBasedRobot is built on top of IterativeRobot and has become the team's favorite. 

Iterative robot operates on a loop calling a certain function over and over again, either periodically or continuously. Depending on the current state of the robot(Autonomous, Teleop, or Disabled) the corresponding function is called, TeleopPeriodic for example. When states are switched or activated, the init function is called.
Get as familiar with command based programming as possible. [Here](https://wpilib.screenstepslive.com/s/4485/m/13810/c/88685) is a set of guides that will get you started.

How command based works is that there is a Scheduler that runs everything in order. It processes input, it determines which command is currently running and runs the execute function, it handles concurrent commands, etc. Subsystems are basically code representations of parts of the robot such as the drivetrain, an arm or anything else.
