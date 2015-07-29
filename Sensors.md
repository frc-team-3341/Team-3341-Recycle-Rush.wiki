Sensors are useful for collecting information about the robots surroundings so that decisions can be made. There are many types of sensors but our team has only used a select few that we have found useful.

# Accelerometer
In the past the team has used an analog accelerometer. This needs to be connected to the analog port on the RoboRIO. The accelerometer provides acceleration data as the name implies. It can be used to track movement of the robot as acceleration can be used to find the distance traveled. There may be a specific class for the specific accelerometer depending on what it is but for a general one it is AnalogAccelerometer. AnalogAccelerometer is instantiated with its port number. The sensitivity should be set based on the accelerometer's specifications with the SetSensitivity function and a zero can be set with the SetZero function. 

# Gyroscope
The gyro can track the angle of the robot. The best use our team has had for it so far is using it to drive straight. An example of this can be seen in the ArcadeDrive command in the Recycle Rush code. The code is using PID controllers so it may be helpful to read up on feedback controllers first. A gyro just uses the Gyro class which is instantiated with its port. The gyro can be zeroed using the Reset function and GetAngle will return the angle of whatever it is attached to.

# Infrared Sensor
One method of determining distance using a sensor is ultrasonic but the team has used infrared in the past.

