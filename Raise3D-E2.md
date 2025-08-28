<img src="https://github.com/user-attachments/assets/c100ba07-f4ed-4788-bfc8-476fbfe2e142" width="500">

# Introduction
The Raise3D E2 is a Fused Deposition Modeling (FDM) 3D printer. It uses spools of filament that it slowly feeds in, melts, and places precisely in lines, one layer at a time. It builds models upwards from a base.

FDM printers are ideal for fast prototyping.  A few things to consider when using this printer:
* FDM printers use infill which can be modified to have differing densities.
* Prints require support and are typically strongest when dimensions are aligned vertically or horizontally.
* High aspect ratio prints build better vertically
* Materials are available and can be changed, but the spools will need to be swapped between prints (the most common material is PLA)
* Large surface area prints may break off the print bed due to adhesion forces with the lower surface

# Setting Up Prints
As with all 3D printers, the files must be “sliced” through the printer’s company software in order to properly create the layers. Your file must first be set in .stl formatting. This is processed through the company's software and only then uploaded to the printer.

## Software Download and First Use
Raise3D's slicing software is called 'IdeaMaker' and must be downloaded [here](https://www.raise3d.com/download/). When starting up the software, you can skip the initial printer/material questions it asks [CHECK ON THIS]

## Creating files to print (slicing)
1. Import File
2. Use the "Move" and "Rotate" options at the top to adjust parts' orientations and layout
- All of the other options can typically be safely ignored
- Supports will be created when slicing and can be modified in those settings

<img src="https://github.com/user-attachments/assets/47204523-79f8-4db6-8bf0-be25fc87cd82" height="300">
<img src="https://github.com/user-attachments/assets/078a518d-9274-4727-8015-78eb6a9eddee" height="300">

3. Select all objects and click the wrench on the left to set the extruder for each

<img src="https://github.com/user-attachments/assets/c00b7222-290a-4eb0-b329-4a3c63327e9a" height="300">

4. Select the 'Edit' pencil button on the right to modify slicing settings

<img src="https://github.com/user-attachments/assets/c9261870-cd62-4a69-97bc-cbbb43720c4e" height="200">

5. Select "Start Slicing"
<img src="https://github.com/user-attachments/assets/498b9518-f951-446e-88ab-5c98a7e7a736" height="50">

- once loaded, show the "print preview" to make sure everything is as you prefer




6. Export file to a USB device
- There should be a USB stick in the printer at all times. remove this and place your files onto it in a personal folder




# Uploading slicer files
1. Turn on the printer (switch on the back right side, reach far)

2. Place USB in the slot on top

3. Follow these selections on the screen
<img src="https://github.com/user-attachments/assets/9e99b812-d293-46ab-b9a7-3826cd0a4871" height="150">
<img src="https://github.com/user-attachments/assets/b838bf26-52f2-4621-b6f3-d0b4a4fb9e22" height="150">
<img src="https://github.com/user-attachments/assets/be8953cc-8767-4d1c-8daa-e5bb29380bba" height="150">



4. Find your file and select "Print"

# Errors During Printing
- Most printing issues are noticeable in the first 15 minutes of a print. Wait around after starting one to ensure that the print begins properly.
    * If a print is not stopped early, much material can be wasted
- If a nozzle is clogged, try deloading and loading the filament. If this doesn't work, the clog will need to be cleared manually
    * See: https://support.raise3d.com/E2/how-to-remove-the-jam-20-1147.html
- Some printing problems (print completes, but is warped) require dehumidifying the material


# Using the right-side print extruder
You will need to set up a custom template for each material that you wish to use the right-side extruder with. This only needs to be set up once each, and then you can simply select it when you go to print.

## Steps for first-time template creation:
1. Begin by making a copy of the current material's settings
<img src="https://github.com/user-attachments/assets/1bb43a61-fc77-468e-882d-45b5f11759ec" height="200">
<img src="https://github.com/user-attachments/assets/59a496f8-55c7-4ad6-9ce4-5c4bc72764a8" height="200">
<img src="https://github.com/user-attachments/assets/b2634c67-50d9-4751-a9f1-7de610cc7941" height="200">

2. In the advanced settings, make these edits:

Extruder Tab:

<img src="https://github.com/user-attachments/assets/f4583ad3-63d6-4677-a0a1-20010375805d" width="700">

Infill Tab:

<img src="https://github.com/user-attachments/assets/b56b451b-357c-4454-9251-ab3480911e56" width="700">


Support Tab:

- To change the settings, you must enable support. You can disable 'Generate Support' immediately after

<img src="https://github.com/user-attachments/assets/b8cb45bb-d34f-4cb6-8e98-252899fd0360" width="700">

<img src="https://github.com/user-attachments/assets/831848f6-5314-42a5-9f5e-09ca8c2dadde" width="700">


Platform Additions Tab:

- To change the settings, you must enable 'Raft with Brim'. You can disable or change immediately after

<img src="https://github.com/user-attachments/assets/2be62875-29de-471c-9910-ce298f650a94" width="700">


Ooze Tab:

<img src="https://github.com/user-attachments/assets/b12bb0e9-2c2a-46f9-aa79-988c630c1c36" width="700">

3. Select 'OK'

4. Now your template is complete, select it when you wish to print
<img src="https://github.com/user-attachments/assets/a37e1324-5e68-4e15-80a6-2a78f33ce5ac" width="300">


To ensure that the object will print with only using the right side extruder, be sure to check the slicing preview to ensure that no filament (0g) is used by the left-hand extruder.

# Adding a New Material Template
[(link to official guide)](https://www.raise3d.com/academy/how-to-import-slicing-profile-to-ideamaker-from-ideamaker-library/)


Slicing profiles for other materials can be found through the [Open Filament Project](https://www.ideamaker.io/ofpMaterials.html) on the ideaMaker website, or by searching within the ideaMaker app. 

If using the website, when you find the material you need, select <img src="https://github.com/user-attachments/assets/e57269dd-d6b2-48e7-9e4e-5831148a5aa4" height="25">. Copy the link and return to the ideaMaker app. There should be a popup, prompting you for the link. Paste it and follow the remaining instructions. If it does not appear, go to Edit->preferences…->General and make sure “Monitor clipboard for downloading templates from ideaMaker Library” is checked. Restart the app and copy the link from the site again

To add a material within the app, select the play button on the left, then under “Left Extruder” choose “+OPF”. You will need to choose the brand of your filament, and then filter by material type. After the material has been added, templates will need to be added either through the website or by selecting “More” to the right of “Template” and selecting “Import from OPF”.