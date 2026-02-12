# Table of Contents
<!-- TOC start -->

- [Introduction](#Introduction)
- [Hardware](#Hardware)
- [Specification](#Specification)
- [Tripod](#Tripod)
- [Software](#Software)
  - [Trigger Mode](#Trigger-Mode)
  - [PFV Cycle Overview](#PFV-Cycle-Overview)
- [Sample Setup](#Sample-Setup)

<!-- TOC end -->

# Introduction

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/HSC_intro_pic.PNG" width="300" />

_Figure 1.1: Photron Nova S12 High Speed Camera_

Photron FASTCAM NovaS12 is a high-speed camera capable of recording up to 12,800 frames per second (fps) at a full frame resolution of 1024x1024 pixels. The maximum allowable frame rate is 1,000,000; however, frame resolution drops above 12,800 fps. The camera body contains an IC that can record uncompressed high-speed images. The camera is equipped with a video output terminal to display video/images on a video monitor; a Gigabit Ethernet port, connected to a computer for camera control and image/video export; and an input/output terminal that supports external synchronization signals, trigger signals, and IRIG time code. The terminals mentioned above are shown in Figure 1.2.

<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/Camera%20ports.jpg" width="600" />

_Figure 1.2: Camera ports_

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

## Tripod angle adjustment
<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_tripod%20angle.gif" width="400" />

> - Tripod has three knobs to adjust the angle around the longitudinal, transverse, or vertical axis.
> - Rotating knobs offer a fine change when rotated at the end, or a drastic change when the whole knob is rotated.
> - When observed from the top, you should see a water bubble level in the top head to align with the horizontal surface.

## Camera mount
<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_camera_mount.gif" width="400" />
 
>- Align the mount at the bottom of the camera with the one on top of the tripod, as shown in the GIF above, then press down. You should hear a "click" as the lever lock engages, securing the camera to the tripod.
> - To remove the camera from the tripod, hold the camera with one hand and pull the lever down while pressing the button (silver colored). The mount should disengage itself. 

## Lens mount
<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_LensMountcompressed.gif" width="400" />

> - Align the white line marked near the aperture ring with the "Red Dot" marked on the camera, and rotate the lens upward so that the white line is aligned with the "White Dot" marked on the camera.
> - To remove the lens, hold it in one hand and press the button below the "Red Dot." Twist the lens so that the white line traverses from the "White Dot" to the "Red Dot," and the lens should be disengaged at this point.

# Software

PFV is software that controls Photron FASTCAM high-speed cameras from a PC. If using on a personal computer, ensure you install `PFV4` or the latest version of the software. Alternatively, the lab computer is equipped with the software.

> <img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/PFV%20title%20screen.png" width="600" />
>
>_Figure 5.1: PFV title screen_
> Once you open the `PFV4`, you should see a title screen as shown in Figure 5.1 (this particular screen represents the `MEMORY` interface).
> - The `LIVE` button in the title bar (on top) will display the primary controls for adjusting frame rate and resolution (as shown in the snippet titled `LIVE` on the right side of the image), and for capturing video (which is at the bottom, as shown in Figure 5.2). 
> - The `MEMORY` button in the title bar will display controls to trim the desired frames from undesirable ones (as shown in the `Playback Bar`). Once you have trimmed the frames, click `Save` in the bottom-right corner to export the video or individual frames. 
> 


> <img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_frame_rate_shutter_resolution_trigger.gif" width="800" />
>
>_Figure 5.2: (GIF) Function Panel - `LIVE` Interface_
> - Figure 5.2 displays the `LIVE` interface of the `PFV4`.
> - The function panels shown on the right side of Figure 5.2 provide the controls for `Frame rate`, `Shutter speed`, `Resolution`, `Lens control`, `Trigger model`, etc
> - Once the desired frame rate is selected, press the `Record` button. 




><img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/gif_example_trigger_end.gif" width="800" />
>
>_Figure 5.3: (GIF) Example record with end trigger_
Once the `Record` button is pressed, it will change to `Ready`. Press `Ready` to capture frames.
> - Figure 5.3 illustrates an example of recording a video at 5000 fps with an `End` Trigger mode.
> - Trigger mode selection is very important and should be chosen on a case-by-case basis. For example 'Start' trigger mode is the simplest, where the frames will be captured as soon as you hit Record-Ready. As soon as the user presses 'Ready', the camera will start recording the frames.
> - However, the `End` trigger stores frames recorded before the user presses 'Ready'. For instance, notice in Figure 5.3, as soon as the user hit `Record` button, a bar on top-left corner goes green that means camera is capturing all the motion within its field of vision and as soon as the user hits `Ready` it will store the alst 2 sec of frames (the duration of recording will change depending upon the `Frame rate`).
> - Once the desired frames are selected, hit `Save` (as shown in Figure 5.1) to open a dialogue box displaying export options.

## Trigger Mode

### Start mode
><img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/mode_start.png" width="600" />
>
> - Recording starts at the trigger input time (i.e., when the user presses `Record` &rarr; `Ready`), which is preferred when the event start time is known in advance.
> - Recording will continue until the maximum camera memory is reached.


### Center mode
> <img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/mode_center.png" width="600" />
>
> - Camera captures the images before and after the trigger input (i.e., when the user presses `Record` camera starts capturing the images as soon as the user hits `Ready`, the images before and after triggering `Ready` will be recorded and saved)
> - This mode is suitable for recording before and after an event.

### End mode
><img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/mode_end.png" width="600" />
>
>- This mode is suitable for recording events whose start time is unknown or difficult to predict.
> - As soon as the user presses `Record`, the camera enters an endless recording state, and upon pressing `Ready`, the last frames will be saved. 
> - For instance, a camera can record for 2 sec at 1000 fps, which is 2000 frames in total. Hitting `Record` will push the camera to an endless recording loop, and upon pressing `Ready`, the last 2000 frames will be saved, which is the last 2 seconds. 

>[!Note]
> The selection of the Trigger Mode is primarily subject to the fact that the start time of the event is (1) known beforehand (use `Start` trigger), (2) partially known (use `Center` trigger), or (3) unknown (use `End` trigger)

## PFV Cycle Overview
> <img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/PFV_cycle.png" width="600" />
>
> _Figure 5.4: PFV cycle_
> Figure 5.4 shows an overview of the cycle utilizing the Photron Nova S12 high-speed camera. Connect your computer to the camera, open the `PFV` application, adjust the camera's field of view to the desired settings, and press `Record` and `Ready`. Export and save the captured frames and repeat.

# Sample Setup
<img src="https://github.com/robot-form-and-function-lab/RFFL-wiki/blob/main/Media%20(High%20Speed%20Camera)/sample_setup.jpg" width="600" />



> [!Caution]
> - The minimum required connections to use the HSC are the power cable plugged into the `DC-IN` port, and the LAN cable in the `Gigabit Ethernet` port.
> - For higher frame-rate settings, ambient light is insufficient; you will need to provide a constant DC source centered in the camera's field of view. For a frame rate of ~10,000 fps, you might require two DC light sources for full field illumination.
> - If the tripod mount is tilted so as to adjust the camera to the specified angle, there is a possibility that the camera would topple itself due to its weight. Ensure the stability of the camera either by,
>      1. Changing the angle of the tripod legs or 
>      2. Adding a counterweight to the opposite end to balance the camera (such situation arise when camera is angled at 90 degrees)