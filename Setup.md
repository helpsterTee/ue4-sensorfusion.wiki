# Setup

To start off spawn the SensorFusionActor-asset into your level.
At the moment there are some settings you have to adjust before you can start.

First you should adjust the 'kinect height' variable to the actual height of the device above the floor. The best method to estimate this value is by trying out some values, until the difference between floor and feet (in the level) is acceptable. An automatic adjustment of this value and floor mapping are planned as future api features. 

## Sensor Fusion Actor - Settings

*Enable First Person*: The camera will automatically follow the vr actor in first person. This occurs in tandem with a HMD.

## Sensor Data Mapping Editor

![Open the sensor mapping editor.](https://github.com/helpsterTee/ue4-sensorfusion/blob/master/Plugins/SensorFusion/Docs/open_mapping_editor.gif)

It is possible to map new sensor or remap existing sensors via gui. This toolkit can be opened by simply selecting the an actor with an animateable mesh component and an sensor data mapping component in the level editor and clicking on "Edit Mapping" in the details panel's Sensor Fusion category.