![Creality CR-6 MAX 3D Printer](./img/tools/CR-6-MAX.jpg)

Quick links: [[Usage|3D-Printer-Marcus#using the machine]] • [[Troubleshooting|3D-Printer-Marcus#troubleshooting]] • [[Maintenance|3D-Printer-Marcus#maintenance]]

| Nickname | Make | Model | Where | Manual | Issue Tracker | Status |
| -------- | ---- | ----- | ----- | ------ | ------------- | ------ |
| "Marcus" | [Shenzhen Creality 3D Technology Co, Ltd](https://www.creality.com/products/creality-cr-6-max-3d-printer) | CR-6 MAX| [Workshop](../Rooms) | [online](https://www.creality.com/pages/download-cr-6-max?spm=..page_1934481.products_display_1.1) | [Tool: 3D Printer - CR-6 MAX (Marcus)](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%203D%20Printer%20-%20CR-6%20MAX%20%28Marcus%29) | Active |

![Class Green Equipment](./img/risk/class-green.png)

# Overview

These machines print physical 3D objects, making them ideal for prototyping product designs.

The machines are good at replicating a design, but printing can take a long time. If you need high volume, consider using resin or injection moulding instead (you can use a 3D-printed object to cast the moulds).


# How it works

You design an object using 3D modelling software, then load it into [a G-code generator for 3D printers](https://alternativeto.net/software/orca-slicer/)(Bambu Studio or Orca slicer are recommended) and export it as a G-code file. The G-code file what the printer needs in order to print the object. This goes for all printers but the transfer method varied (you can do it via wifi like how you would use a normal printer or by transfering the file to an sd card). It does this by heating filament (plastic thread) until it melts, then spits tiny blobs (like plastic pixels) iteratively, layer by layer, to build up the 3-dimensional object.

You might need to control the print speed, temperature and several other factors to get the best results. Here's some settings that have worked so far:

| Material | Season | Bed Temp (C) | Nozzle Temp (C) | Retraction Distance (mm) | Support Pattern | Support Wall Line Count | Support Density |
| -------- | ------ | ------------ | --------------- | -------------------------| --------------- | ----------------------- | ---------------------|
| PETG | Summer | 70 | 230 | 10 | Lines | 0 | 20% |
| PETG | Winter | 80 | 245 | 10 | Lines | 0 | 20% |

(print quality is badly affected by low air temperature, even though the printer has now been moved away from the window)

# Specifications

* **Build volume:** 400 x 400 x 400 mm
* **Layer thickness:** 100 - 400 Microns
* **Max extruder temp:** 500 °F / 260 °C
* **Filament diameter:** 1.75 mm recommended
* **Nozzle diameter:** 0.4 mm swappable
* **Printing technology:** Fused Filament Fabrication (FFF)

# Using the machine
To use this machine, you'll need to:

* Follow safety precautions
* Design 3D object
* Convert to G-Code
* Set printer filament
* Print the object

Let's get started...

### Safety precautions

This is a consumer-oriented machine, so it's very safe to use. Just be careful of the "hot end" that does the printing, it gets... hot.

![Class Green Equipment](./img/risk/class-green.png)

* [[Workshop Safety]]

### Step 1: Design 3D object


* We recommend you create this using [Cura](https://ultimaker.com/en/products/cura-software), which is developed by Ultimaker
* It can import most of the common 3D file formats fairly reliably

### Step 2: Obtain materials

See [[Materials: 3D Printer Filament]] - you'll need 1.75mm PLA, ABS, etc.

### Step 3: Convert to G-Code

* Load your G-code generator of choice (see above), then choose your printer. There isn't a file for CR-6 Max, so choose "Creality CR-6 SE" then choose "Machine Settings" and change the width, depth and height to 400mm (this only has to be done once)
* Note: Creality have [their own slicer](https://www.creality.com/pages/download-cr-6-max) but we haven't used this - Cura seems fine.
* Open (STL file) or import your 3D model
* Slice it and save the G-code file.
    
### Step 4: Print the object

* In your browser, go to [octopi.local](http://octopi.local) and log in with username doesliverpool and password bubblino.
  * Alternatively, you could also connect to the octopi server through Bambu studio or Orca slicer (Other 3D priting software may also have that option) 
* Upload your G-code file and click print.
* !!! Do not touch the screen on the 3D printer while the print is in progress - it will crash. 

### Hints & tips

* Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.
* The filament can come on a coil, rather than a roll, so you will need to roll it up on one of the empty spools before you can use it. Take care not to get everything tangled by looping the coil on a broomstick, and wind it as tightly as you can. Recommended also to stand the spool on a heated bed of the printer for ten-twenty minutes to adapt it to the tighter curvature so it doesn't spring loose when you feed it into the machine.
* Preheat the bed: the print will stick better. Do that from settings.
* Using PETG: We've had issues when using PETG on the Ultimakers where the prints stick too well and delaminates the glass bed when you try to remove them. Although the Creality bed is different, it is glass, so it seems worth taking the same precaution of covering the bed with blue painters tape (wiped down with isopropyl alcohol before first use).
* Make sure the nozzle and bed temperature are correct (these can be reset by GCODE)
* Cura: You can adjust various settings in Cura (such as the layer height) as well as load multiple STL files into the same build
* Unloading/reloading filament: Follow the instructions on the machine. Make sure you don't put the wrong filament in. It should be 1.75mm thick PLA (not the 2.85mm filament used by the Ultimakers).

### Minimising waste

Reduce: Does a solid object need to be solid inside? Often it doesn't - a hollow object will use up less filament, so consider reducing the infill (side effect: reduces the rigidity of object).

Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.

Disposal: If all else fails, put waste in the workshop bin

# Troubleshooting

Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.

If the advice below doesn't solve the problem, you can [download the manual here](https://www.creality.com/pages/download-cr-6-max). If all else fails, please create a new issue to let us know.

## The object isn't sticking to the printer base
If your print doesn't stick to the printer base panel (unlikely with PETG - use blue painters tape to protect glass if using), usually because it has a small contact area, you can spread a dash of Prittstick on to to help stick it down

## Too much stringing/printing too thin
You can adjust the speed and temperature of the plastic extrusion while it is running if you are getting too much stringing or the material is too thin. Stringing can also be reduced by increasing the retraction distance.

## If using Octopi and the nozzle is oscillating around, but not reaching, the correct temperature
You can run PID auto tune through Octopi and save these settings [PID tuning](https://www.3dmakerengineering.com/blogs/3d-printing/pid-tuning-marlin-firmware). This is part of the firmware install process and referred to in https://github.com/CR6Community/Marlin/issues/336. 

# Maintenance

* If the machine is broken or needs maintenance, create an issue in the issue tracker (link in Troubleshooting above)
* Label the issue: Tool: 3D Printer - CR-6 MAX (Marcus)
* If broken, add a Broken labgiel (this triggers various systems to flag the machine unavailable)
* If maintenance is required, add a Maintenance label (the machine is working, but needs TLC)
* If parts need purchasing, add a Shopping label
* Spare parts are kept in a box in the 3D printer supplies cupboard (in the alcove with the heat presses).
* iMakr sells spare parts

* Consumables: [[Materials: 3D Printer Filament]]
