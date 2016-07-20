##Overview
This guide walks through the [Camera](https://github.com/CMUFeiyue/Feiyue_2016/tree/master/Camera) project. It explains all the code, as well as how it could be extended if necessary.

##Subsystem Overview
There are two subsystems – the ```CameraManager``` and ```VisionProcessor```. 

The ```CameraManager``` is responsible for managing the feeds from all the cameras on the robot. This means it opens all the feeds, and gets frames when necessary. The ```CameraManager``` does not care what happens to the frame once it is grabbed, and can pass it to any number of locations.

The ```VisionProcessor``` is responsible for all the operations performed on a raw image, such as resizing, thresholding and blurring. The ```VisionProcessor``` does not care where the image it needs to process comes from, and can perform these operations on any number of images.

##Command Overview
```UpdateCam``` is the command that ties together ```CameraManager``` and ```VisionProcessor``` by taking the images returned from ```CameraManager``` and forwarding them onto the necessary functions in ```VisionProcessor```.

##RobotMap.java
```java

	public enum Camera {
		//Enum: camera nickname, Value: roboRIO provided camera ID (or system name)
		//For example, MY_CAMERA("cam0");
		MY_CAMERA("cam0");
		
		public static final int INVALID_CAM = -1;
		protected final String systemName;
		protected int streamDescriptor;
		
    	Camera(String systemName) {	
    		this.systemName = systemName;
    		this.streamDescriptor = INVALID_CAM;
    	}
    	
    	public String systemName()	{
    		return systemName;	
    	}
    	
    	public void setStreamID(int streamNum) {
    		this.streamDescriptor = streamNum;
    	}
    	
    	public int getStreamID() {
    		return streamDescriptor;
    	}
	}
```
RobotMap contains only the enum Camera.

##CameraManager

##VisionProcessor
The ```VisionProcessor``` runs a variety of NIVision functions on a given images, and returns the results. You can find the API for all the functions [here](TODO: fix this link).

###CameraType Enum
```java
  public enum CameraType {
		AXIS_M10011 (49.4), 
		AXIS_M1013 (64), 
		AXIS_206 (51.7), 
		HD3000_SQR (52), 
		HD3000_640X480 (60);
    	
    	//View angle of camera, changes depending on camera used.
    	protected final double viewAngle;
    	CameraType(double viewAngle) {	this.viewAngle = viewAngle;		}
    	private double viewAngle()	{	return viewAngle;	}
	}
```
The ```CameraType``` enum allows for quickly switching between models of cameras, without editing a lot of code. If any camera-specific attributes are found, they can be added as another field of the enum. For example, when calculating the real-world distance to an object in an image, the focal length of the camera is required. This will probably be different for each camera. Adding a ```protected final double focalLength``` field to the enum would let you keep track of all the values. More importantly, you can then reference ```CameraType.AXIS_M10011.focalLength``` instead of leaving "magic" numbers in your code. Enums work very similar to classes, and you can modify the new fields scope or add methods to interact with them. For example you could add a ```public double getFocalLength()``` function to allow outside classes use of the ```focalLength``` field.

###Target Class
```Target``` is a helper class that stores attributes of objects of interest.
```java
int id;
		String targetName;
		double minPercentArea;
		double minScore;
		NIVision.Range hueRange, satRange, valRange;
```
Each target contains an ```id``` that is unique to it, and a ```targetName``` that makes sense to users. The ids are determined by the program by keeping a counter of all targets created and assigning the current number to a new target. This value should not be set anywhere other than the constructor. The ```minPercentArea``` dictates what percentage of the image area a particle must take up in order to qualify to be the target. If the target is large or you only want to recognize it when you are close by, set the value higher and it will ignore all particles that are "too small". A value of 0.5 means that a particle must take up at least half the image to be the target. The ```minScore``` addresses how close a match the found particle must be to be considered. The ```hueRange```, ```satRange```, and ```valRange``` fields store the pixel values that count as part of the target. If you're looking for something green, the ```hueRange``` might be around 100-140, since the hue for pure green is 120. A dull green would have a value closer to 50, whereas a bright green would be 100. These values must be determined experimentally to properly discern pixels of the target.

```java
public Target(String targetName, double minPercentArea, double minScore, 
							int hueMin, int hueMax, int satMin, int satMax, int valMin, int valMax) {
```
The constructor simply takes in all the relevant values and stores them in the proper fields. It creates a ```hueRange``` of ```hueMin - hueMax``` and so on.

```java
public Target() {
			this("Default", 0.5, 0.5, 0, 255, 0, 255, 0, 255);
		}
```
There is also a default constructor for calibration purposes.

```java
public String getDescriptor() {
			return (this.id + ". " + this.targetName + " ");
		}
```
The descriptor of a target is the combination of it's unique ID and the more descriptive name.

```java
public boolean equals(Target other) {
			return this.getDescriptor().equals(other.getDescriptor());
		}
```
Equality is determined by descriptors and no targets are the same unless their ids are the same.

