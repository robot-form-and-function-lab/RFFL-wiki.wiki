# Introduction
The Form 3+ is a Low Force Stereolithography (LFS) 3D printer. It is similar to other stereolithography (SLA) printers in that it uses a laser to cure (solidify) liquid resin in layers. The solid build plate is dipped into a flexible resin vat, and layers are added up one-by-one. The prints will appear "upside down" in comparison to FDM printers.

***IF YOU HAVE ANY CONCERNS, OR SOMETHING BREAKS, JUST LET SOMEONE KNOW. IT HAPPENS***


Resin printers are ideal for high fidelity and small parts.  A few things to consider when using this printer:
* Resin printers produce 100% solid parts (no gaps between the layers, filler is solid), unlike FDM (i.e. ones with spools of filament) printers which can print with different densities.
* Hollow parts can be printed with proper drainage holes
* Many resin printers have the best results when parts are angled 45˚ - the default automatic setup should work for most applications
* Resin printers can only print one material at a time
* Large array of materials are available, but tanks and cartridges will have to be swapped between materials
* Large surface area prints may break off the print bed due to adhesion forces with the lower surface

# Creating print files
As with all 3D printers, the files must be “sliced” through the printer’s company software in order to properly create the layers. Your file must first be set in **.stl** formatting. This is processed through the company's software and only then uploaded to the printer.

## Software download
Formlabs' slicing software is called 'Preform' and must be downloaded [here](https://formlabs.com/software/preform/). It will ask for your information in order to download it. **You can type anything in the box, no need to actually fill it out <3**

## Software use
When opening Preform, close out of the login prompt

![closeLoginPrompt](https://github.com/user-attachments/assets/bb16c274-074d-4627-b29c-d134d30d2dca)


Now, either select **|File -> Open...** or drag-and drop an **.stl** file in. You can open multiple 3D models in the same environment. Do not worry if they overlap currently.

Connect to the lab's wifi (password is on the side of a printer).
On the right side of the window, click the box with printer settings to edit them. (If you are offline, you can still choose settings, but will need to select a printer later. You can also plug in via cable)

<img src="https://github.com/user-attachments/assets/1bcfa783-5d94-49ff-8d4c-acd06fc879b2" width="200">

Choose your:
* material
* layer thickness
** if available, adaptive is best (thickness options will change dependent on material)
* print settings
** choose Default Settings

Now select "**Apply**".

Run "One-Click Setup" by selecting the magic wand, and wait.
<img src="https://github.com/user-attachments/assets/c57da753-e75d-4194-b31d-457cc1237ab3" width="50">

When this completes, your file is ready to be uploaded. Ensure the printer is clear of previous parts.
Select **Upload** in the bottom right corner. Once the upload is complete, you may disconnect your computer.

### Customizing the print setup
If you dislike the auto-setup, then you can manually modify the supports (without altering orientation) or modify the orientation (and then auto-generate supports. Generally, the best results are achieved by angling parts (flats not aligned vertically or horizontally), while also allowing for resin to drip out. Supports can be reduced in density, but typically, do not reduce it to less than 0.7. Touchpoint size can be reduced at your own risk. DO NOT use mini rafts.

## Errors During Printing
Most issues occur during the printer's initial preparations. Make sure to stay around the lab until this completes and the first layer begins printing (~15min). If there is a problem, the printer will explain it clearly

If you are printing a complex part, one where you've significantly limited supports, or otherwise expect failure, make sure to check on the print after an hour or so. At this time, the print should be tall enough where you can look in and see it as the printer lifts it between layers.

If it is clear a failure has occurred, immediately stop the printer (Select **Pause**, then **Abort** after it has paused). You will need to filter the resin.

## Post Processing
**Wear Gloves** (in the drawer below the printer labeled "Gloves")
If you come into contact with resin too many times, you _will_ become allergic to it.

Place down a stack of (at least 3) paper towels next to the printer. Do all your work over it. Clean up any drips of resin with isopropyl alcohol and paper towels.

### Open the printer cover
[will add gifs when the next print is complete]
### Remove the print bed
Be careful to not let resin drip onto the counter.

### Remove the part
If the part is rigid, compress the metal handles.

Remove any remaining parts, and scrape around the edges of where the part resided.

### Replace the print bed

### Wash the part
Most materials:
Place printed components in the wash/bath.
| Material     | Wash time |
| ----------- | ----------- |
| Clear V4      | 20 min |
| Tough 1500   | 20 min |
| Elastic 50A   | 35 min |

### Cure the part
 









