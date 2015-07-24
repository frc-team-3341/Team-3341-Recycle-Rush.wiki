The first step is to install the FRC update suite that is provided by NI to get all the software necessary to have a running robot. Make sure to get the correct year’s package. In order to have a robot that can be programmed, first need the control systems need to be set up. To do this, first construct an electronics board. For the 2015 control system and onwards, the following is how everything will be wired.
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5137226)
All of the components should be mounted, preferably on a solid piece of plastic with velcro or any other form of mounting such as bolts. Spend a good amount of time on laying everything out and optimize the placement of the components so the wires are neat and manageable. Clean wiring will show other teams that we know what we’re doing!

# POWER
For the robot to run, it needs power. Power is supplied by a single 12V battery that is connected with a switch to the power distribution board. This is how the switch should be wired to the power distribution board:
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5131704)
the negative terminal of the power distribution board and the other side of the switch are connected to a battery connector 
![](http://www.crosstheroadelectronics.com/Bat_cable.JPG)

make sure to cover all exposed metal with either heat shrink or electrical tape. The wires that should be used to wire the switch should be 6 AWG with the appropriate heads that come with the kit of parts. Strip the ends of the wires and crimp the heads onto the wires so they can be connected.

# SETTING UP THE ROBORIO 
The roboRIO is the “brain” of the robot. It will be running the software that the programmers will write. Be sure to attach the fuses to the power distribution board and use 18 AWG wire to connect the power to the roboRIO
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5138511)

Also, connect the roboRIO CAN port to the power distribution board. This allows the power distribution board to share battery information with the roboRIO.
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5131718)


The next step is to image the roboRIO with the newest image. Use an ethernet cable to connect the roboRIO to a laptop with the FRC update suite installed. Power on the roboRIO by connecting a 12V battery and closing the switch. On the laptop, navigate to ``C:\Program Files (x86)\National Instruments\LabVIEW 2014\project\roboRIO Tool``
(C:\Program Files… if the (x86) one does not exist). Run the roboRIO_ImagingTool.exe and once the program finds the roboRIO, type in the team number(Option 16’s team number is 3341) and click format target and choose the latest image. Click reformat and wait until it is finished. The roboRIO is now ready to be used!

# SETTING UP THE ROUTER
The router too, needs power to run. The router only takes 5V so the voltage regulator module(VRM) needs to be wired to the power distribution board. Wire it with 18 AWG wire like this
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5131712)

Then to give power to the router, connect it to a pair of the 5V/2A slots. Take the router power wire and cut off the end that normally goes into the wall to get the positive and negative wires. The wire that has insulation with white stripes on it is the positive end and the one with writing is the negative end. Then, connect the barrel end into the router and an ethernet cable to connect the roboRIO to the router. 
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144971-wiring-the-2015-frc-control-system/show_image?image_id=5131716)

The router too needs to be configured if its brand new or has been used at the competition because the people at the competition configure the router differently. Power on the router and connect an ethernet cable between the router and a laptop. On the laptop, navigate to ``C:\Program Files (x86)\National Instruments\LabVIEW 2014\project\Bridge Configuration Utility``(C:\Program Files… if the (x86) one does not exist) and run FRC Bridge Configuration Utility.exe. Enter the team number and click “configure.” It may take a few minutes but after that it will be possibly to connect to the robot through wifi. 

# SETTING UP ECLIPSE IDE
With what exists right now, there is enough to run programs wirelessly on a barebones system. To actually write programs, Eclipse needs to installed and setup.

In order to run Eclipse, the Java JDK needs to be installed. Make sure to get Java 8(or newer) at http://www.oracle.com/technetwork/java/javase/downloads/index.html. 

Go to http://www.eclipse.org, downloads, and download 32 or 64 bit. Extract the files that you have downloaded into a folder named eclipse and then move it into program files (C: Drive)

Open up the folder and run the executable. The default workspace folder should be ok, so click ok.

In order to install the necessary plugins for eclipse to be functional with the roboRIO, navigate to help in the top toolbar, and click install new software. After doing so, click add, name it FRC plugins, and the location should be http://first.wpi.edu/FRC/roborio/release/eclipse/ . Check off all 3 boxes for the plugins and restart eclipse to have them take effect.
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/145002-installing-eclipse-c-java/show_image?image_id=4745373)


Navigate to WPI preferences after Window -> preferences in order to set your team number and select the file that you have built.

You are now ready to write and deploy code.

# SETTING UP THE DRIVER STATION
Download the FRC 2015 update suite (or more recent depending on the year), and install everything. Start up the FRC Driver Station and set the team number.
![](https://wpilib.screenstepslive.com/s/4485/m/13503/l/144976-frc-driver-station-software/show_image?image_id=5092021)

The driver station is now setup and can be used to operate the robot from the top tab.

### The images are from wpilib.screenstepslive.com, visit the website for more in-depth information
