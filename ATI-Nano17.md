
# Table of Contents
<!-- TOC start -->
- [Introduction](#Introduction)
- [Hardware](https://github.com/RobotFormAndFunction/RFFL-wiki/wiki/ATI-Nano17#hardware)
- [Nomenclature](#Nomenclature)
- [Range and Resolution](#Range-and-resolution)
- [Software](#Software)
- [Working](#Working)

<!-- [Caution](#Caution) Commented out -->

<!-- TOC end -->

# Introduction

-> Intro Figure <-

Nano17 is a multi-axis Force/Torque sensor that measures all six components of force and torque, namely Fx, Fy, Fz, Tx, Ty, and Tz.
The ATI Nano17 force sensor can be used for small-scale force measurement as long as the measured force remains within the maximum limit, as shown in the table below. The transducer's operating principle is based on Newton's third law, which measures the reaction forces and torques applied to it in both tension and compression. 


## Hardware

-> Figure: showing all the hardware <-

The transducer (which converts force and torque into signals) is connected to the power supply box, which in turn is connected to the data acquisition system (DAQ). The DAQ converts the signal obtained from the transducer into a readable form, such as Newtons. The USB cable from the DAQ is connected to the computer. ATI provides its own software for F/T sensors, available for download from its website or from the lab's Box folder. Ensure NI Max is installed on your system prior to connecting the force sensor. 

## Nomenclature
-> Figure: depicting the tool side and mount side <-

The transducer has a cylindrical body with two flat surfaces: the bottom face is the _mount side_, and the top face is the _tool side_.

- The Mount side is fixed to a datum, rigidly ensuring a fixed base, whereas the tool side is attached to the quantity of interest (e.g., a spring, fixture, etc.).
- Nano17 has manufactured bolt patterns both on the tool side and the mount side. Refer to the "ATI Nano17 Drawings.pdf" on the box for the Pitch Circle Diameter (PCD) and bolt dimensions needed to design the fixture. 

-> Figure: Specification drawing <-

> [!Note]
> [Click here](https://www.ati-ia.com/products/ft/ft_models.aspx?id=Nano17) to redirect to the official website for specification drawing and CAD model

## Range and resolution:

| **SI-25-0.25** 	| **Range** 	| **Resolution** 	|
|----------------	|-----------	|----------------	|
| **Fx, Fy**     	| 25 N      	| 1/160 N        	|
| **Fz**         	| 35 N      	| 1/160 N        	|
| **Tx,Ty,Tz**   	| 250 Nmm   	| 1/32 Nmm       	|

_Table: Range and resolution for F/T Sensor nano17 SI-25-0.25_

## Software
> [!Note]
> If using a personal computer, install "ATIDAQFT.Net", the installer is also available in the Box folder, or you can [download](https://www.ati-ia.com/Library/download.aspx) the software from the official website

The lab computer has the software install search for "ATIDAQFT.Net" and open the application. The startup application should look like the window shown in Figure 5.1. 


<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_1.jpg" width="400" />

_Figure 5.1: ATIDAQFT.Net application start-up page._

- describe img1


<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_2.jpg" width="400" />

_Figure 5.2: ATIDAQFT Options._

- describe img2

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(Force%20Sensor)/ATIDAQ%20Software_3.jpg" width="400" />

_Figure 5.3: ATIDAQFT Tools._

- describe img3

## Working



> [!Caution]
> - Ensure the maximum force exerted by the system falls under the limit of the force sensor, i.e., 25 N in x and y direction, and 35 N in z-direction.
>
> - Always connect the force sensor to the computer before fastening the bolts between the transducer and the fixture, and make sure you are monitoring the reading so as not to damage the transducer while securing the bolts
> - The fixture should be symmetric about the centerline passing through the force sensor. Asymmetric loading results in higher forces than the applied force. 


