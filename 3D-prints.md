# 3D-printed parts
<img src="https://github.com/Fritze/WormObserver/blob/master/images_readme/overview_3D_prints.png" alt="Overview 3D prints" width="512"/>

***

This is an adapted version of an adapter allowing coupling of a standard Raspberry Pi camera to a standard stereoscope. (Here, we use the _Zeiss Stereo Discover V8 microscope_). However, by changing the inner diameter of the eyepiece sleeve accordingly, the design can easily adjusted to any other microscope (Here, we use 41mm inner diameter). The design is inspired by [this](https://www.thingiverse.com/thing:2007339) design, previously published on the open source thingiverse platform. 

## 3 components
* **1st sleeve** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/1stSleeve_41mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/1stSleeve_41mm.f3d)):<br/>
The part you put onto your eyepiece. Should match the outter diameter of the microscope's eyepiece.
* **2nd sleeve** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/2ndSleeve_41mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/2ndSleeve_41m.f3d)):<br/>
The part that is put onto the 1st sleeve. Should match the outter diameter of the 1st sleeve.
* **Camera Mount** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/CameraMount_41mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/CameraMount_41mm.f3d)):<br/>
Fits the RaspberryPi camera and will be glued onto the 2nd sleeve.

* **We also provide a [.gcode file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/WormObserver_41mm.gcode) that can directly used for printing all 3 components (i.e. with an Ultimaker printer)**

### You will also need
* **4x M2 screws**
* **Super Glue**

***

## Set-up

### Putting it all together
[<img src="https://github.com/Fritze/WormObserver/blob/master/images_readme/tutorial_montage.png" alt="How to put everything together." width="1024"/>](https://github.com/Fritze/WormObserver/blob/master/images_readme/tutorial_montage.png)


### Attaching the camera to the Raspberry Pi

To allow convenient alignment of the camera, it is recommended to use [the longer connection cable](https://www.adafruit.com/product/1731) when connecting the camera to the Raspberry Pi.

### Connecting the screen to the Raspberry Pi

To allow a maximum of flexibility, the Raspberry Pi can be directly coupled to a [7'' Touchscreen Display](https://www.adafruit.com/product/2718) and a (bluetooth) keyboard.
Instructions how to do this can be found [here](https://www.instructables.com/Raspberry-Pi-Touchscreen-Setup/) or [here](https://thepihut.com/blogs/raspberry-pi-tutorials/raspberry-pi-7-touch-screen-assembly-guide).
To protect the display from the potential hazardous environment of a typical benchspace, we use a 3D-printable case that is available on [thingiverse](https://www.thingiverse.com/thing:1585924).


## Cost estimation 
_(excluding the microscope)_

* **35$** - Raspberry Pi

* **30$** - Raspberry Pi Camera

* **3$** - Camera Flex Cable

* **80$** - 7'' Touchscreen Display

Total. **148$**