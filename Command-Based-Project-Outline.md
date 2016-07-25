* **[Overview](Programming-the-Robot#overview)** *
* **[Command Based Project Outline](Programming-the-Robot#command-based-project-outline)**
  * **[RobotMap](Programming-the-Robot#robotmap)**
  * **[Subsystems](Programming-the-Robot#subsystems)**
  * **[Robot](Programming-the-Robot#robot)**
  * **[Commands](Programming-the-Robot#commands)**
  * **[OI(Operator Interface)](Programming-the-Robot#oi-operator-interface)**

##Overview
This guide goes over the general structure of a Command Based robot. It discusses the purposes of each portion of the robot and how it interacts with the rest of the system.

##Command Based Project Outline
Below is a brief overview of the 5 components to the Command based model which we will be using. We’ll go over each component in more detail (and with more code examples) later.

###RobotMap
- Specify which motors, sensors, and encoders the robot uses, and in which configuration they are plugged in. 
- Defines variables so the remainder of the code can use meaningful names instead of just port numbers. 
- For example, including public static int leftMotor = 1 inside this class would allow you to reference the motor plugged into port 1 as ‘leftMotor’.

###Subsystems
- Most complicated component of the Command Based Robot
- Independent operating systems of the robot
- Different moving parts of the robot (eg. Chassis, elevator belt, pneumatic arms, etc.)
- Multiple Subsystems per program
- Extends Subsystem

###Robot
- Initializes all the subsystems for use by the commands.
- Initializing and Terminating the Autonomous and Teleoperated modes

###Commands
- The actions the robot will perform
- Calls on the subsystems necessary to complete the action
- Eg. (the command “driveForward” requires the subsystem “chassis”) 
- Multiple commands per program
- Extends Command class

###OI (Operator Interface)
- Declare and instantiate cause and effect of operator actions on the robot.

