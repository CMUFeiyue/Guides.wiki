First, the logger logs that it will log the activity in the RobotMap. Then, within the constructor, the logger is informed to log all levels of events. 

```
public final static Logger log = Logger.getLogger(RobotMap.class.getName());
	
	public RobotMap() {
		log.setLevel(Level.ALL);
	}
```

Next, the camera is set to cam0, which is how the roborio will view the camera. However, within the code, we can call cam0 by the name Camera.

```
public enum Camera {
	MY_CAMERA(“cam0");
```

Following that, an invalid camera is given the value -1, and the string systemName and int streamDescriptor are declared.

```
public static final int INVALID_CAM = -1;
		protected final String systemName;
		protected int streamDescriptor;
```

Then, the camera is set as systemName, and the descriptor is set as INVALID_CAM.

```
Camera(String systemName) {	
    		this.systemName = systemName;
    		this.streamDescriptor = INVALID_CAM;
    	}
```

Next, systemName is returned. 

```
	public String systemName()	{
    		return systemName;	
    	}
```

Finally, streamDescriptor is set to streamNum, and then it is returned. 

```
public void setStreamID(int streamNum) {
    		this.streamDescriptor = streamNum;
    	}
    	
    	public int getStreamID() {
    		return streamDescriptor;
    	}
```