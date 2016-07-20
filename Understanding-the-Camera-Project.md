##Overview
This guide walks through the [Camera](https://github.com/CMUFeiyue/Feiyue_2016/tree/master/Camera) project. It explains all the code, as well as how it could be extended if necessary.

##Subsystem Overview
There are two subsystems – the ```CameraManager``` and ```VisionProcessor```. 

The ```CameraManager``` is responsible for managing the feeds from all the cameras on the robot. This means it opens all the feeds, and gets frames when necessary. The ```CameraManager``` does not care what happens to the frame once it is grabbed, and can pass it to any number of locations.

The ```VisionProcessor``` is responsible for all the operations performed on a raw image, such as resizing, thresholding and blurring. The ```VisionProcessor``` does not care where the image it needs to process comes from, and can perform these operations on any number of images.

##Command Overview
```UpdateCam``` is the command that ties together ```CameraManager``` and ```VisionProcessor``` by taking the images returned from ```CameraManager``` and forwarding them onto the necessary functions in ```VisionProcessor```.

##RobotMap.java