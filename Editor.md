PolyVR has a script editor to create application logic, websites and shaders.
The editor looks as follows:

![image](https://user-images.githubusercontent.com/9283739/115234608-860a2c00-a119-11eb-8e08-c097ab8cde9c.png)

## Trigger
Scripts can be triggered by pressing the button with the gears. This is only meant for testing! 
The trigger types are: 

* on_scene_load
    * Triggers the script right after the scene loaded
* on_timeout
    * Triggers the script each X ms (max once per frame), X must be passed as parameter
    * Set parameter to 0 to trigger each frame
* on_device
    * Triggers the script when receiving a signal from a device
    * set the device to listen to
    * set the key and key state to listen to, setting the key to -1 makes the script trigger for any key.

## Arguments