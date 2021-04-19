PolyVR has a script editor to create application logic, websites and shaders.
The editor looks as follows:

![image](https://user-images.githubusercontent.com/9283739/115234608-860a2c00-a119-11eb-8e08-c097ab8cde9c.png)

## Toolbar

* Add new script.
* Add new script from template library.
* Add script section to help organize your code base.
* Import a script from another PolyVR project file.
* Remove a script.
* Save the current script, will actually also compile the python code and saves the whole project.
* Execute the current script, this will also save and compile it as described above.
* Search in your scripts.
* Open the documentation with all available Python modules of PolyVR.
* Enable profiling of the scripts execution, displays execution times.
* Pause the script execution globally, click again to resume.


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