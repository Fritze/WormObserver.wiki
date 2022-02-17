# 3D-printed parts
<img src="https://github.com/Fritze/WormObserver/blob/master/images_readme/overview_3D_prints.png" alt="Overview 3D prints" width="512"/>

***

This is an adapted version of an adapter allowing coupling of a standard Raspberry Pi camera to a Zeiss Stereo Discover V8 microscope. However, by changing the inner diameter of the eyepiece sleeve accordingly, the design can easily adjusted to any other microscope. The design is inspired by [this](https://www.thingiverse.com/thing:2007339) design, previously published on the open source thingiverse platform. The Raspberry Pi camera can be either glued directly to the printed holder or fixed with screws through the dedicated holes on the camera chip.


## 3 components
* **1st sleeve** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/1stSleeve_46mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/1stSleeve_46mm.f3d)):<br/>
The part you put onto your eyepiece. Should match the outter diameter of the microscope's eyepiece.
* **2nd sleeve** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/2ndSleeve_46mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/2ndSleeve_46mm.f3d)):<br/>
The part that is put onto the 1st sleeve. Should match the outter diameter of the 1st sleeve.
* **Camera Mount** ([.STL file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/CameraMount_46mm.stl) | [Fusion360 file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/CameraMount_46mm.f3d)):<br/>
Fits the RaspberryPi camera and will be glued onto the 2nd sleeve.

* **We also provide a [.gcode file](https://github.com/Fritze/WormObserver/blob/master/3D_prints/WormObserver_complete_ultimaker.gcode) that can directly used for printing all 3 components (i.e. with an Ultimaker printer)**

### You will also need
* **4x M2 screws**
* **Super Glue**

***

## Set-up

### Attaching the camera to the Raspberry Pi

To allow convenient alignment of the camera with respect to the focal plane of the objective, it is recommended to use the longer connection cable when connecting the camera to the Raspberry Pi.


### Aligning the camera

It is recommended to align the camera via the live preview mode directly within the Raspberry Pi GUI. To allow a maximum of flexibility, the Raspberry Pi can be directly coupled to a 7'' Touchscreen Display and a keyboard. To protect the display from the potential hazardous environment of a typical benchspace a custom 3D-printable case is available on [thingiverse](https://www.thingiverse.com/thing:1585924).


## Cost estimation 
### _(excluding the microscope)_

35$ - Raspberry Pi

30$ - Raspberry Pi Camera

3$ - Camera Flex Cable

80$ - 7'' Touchscreen Display

Total. 148$