
# Table of Contents
<!-- TOC start -->
- [Introduction](#Introduction)
- [Hardware](https://github.com/RobotFormAndFunction/RFFL-wiki/wiki/ATI-Nano17#hardware)
- [Nomenclature](#Nomenclature)
- [Range and Resolution](#Range-and-resolution)
- [Software](#Software)
- [Sample Setup](#Sample-Setup)

<!-- [Caution](#Caution) Commented out -->

<!-- TOC end -->

# Introduction

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/first_pic1.jpeg" width="200" />

_Figure 1.1: ATI Nano17 force sensor_


Nano17 is a multi-axis Force/Torque sensor that measures all six components of force and torque, namely Fx, Fy, Fz, Tx, Ty, and Tz.
The ATI Nano17 force sensor can be used for small-scale force measurement as long as the measured force remains within the maximum limit, as shown in the table below. The transducer's operating principle is based on Newton's third law, which measures the reaction forces and torques applied to it in both tension and compression. 


## Hardware

-> Figure: showing all the hardware <-

The transducer (which converts force and torque into signals) is connected to the power supply box, which in turn is connected to the data acquisition system (DAQ). The DAQ converts the signal obtained from the transducer into a readable form, such as Newtons. The USB cable from the DAQ is connected to the computer. ATI provides its own software for F/T sensors, available for download from its website or from the lab's Box folder. Ensure NI Max is installed on your system prior to connecting the force sensor. 

## Nomenclature

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/Upload_Tool_and_Mount_side.png" width="600" />

_Figure 3.1: Nano17 E Transducer._

The transducer has a cylindrical body with two flat surfaces: the bottom face is the _mount side_, and the top face is the _tool side_.

- The Mount side is fixed to a datum (As shown in Figure 3.1, the transducer is mounted to a 3D printed fixture, which could be mounted to the optical table), rigidly ensuring a fixed base, whereas the tool side is attached to the quantity of interest (e.g., a spring, fixture, etc.).
- Nano17 has manufactured bolt patterns both on the tool side and the mount side. Refer to the "ATI Nano17 Drawings.pdf" on the box for the Pitch Circle Diameter (PCD) and bolt dimensions needed to design the fixture. 
- The longitudinal axis represents the z-direction and measures the forces applied along +/- z-axis. Two orthogonal lines with respect to the z-axis represent the x and y axes as shown in Figure 3.1. An etching can be found on the cylindrical surface marking x and y direction for the convenience of positioning the sensor. 


> [!Note]
> [Click here](https://www.ati-ia.com/products/ft/ft_models.aspx?id=Nano17) to redirect to the official website for specification drawing and CAD model

## Range and resolution:

| **SI-25-0.25** 	| **Range** 	| **Resolution** 	|
|----------------	|-----------	|----------------	|
| **Fx, Fy**     	| 25 N      	| 1/160 N        	|
| **Fz**         	| 35 N      	| 1/160 N        	|
| **Tx,Ty,Tz**   	| 250 Nmm   	| 1/32 Nmm       	|

_Table 4.1: Range and resolution for F/T Sensor nano17 SI-25-0.25_

## Software
> [!Note]
> If using a personal computer, install "ATIDAQFT.Net", the installer is also available in the Box folder, or you can [download](https://www.ati-ia.com/Library/download.aspx) the software from the official website

The lab computer has the software install search for "ATIDAQFT.Net" and open the application. The startup application should look like the window shown in Figure 5.1. 


***

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_1.jpg" width="400" />

_Figure 5.1: ATIDAQFT.Net application start-up page._

- Click on ```File``` from the menu bar, go to ```Load Calibration```, this should open a browser window where you will have to load the calibration file (which is available in the Box folder) 
- When connected, you should be able to see values in the box in front of Fx, Fy, Fz, Tx, Ty, and Tz.
- ```Bias``` and ```Unbias``` buttons could be used to reset the values to zero. Bias the readings at the start of recording data.


***

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_2.jpg" width="600" />


_Figure 5.2: ATIDAQFT Options._

- Click on ```Options``` from the menu bar, which will open a drop-down menu.
  - Select ```F/T Sensor Options``` to open ```Calibration Options``` window where you can select the desired unit of measurement, such as Newton, kilo-Newton, grams, etc
  - Select ```DAQ Device Options``` to open ```DAQ Hardware Options``` window. 
    - Make sure your ```Device Name``` matches the name from NI MAX. By default, the system should be named "Dev1", "Dev2", and so on, in the order of the previously connected NI devices. 
    - Type a required ```Sample Rate``` and ```Averaging Level```. A sample rate of 100 and an averaging level of 10 would record 100 data points per second across all six axes, with each recorded point computed as a running average of 10 values.

***

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_3.jpg" width="600" />

_Figure 5.3: ATIDAQFT Tools._

- Click on ```Tools``` from the menu bar, which will open a drop-down menu.
  - Select ``` Data Collection``` from the drop-down menu to open the data collection window. Click on the ellipses and navigate to the folder to save your recorded data and assign a name. All the results are exported to a ```.csv``` file by default. Click on ```Start``` to start recording. _Ensure that each experiment is saved as a separate file with a new filename. If a new filename is not assigned, the new recorded value will be overwritten in the previous file, and previous recorded data WILL BE LOST._ 
  - Select ``` Calibration Info``` from the drop-down menu, which will open a window displaying the calibration matrix.

## Sample Setup

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/Upload_Example_Setup.png" width="800" />

_Figure 6.1: Sample Setup_

- Figure 6.1 represents an example of an experimental setup designed to measure the uniaxial force of a polymer.
- The mount side of the sensor is bolted to a 3D printed fixture, which is bolted to the optical table, whereas the top side is bolted to an acrylic mounting plate used to clamp the sample to be measured.
- Panel A shows a isotmetric view, whereas panel B shows a side view of the setup. The sample is aligned along the positive x-axis, and the force is measured along the x-axis during extension. 



***

> [!Caution]
> - Ensure the maximum force exerted by the system falls under the limit of the force sensor, i.e., 25 N in x and y direction, and 35 N in z-direction.
> - Always connect the force sensor to the computer before fastening the bolts between the transducer and the fixture, and make sure you are monitoring the reading so as not to damage the transducer while securing the bolts
> - The fixture should be symmetric about the centerline passing through the force sensor. Asymmetric loading results in higher forces than the applied force. 
> - ```Bias``` and reset the force and torque values to zero at the start of the experiment.
> - Ensure that the ```Device Name``` under ```Options``` > ```F/T Sensor Options``` of ATIDAQFT application matches the Device name in NI Max Application.
> -  Ensure to assign a new filename in ```Tools``` > ```Data Collection``` > ```Filename``` before each experiment. If a new file name is not assigned before each recording, ATIDAFT will overwrite the previous file's data. 
