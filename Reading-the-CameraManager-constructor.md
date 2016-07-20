Within the CameraManager constructor, written like this:

∙ ∙ ∙
    public CameraManager()
∙ ∙ ∙

the logger is activated to log anything that happens with any level of severity, including the initialization of the camera, within the following lines:

∙ ∙ ∙
    log.setLevel(Level.ALL);
    log.info("Camera init”);
∙ ∙ ∙

After everything has been logged, the streamID is set as a variable so the camera opened can be differentiated from any other camera being used.

∙ ∙ ∙
    int streamID;
∙ ∙ ∙

 Then, for every time the camera is given a value, the robot tries a certain procedure, denoted here:

∙ ∙ ∙
    for(RobotMap.Camera camera : RobotMap.Camera.values()) {
			try {
				streamID = NIVision.IMAQdxOpenCamera(camera.systemName(), 
						NIVision.IMAQdxCameraControlMode.CameraControlModeController);
				camera.setStreamID(streamID);
				log.info(camera.toString() + " opened");
				
				NIVision.IMAQdxConfigureGrab(streamID);				
				NIVision.IMAQdxStartAcquisition(streamID);
				log.info(camera.toString() + " configured");
		
			}
∙ ∙ ∙

First, the camera’s name is returned and set to the StreamID, along with the camera control mode controller. Then, the opening of the camera itself is logged. Next, the robot takes the actual camera stream and begins acquiring and gathering information from the stream. The logger then logs that the camera has been configured.

However, if the camera is not given a value, an exception is thrown and the logger logs that the camera was unable to open, along with which camera it tried to open. 

∙ ∙ ∙
    catch (Exception ex) {
				log.severe("Failed to open the camera " + camera.toString());
			}
∙ ∙ ∙
