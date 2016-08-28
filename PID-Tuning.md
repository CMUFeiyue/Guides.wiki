##Overview
This guide walks through the use of PID tuning for beginners. It covers general concepts of PID control, as well how to write custom subsystems to allow for easy tuning. There are two projects outlined, both of which can be found in the [Feiyue_2016](https://github.com/CMUFeiyue/Feiyue_2016) repository. [PIDGearBox](https://github.com/CMUFeiyue/Feiyue_2016/tree/master/PIDGearBox) is an example subsystem integrating PID control, and [PIDTuner](https://github.com/CMUFeiyue/Feiyue_2016/tree/master/PIDTuner) allows for the graphing of responses.

##Background
PID control can be used to maintain consistency and predictability of motor movements. This is especially useful during autonomous mode when there is no driver to correct for drifting in the drive train. There are many resources available to gain a better understanding of PID loops and their purpose. The following youtube videos do a great job of explaining both the theoretical and mathematical sides of PID control.
- [Controlling Self Driving Cars](https://www.youtube.com/watch?v=4Y7zG48uHRo): practical example of a PID loop and its use in self-driving cars.
- [PID Control - A brief introduction](https://www.youtube.com/watch?v=UR0hOmjaHp0): a more detailed description of all the terms and their mathematical meanings.
- [Understanding PID Loops](https://www.youtube.com/watch?v=l03SioQ9ySg): a good demo and intuitive discussion of the purpose of each term.
- [East Bay Guide to PID Loops, Part 2: The math and the coding](https://www.youtube.com/watch?v=sDd4VOpOnnA): a more in-depth explanation of the math behind the error calculations, as well as example code for implementation.

##Dependencies
There are a few external libraries that are necessary for these projects. Before moving forward, download [JFreeChart](http://www.jfree.org/jfreechart/download.html) and a jar of the [NetworkTables-desktop](http://first.wpi.edu/FRC/roborio/maven/release/edu/wpi/first/wpilib/networktables/java/NetworkTables/3.0.0-SNAPSHOT/NetworkTables-3.0.0-20160211.210246-4-desktop.jar). At the time of writing, the links were to the most recent versions of both libraries, however it may be necessary to explore the [full page of libraries] (http://first.wpi.edu/FRC/roborio/maven/release/edu/wpi/first/wpilib/networktables/java/NetworkTables/3.0.0-SNAPSHOT/) or the [Maven Artifacts screensteps article](https://wpilib.screenstepslive.com/s/4485/m/wpilib_source/l/480976-maven-artifacts) for more up-to-date resources. Any version of the NetworkTables-desktop jar should be sufficient.

Make sure to update the build path of the PID Tuning project before continuing.

##PIDGearBox
###RobotMap.java
###Subsystems
####PIDGearBox
####TunablePIDSubsystem.java
###Robot.java
###Commands
###IO.java

##PIDTuner
