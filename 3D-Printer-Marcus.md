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

You design an object using 3D modelling software, then load it into [Cura](https://ultimaker.com/software/ultimaker-cura) and export it as a G-code file. The G-code file is then transferred to the 3D printer via an SD card. You select the file (on SD card) to print using the controls on the printer, and then it starts printing the physical 3D object. It does this by heating filament (plastic thread) until it melts, then spits tiny blobs (like plastic pixels) iteratively, layer by layer, to build up the 3-dimensional object.

You have to choose the type of printer in Cura. There isn't a file for CR-6 Max, so choose "Creality CR-6 SE" then choose "Machine Settings" and change the width, depth and height to 400mm.

Note: Creality have [their own slicer](https://www.creality.com/pages/download-cr-6-max) but we haven't used this - Cura seems fine.

You might need to control the print speed, temperature and several other factors to get the best results. Here's some settings that have worked so far:

| Material | Season | Bed Temp (C) | Nozzle Temp (C) | Retraction Distance (mm) |
| -------- | ---- | ----- | ----- | ------ | ------------- | ------ |
| PETG | Summer | 70 | 230 | 10 |
| PETG | Winter | 80 | 245 | 10 |

(the printer is by a window, so is badly affected by the outside temperature)

# Specifications
Company:
Creality
Technology:
FFF FDM
Printer type:
Filament deposition
Year:
2020
Assembly:
Semi-assembled
Materials
Materials:
PLA, TPU, PETG
Material system:
Open material system
Build size (XYZ)
Print size metric:

Print size imperial:
15.7 x 15.7 x 15.7 inches
Properties
Diameter:
1.75 mm
Layer thickness:
100 - 400 Microns
Closed print chamber:
No, an open structure
Feeder system:
Dual geared
Extruder:
Single
Max. extruder temp.:
500 °F / 260 °C
Print bed details:
Heated bed
Camera:
No
Requirements
Slicing:
Creality Slicer
Dimensions (XYZ) & weight
Dimensions metric:
725 x 640 x 691 mm
Dimensions imperial:
28.5 x 25.1 x 27.2 inches

* **Build volume:** 400 x 400 x 400 mm
* **Layer thickness:** 100 - 400 Microns
* **Max. extruder temp.: ** 500 °F / 260 °C
* **Filament diameter:** 1.75 mm recommended
* **Nozzle diameter:** 0.4 mm swappable
* **Printing technology:** Fused Filament Fabrication (FFF)

**Using the machine**
To use this machine, you'll need to:

Follow safety precautions
Design 3D object
Convert to G-Code
Set printer filament
Print the object
Let's get started...

**Safety precautions**
This is a consumer-oriented machine, so it's very safe to use. Just be careful of the "hot end" that does the printing, it gets... hot.

Class Green Equipment

**Workshop Safety**


### Step 1: Design 3D object

* We recommend you create this using [Cura](https://ultimaker.com/en/products/cura-software), which is developed by Ultimaker
* It can import most of the common 3D file formats fairly reliably
* Learn from [Ultimaker Tips & Tricks](https://ultimaker.com/en/resources/tips-tricks)

### ### Step 2: Obtain materials

See Materials: 3D Printer Filament - you'll need 1.75mm PLA, PETG, ABS, etc.

### ### Step 3: Convert to G-Code

* [Load Cura](https://ultimaker.com/software/ultimaker-cura) and open (STL file) or import your 3D model
* Get the SD card from the front slot in the Ultimaker, and put it in your computer
    * If your computer doesn't have an SD card slot, use one of the computers in the workshop
* From the menu: `File` > `Print`
    * This creates the G-code file
    * Save it to the SD card
### ### Step 4: Print the object

Put the SD card back in the front slot of the printer.
Use the touchscreen  on the front select your file, then press GO.



**Hints & tips**

Here's an online troubleshooting guide for the most common 3D printing problems.
The filament can come on a coil, rather than a roll, so you will need to roll it up on one of the empty spools before you can use it. Take care not to get everything tangled by looping the coil on a broomstick, and wind it as tightly as you can. Recommended also to stand the spool on a heated bed of the printer for ten-twenty minutes to adapt it to the tighter curvature so it doesn't spring loose when you feed it into the machine.

Cura: You can adjust various settings in Cura (such as the layer height) as well as load multiple STL files into the same build
Unloading/reloading filament: Follow the instructions on the machine. Make sure you don't put the wrong filament in. It should be 2.85mm thick PLA.


**Changing from ABS to PLA filament**
Because ABS has a higher melting point than PLA, any that is left in the printer head won't extrude well at PLA temperatures and is likely to cause blockages.

Check whether you actually need to change the filament at all - could you use ABS, or is there another printer you could use which already has PLA
Follow the usual procedure to change filament, and reverse out the ABS
When asked what filament you're changing to, choose ABS, as otherwise, the remaining ABS won't extrude (it might be worth experimenting with setting up another option with an even higher temperature)
Let the filament feed through as normal
If the filament doesn't extrude through the nozzle, or if the extruded filament is narrower than it should be, then turn up the temperature to around 250C and see if that helps

If not, then with the temperature at 250C, choose 'Move Material' and turn the dial to extrude more material
If that doesn't work then remove the tube from the collet at the hot end, use 'Move Material' to feed through about 6cm of filament, then try to push it through the nozzle manually. If this fails then you'll have to try the 'cold pull' procedure
Reassemble anything you've had to take apart
Feed through enough material to get rid of any remaining ABS, then reset the material type to PLA


**Minimising waste**

Reduce: Does a solid object need to be solid inside? Often it doesn't - a hollow object will use up less filament, so consider reducing the infill (side effect: reduces the rigidity of object).

Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.

Disposal: If all else fails, put waste in the workshop bin
It would be n

**Troubleshooting**

If the advice below doesn't solve the problem, try Creality troubleshooting. If all else fails, please create a new issue to let us know.

The object isn't sticking to the printer base
If yours doesn't stick to the printer base panel, usually because it has a small contact area, you can spread a dash of Pitstick on to help stick it down

Too much threading/printing too thin
You can adjust the speed and temperature of the plastic extrusion while it is running if you are getting too much threading or the material is too thin.

**Maintenance**

If the machine is broken or needs maintenance, create an issue in the issue tracker (link in Troubleshooting above)
Label the issue: Tool: 3D Printer - Creality  or Tool: 3D Printer - Creality CR 6 Max as applicable
If broken, add a Broken label (this triggers various systems to flag the machine unavailable)
If maintenance is required, add a Maintenance label (the machine is working, but needs TLC)
If parts need purchasing, add a Shopping label
Spare parts are kept in a box in the 3D printer supplies cupboard underneath the printers.
iMakr sells spare parts

**Consumables**: Materials: 3D Printer Filament
We've been recommended to upgrade to an Olsen Block for the UM2; it allows removing the nozzle (for changing or cleaning) without having to remove the entire heater block.
See also
Wikipedia: 3D Printing
Tool: 3D Printer - RepRap
Tool: 3D Printer - UP3 (Rose)
Tool: 3D Printer - UP3 (Violet)
Tool: CNC Mill - Proxxon
Tool: CNC Mill - Arcitype