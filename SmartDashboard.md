The new SmartDashboard is called SFX. Find sfx.jar on your system(in a folder called wpilib/tools might be in Documents or C:\Program Files). 

It is possible to send data to SmartDashboard by calling


`SmartDashboard::PutNumber("Field name", number)`


Number defaults to a floating point number. Other types of data have different functions for example PutBoolean for bools. 

It is also possible to get the value of a SmartDashboard field to use for the robot program. This value can be changed on the fly to have tune-able values. Just use the Get version of the functions such as

`SmartDashboard::GetNumber("Field name", default_value)`

This is just the basics and mostly what we have used in SmartDashboard but more info is available [here](http://wpilib.screenstepslive.com/s/4485/m/26401)
