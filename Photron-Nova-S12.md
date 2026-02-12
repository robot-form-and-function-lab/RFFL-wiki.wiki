# Table of Contents
<!-- TOC start -->

- [Introduction](#Introduction)
- [Hardware](#Hardware)
- [Specification](#Specification)
- [Tripod](#Tripod)
- [Software](#Software)
- [Sample Setup](#Sample-Setup)

<!-- TOC end -->

# Introduction


_Figure 1.1: High Speed Camera_

Photron FASTCAM NovaS12 is a high-speed camera capable of recording up to 12,800 frames per second (fps) at a full frame resolution of 1024x1024 pixels. The maximum allowable frame rate is 1,000,000; however, frame resolution drops above 12,800 fps. The camera body contains an IC that can record uncompressed high-speed images. The camera is equipped with a video output terminal to display video/images on a video monitor; a Gigabit Ethernet port, connected to a computer for camera control and image/video export; and an input/output terminal that supports external synchronization signals, trigger signals, and IRIG time code. The terminals mentioned above are shown in Figure 1.2.

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/Camera%20ports.jpg" width="600" />


# Hardware

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/Hardware.jpg" width="600" />

_Figure: 2.1: Hardware_

Figure 2.1 illustrates the minimum connection required to use the camera. The power chord connected to the power adapter is plugged into the `DC IN` port, and one end of the LAN (Gigabit Ethernet) cable is plugged into the `Gigabit Ethernet` port of the camera, and the other end is connected to the computer. Ensure the `PFV4` software is installed on your computer to control the camera. 

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/connecting%20a%20video%20monitor.png" width="600" />

_Figure 2.2: Connecting a video monitor_

Figure 2.2 illustrates an `HD-SDI` port that can be used to connect to an external monitor using a BNC cable for high definition serial digital output. This connection is optional, and it can be used to externally monitor the recording. 

>[!Note]
> Please refer to the `Hardware Manual` available in the Box folder for additional information. 

# Specification

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/Specification.jpg" width="600" />

_Figure 3.1: Camera Specification_

# Tripod


# Software
<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/PFV%20title%20screen.png" width="600" />

_Figure 5.1: PFV title screen_

PFV is software used to control Photron FASTCAM high-speed cameras from a PC. If using on a personal computer, ensure you install `PFV4` or the latest version of the software. Alternatively, the lab computer is equipped with the software.

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/PFV_cycle.png" width="600" />

_Figure 5.2: PFV cycle_


<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_frame_rate_shutter_resolution_trigger.gif" width="800" />

_Figure 5.3: Function Panel_


<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_example_trigger_end.gif" width="800" />
_Figure 5.4: Example record with end trigger_


# Sample Setup



> [!Note]
> Note 1:
> Note 2:


> [!Caution]
> - The minimum required connections to use the HSC are the power cable plugged into the `DC-IN` port, and the LAN cable in the `Gigabit Ethernet` port.
> - 