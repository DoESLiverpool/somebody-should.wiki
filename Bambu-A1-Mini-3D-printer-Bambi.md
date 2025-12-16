![Photo of a A1 Mini 3D printer](https://store.bblcdn.com/s4/default/e7681d88b46a40efba2ac256e4a28458/A1_mini.jpg__op__resize,m_lfit,w_750__op__format,f_auto__op__quality,q_80)
<p>Quick links: <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi/#using-the-machine">Usage</a> • <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#troubleshooting">Troubleshooting</a> • <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#maintenance">Maintenance</a></p>

Nickname | Make | Model | Where | Manual | Issue Tracker | Status
-- | -- | -- | -- | -- | -- | --
"Bambi" | Bambu Lab | A1 mini | Workshop | online | Tool: 3D Printer - Bambu A1 Mini - Bambi | Active


<div class="markdown-heading"><h1 class="heading-element">Specifications</h1><a id="user-content-specifications" class="anchor" aria-label="Permalink: Specifications" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#specifications"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>
<strong>Build volume:</strong> 180 x 180 x 180 mm</li>
<li>
<strong>Layer thickness:</strong> 0.08 - 0.28mm</li>
<li>
<strong>Max hot end temp:</strong> 300 °C</li>
<li>
<strong>Filament diameter:</strong> 1.75 mm recommended</li>
<li>
<strong>Nozzle diameter:</strong> 0.4 mm swappable</li>
<li>
<strong>Printing technology:</strong> Fused Filament Fabrication (FFF)</li>
</ul>
<div class="markdown-heading"><h1 class="heading-element">Using the machine</h1><a id="user-content-using-the-machine" class="anchor" aria-label="Permalink: Using the machine" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#using-the-machine"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>To use this machine, you'll need to:</p>
<ul>
<li>Follow safety precautions</li>
<li>Design 3D object</li>
<li>Convert to G-Code</li>
<li>Set printer filament</li>
<li>Print the object</li>
</ul>
<p>Let's get started...</p>
<div class="markdown-heading"><h3 class="heading-element">Safety precautions</h3><a id="user-content-safety-precautions" class="anchor" aria-label="Permalink: Safety precautions" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#safety-precautions"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>This
 is a consumer-oriented machine, so it's very safe to use. Just be 
careful of the "hot end" that does the printing, it gets... hot.</p>
<p><img src="https://github.com/DoESLiverpool/somebody-should/wiki/img/risk/class-green.png" alt="Class Green Equipment"></p>
<ul>
<li><a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Workshop-Safety">Workshop Safety</a></li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">Step 1: Design 3D object</h3><a id="user-content-step-1-design-3d-object" class="anchor" aria-label="Permalink: Step 1: Design 3D object" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#step-1-design-3d-object"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>Create a 3D file using your favourite CAD software (check that the file format you are using can be imported into Bambu Studio).  <a href="https://www.freecad.org/" rel="nofollow">FreeCAD/a> is one example which is used regularly at DoES Liverpool. If you want to make a more sculptural form then <a href="https://www.blender.org/" rel="nofollow">Blender/a> might be a good alternative, and Bambu Studio also allows svg files, such as those created by <a href="https://www.inkscape.org/" rel="nofollow">Inkscape/a>, to be imported and made into 3D objects within the program.</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">Step 2: Obtain materials </h3><a id="user-content-step-2-obtain-materials" class="anchor" aria-label="Permalink: Step 2: Obtain materials" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#step-2-obtain-materials"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>See <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament">Materials: 3D Printer Filament</a> - you'll need 1.75mm PLA, ABS, etc.</p>
<div class="markdown-heading"><h3 class="heading-element">Step 3: Convert to G-Code</h3><a id="user-content-step-3-convert-to-g-code" class="anchor" aria-label="Permalink: Step 3: Convert to G-Code" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-Mini-3D-printer-Bambi#step-3-convert-to-g-code"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>
<a href="https://ultimaker.com/software/ultimaker-cura" rel="nofollow">Load Cura</a>,
 then choose your printer. There isn't a file for CR-6 Max, so choose 
"Creality CR-6 SE" then choose "Machine Settings" and change the width, 
depth and height to 400mm (this only has to be done once)</li>
<li>Note: Creality have <a href="https://www.creality.com/pages/download-cr-6-max" rel="nofollow">their own slicer</a> but we haven't used this - Cura seems fine.</li>
<li>Open (STL file) or import your 3D model</li>
<li>Slice it in Cura and save the G-code file.</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">Step 4: Print the object</h3><a id="user-content-step-4-print-the-object" class="anchor" aria-label="Permalink: Step 4: Print the object" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#step-4-print-the-object"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>In your browser, go to <a href="http://octopi.local" rel="nofollow">octopi.local</a> and log in with username doesliverpool and password bubblino.</li>
<li>Upload your G-code file and click print.</li>
<li>!!! Do not touch the screen on the 3D printer while the print is in progress - it will crash.</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">Hints &amp; tips</h3><a id="user-content-hints--tips" class="anchor" aria-label="Permalink: Hints &amp; tips" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#hints--tips"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>Here's an <a href="https://www.simplify3d.com/support/print-quality-troubleshooting/" rel="nofollow">online troubleshooting guide</a> for the most common 3D printing problems.</li>
<li>The filament can come on a coil, rather than a roll, in which case you will 
need to roll it up on one of the empty spools before you can use it. 
Take care not to get everything tangled by looping the coil on a 
broomstick, and wind it as tightly as you can. Recommended also to stand
 the spool on a heated bed of the printer for ten-twenty minutes to 
adapt it to the tighter curvature so it doesn't spring loose when you 
feed it into the machine.</li>
<li>Preheat the bed: the print will stick better. Do that from settings.</li>
<li>Make sure the nozzle and bed temperature are correct (these can be reset by GCODE)</li>
<li>Cura: You can adjust various settings in Cura (such as the layer height) as well as load multiple STL files into the same build</li>
<li>Unloading/reloading filament: Follow the instructions on the 
machine. Make sure you don't put the wrong filament in. It should be 
1.75mm thick PLA (not the 2.85mm filament used by the Ultimakers).</li>
</ul>
<div class="markdown-heading"><h3 class="heading-element">Minimising waste</h3><a id="user-content-minimising-waste" class="anchor" aria-label="Permalink: Minimising waste" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#minimising-waste"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>Reduce:
 Does a solid object need to be solid inside? Often it doesn't - a 
hollow object will use up less filament, so consider reducing the infill
 (side effect: reduces the rigidity of object).</p>
<p>Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.</p>
<p>Disposal: If all else fails, put waste in the workshop bin</p>
<div class="markdown-heading"><h1 class="heading-element">Troubleshooting</h1><a id="user-content-troubleshooting" class="anchor" aria-label="Permalink: Troubleshooting" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#troubleshooting"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>Here's an <a href="https://www.simplify3d.com/support/print-quality-troubleshooting/" rel="nofollow">online troubleshooting guide</a> for the most common 3D printing problems.</p>
<p>If the advice below doesn't solve the problem, you can <a href="https://www.creality.com/pages/download-cr-6-max" rel="nofollow">download the manual here</a>. If all else fails, please create a new issue to let us know.</p>
<div class="markdown-heading"><h2 class="heading-element">The object isn't sticking to the printer base</h2><a id="user-content-the-object-isnt-sticking-to-the-printer-base" class="anchor" aria-label="Permalink: The object isn't sticking to the printer base" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#the-object-isnt-sticking-to-the-printer-base"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>If
 your print doesn't stick to the printer base panel (unlikely with PETG -
 use blue painters tape to protect glass if using), usually because it 
has a small contact area, you can spread a dash of Prittstick on to to 
help stick it down</p>
<div class="markdown-heading"><h2 class="heading-element">Too much stringing/printing too thin</h2><a id="user-content-too-much-stringingprinting-too-thin" class="anchor" aria-label="Permalink: Too much stringing/printing too thin" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#too-much-stringingprinting-too-thin"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>You
 can adjust the speed and temperature of the plastic extrusion while it 
is running if you are getting too much stringing or the material is too 
thin. Stringing can also be reduced by increasing the retraction 
distance.</p>
<div class="markdown-heading"><h2 class="heading-element">If using Octopi and the nozzle is oscillating around, but not reaching, the correct temperature</h2><a id="user-content-if-using-octopi-and-the-nozzle-is-oscillating-around-but-not-reaching-the-correct-temperature" class="anchor" aria-label="Permalink: If using Octopi and the nozzle is oscillating around, but not reaching, the correct temperature" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#if-using-octopi-and-the-nozzle-is-oscillating-around-but-not-reaching-the-correct-temperature"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>You can run PID auto tune through Octopi and save these settings <a href="https://www.3dmakerengineering.com/blogs/3d-printing/pid-tuning-marlin-firmware" rel="nofollow">PID tuning</a>. This is part of the firmware install process and referred to in <a href="https://github.com/CR6Community/Marlin/issues/336">https://github.com/CR6Community/Marlin/issues/336</a>.</p>
<div class="markdown-heading"><h1 class="heading-element">Maintenance</h1><a id="user-content-maintenance" class="anchor" aria-label="Permalink: Maintenance" href="https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#maintenance"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>
<p>If the machine is broken or needs maintenance, create an issue in the issue tracker (link in Troubleshooting above)</p>
</li>
<li>
<p>Label the issue: Tool: 3D Printer - Bambu A1 Mini - Bambi</p>
</li>
<li>
<p>If broken, add a Broken label (this triggers various systems to flag the machine unavailable)</p>
</li>
<li>
<p>If maintenance is required, add a Maintenance label (the machine is working, but needs TLC)</p>
</li>
<li>
<p>If parts need purchasing, add a Shopping label</p>
</li>
<li>
<p>Spare parts are kept in a box in the 3D printer supplies cupboard (in the alcove with the heat presses).</p>
</li>
<li>
<p>iMakr sells spare parts</p>
</li>
<li>
<p>Consumables: <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament">Materials: 3D Printer Filament</a></p>
</li>
</ul>Quick links: [Usage](https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#using-the-machine) • [Troubleshooting](https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#troubleshooting) • [Maintenance](https://github.com/DoESLiverpool/somebody-should/wiki/3D-Printer-Marcus#maintenance)
Nickname 	Make 	Model 	Where 	Manual 	Issue Tracker 	Status
"Marcus" 	[Shenzhen Creality 3D Technology Co, Ltd](https://www.creality.com/products/creality-cr-6-max-3d-printer) 	CR-6 MAX 	[Workshop](https://github.com/DoESLiverpool/somebody-should/Rooms) 	[online](https://www.creality.com/pages/download-cr-6-max?spm=..page_1934481.products_display_1.1) 	[Tool: 3D Printer - CR-6 MAX (Marcus)](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%203D%20Printer%20-%20CR-6%20MAX%20%28Marcus%29) 	Active

Class Green Equipment
Overview

These machines print physical 3D objects, making them ideal for prototyping product designs.

The machines are good at replicating a design, but printing can take a long time. If you need high volume, consider using resin or injection moulding instead (you can use a 3D-printed object to cast the moulds).
How it works

You design an object using 3D modelling software, then load it into [Cura](https://ultimaker.com/software/ultimaker-cura) and export it as a G-code file. The G-code file is then transferred to the 3D printer via an SD card. You select the file (on SD card) to print using the controls on the printer, and then it starts printing the physical 3D object. It does this by heating filament (plastic thread) until it melts, then spits tiny blobs (like plastic pixels) iteratively, layer by layer, to build up the 3-dimensional object.

You might need to control the print speed, temperature and several other factors to get the best results. Here's some settings that have worked so far:
Material 	Season 	Bed Temp (C) 	Nozzle Temp (C) 	Retraction Distance (mm) 	Support Pattern 	Support Wall Line Count 	Support Density
PETG 	Summer 	70 	230 	10 	Lines 	0 	20%
PETG 	Winter 	80 	245 	10 	Lines 	0 	20%

(print quality is badly affected by low air temperature, even though the printer has now been moved away from the window)
Specifications

    Build volume: 400 x 400 x 400 mm
    Layer thickness: 100 - 400 Microns
    Max extruder temp: 500 °F / 260 °C
    Filament diameter: 1.75 mm recommended
    Nozzle diameter: 0.4 mm swappable
    Printing technology: Fused Filament Fabrication (FFF)

Using the machine

To use this machine, you'll need to:

    Follow safety precautions
    Design 3D object
    Convert to G-Code
    Set printer filament
    Print the object

Let's get started...
Safety precautions

This is a consumer-oriented machine, so it's very safe to use. Just be careful of the "hot end" that does the printing, it gets... hot.

Class Green Equipment

    [Workshop Safety](https://github.com/DoESLiverpool/somebody-should/wiki/Workshop-Safety)

Step 1: Design 3D object

    We recommend you create this using [Cura](https://ultimaker.com/en/products/cura-software), which is developed by Ultimaker
    It can import most of the common 3D file formats fairly reliably

Step 2: Obtain materials

See [Materials: 3D Printer Filament](https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament) - you'll need 1.75mm PLA, ABS, etc.
Step 3: Convert to G-Code

    [Load Cura](https://ultimaker.com/software/ultimaker-cura), then choose your printer. There isn't a file for CR-6 Max, so choose "Creality CR-6 SE" then choose "Machine Settings" and change the width, depth and height to 400mm (this only has to be done once)
    Note: Creality have [their own slicer](https://www.creality.com/pages/download-cr-6-max) but we haven't used this - Cura seems fine.
    Open (STL file) or import your 3D model
    Slice it in Cura and save the G-code file.

Step 4: Print the object

    In your browser, go to [octopi.local](http://octopi.local/) and log in with username doesliverpool and password bubblino.
    Upload your G-code file and click print.
    !!! Do not touch the screen on the 3D printer while the print is in progress - it will crash.

Hints & tips

    Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.
    The filament can come on a coil, rather than a roll, so you will need to roll it up on one of the empty spools before you can use it. Take care not to get everything tangled by looping the coil on a broomstick, and wind it as tightly as you can. Recommended also to stand the spool on a heated bed of the printer for ten-twenty minutes to adapt it to the tighter curvature so it doesn't spring loose when you feed it into the machine.
    Preheat the bed: the print will stick better. Do that from settings.
    Using PETG: We've had issues when using PETG on the Ultimakers where the prints stick too well and delaminates the glass bed when you try to remove them. Although the Creality bed is different, it is glass, so it seems worth taking the same precaution of covering the bed with blue painters tape (wiped down with isopropyl alcohol before first use).
    Make sure the nozzle and bed temperature are correct (these can be reset by GCODE)
    Cura: You can adjust various settings in Cura (such as the layer height) as well as load multiple STL files into the same build
    Unloading/reloading filament: Follow the instructions on the machine. Make sure you don't put the wrong filament in. It should be 1.75mm thick PLA (not the 2.85mm filament used by the Ultimakers).

Minimising waste

Reduce: Does a solid object need to be solid inside? Often it doesn't - a hollow object will use up less filament, so consider reducing the infill (side effect: reduces the rigidity of object).

Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.

Disposal: If all else fails, put waste in the workshop bin
Troubleshooting

Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.

If the advice below doesn't solve the problem, you can [download the manual here](https://www.creality.com/pages/download-cr-6-max). If all else fails, please create a new issue to let us know.
The object isn't sticking to the printer base

If your print doesn't stick to the printer base panel (unlikely with PETG - use blue painters tape to protect glass if using), usually because it has a small contact area, you can spread a dash of Prittstick on to to help stick it down
Too much stringing/printing too thin

You can adjust the speed and temperature of the plastic extrusion while it is running if you are getting too much stringing or the material is too thin. Stringing can also be reduced by increasing the retraction distance.
If using Octopi and the nozzle is oscillating around, but not reaching, the correct temperature

You can run PID auto tune through Octopi and save these settings [PID tuning](https://www.3dmakerengineering.com/blogs/3d-printing/pid-tuning-marlin-firmware). This is part of the firmware install process and referred to in https://github.com/CR6Community/Marlin/issues/336.
Maintenance

    If the machine is broken or needs maintenance, create an issue in the issue tracker (link in Troubleshooting above)

    Label the issue: Tool: 3D Printer - CR-6 MAX (Marcus)

    If broken, add a Broken label (this triggers various systems to flag the machine unavailable)

    If maintenance is required, add a Maintenance label (the machine is working, but needs TLC)

    If parts need purchasing, add a Shopping label

    Spare parts are kept in a box in the 3D printer supplies cupboard (in the alcove with the heat presses). Spare parts are widely available (e.g. directly from Bambu Lab or Amazon)

    Consumables: [Materials: 3D Printer Filament](https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament)