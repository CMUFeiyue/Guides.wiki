The UpdateCam file is a command that repetitively updates the feed from the camera, giving a live video feed. 
First, the logger is activated to begin logging information about what the camera does. It logs that it is logging the UpdateCam command. 

```
public final static Logger log = Logger.getLogger(UpdateCam.class.getName());
```

Then, the constructor sets the requirements for the command, so it knows what subsystems will need to be used in order for the command to be executed. This command requires the use of the CameraManager subsystem, as well as the VisionProcessor subsystem.

```
 public UpdateCam() {
    	requires(Robot.camera);
    	requires(Robot.vision);
    }
```

Next, the command is initialized. This allows the command to actually begin functioning and leads it to the next step, which tells it to execute.

```
protected void initialize() {
    }
```

When the command begins to execute, it logs the camera and then grabs the first image. 

```
 protected void execute() {
     	log.info("Grabbing image");
    	Image img = Robot.camera.getImage(RobotMap.Camera.MY_CAMERA);
```


It then creates a condition, saying that as long as the image grabbed is not null, the logger should log that it’s processing an image and then display that image. 

```
if(img != null) {
    		log.info("Processing image");
    		Image toDisplay = Robot.vision.findTest(img);
    		CameraServer.getInstance().setImage(toDisplay);
    	}
```

However, if the image grabbed is null, the logger logs that no image was grabbed at the warning level.

```
else {
    		log.warning("No image was grabbed");
    	}
```

Then, since the command repeats, isFinished() returns a false state, and end() and interrupted() return nothing since they are void. 

```
 protected boolean isFinished() {
        return false;
    }

    protected void end() {
    }

    protected void interrupted() {
    }
```