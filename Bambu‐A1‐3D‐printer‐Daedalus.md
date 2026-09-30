![Photo of a Bambu Lab A1 3D printer](https://cdn1.bambulab.com/common/a1/a1-main.png)
<p>Quick links: <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-3D-printer-Daedalus/#using-the-machine">Usage</a> • <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-3D-printer-Daedalus#troubleshooting">Troubleshooting</a> • <a class="internal present" href="https://github.com/DoESLiverpool/somebody-should/wiki/Bambu-A1-3D-printer-Daedalus#maintenance">Maintenance</a></p>

Nickname | Make | Model | Where | Manual | Issue Tracker | Status
-- | -- | -- | -- | -- | -- | --
"Daedalus" | Bambu Lab | A1 with AMS | Room 29 | online |[Tool: 3D Printer - Bambu A1 - Daedalus](https://github.com/DoESLiverpool/somebody-should/issues?q=state%3Aopen%20label%3A%22Tool%3A%203D%20Printer%20-%20Bambu%20A1%20-%20Daedalus%22)| Active

> **Ownership:** Daedalus and its AMS are privately owned and are on loan to DoES Liverpool for members to use. Maintenance, servicing and repairs are handled by the owner. Please report any faults through the issue tracker so that problems can be recorded and the machine can be marked unavailable if necessary.

# Specifications

* **Build volume:** 256 x 256 x 256 mm
* **Layer thickness:** 0.08 - 0.28mm
* **Max hot end temp:** 300 °C
* **Filament diameter:** 1.75 mm recommended
* **Nozzle diameter:** 0.4 mm swappable
* **Printing technology:** Fused Filament Fabrication (FFF)
* **Multi-material system:** Bambu Lab AMS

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

![Class Green Equipment](https://github.com/DoESLiverpool/somebody-should/wiki/img/risk/class-green.png)

* [Workshop Safety](https://github.com/DoESLiverpool/somebody-should/wiki/Workshop-Safety)

### Step 1: Design 3D object

* Find a 3D file online or create your own using your favourite CAD software (check that the file format you are using can be imported into Bambu Studio). [FreeCAD]("https://www.freecad.org/") is one example which is used regularly at DoES Liverpool. If you want to make a more sculptural form then [Blender]("https://www.blender.org/") might be a good alternative, and Bambu Studio also allows svg files, such as those created by [Inkscape]("https://www.inkscape.org/"), to be imported and made into 3D objects within the program.

### Step 2: Obtain materials

See [Materials: 3D Printer Filament](https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament) - you'll need 1.75mm PLA, PETG, etc.

The attached AMS allows multiple filaments to be loaded at the same time for automatic filament selection and multi-colour or multi-material printing.

### Step 3: Convert to G-Code

* [Load Bambu Studio](https://bambulab.com/en/download/studio), then choose your printer. If you are on the DoES Liverpool network, the printer should show up. The first time you use it you will need to get a code from the printer
* Import your 3D model
* Slice and print your file by choosing appropriate options.

### Hints & tips

* Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.
* The filament can come on a coil, rather than a roll, in which case you will need to roll it up on one of the empty spools before you can use it. Take care not to get everything tangled by looping the coil on a broomstick, and wind it as tightly as you can. Recommended also to stand the spool on a heated bed of the printer for ten-twenty minutes to adapt it to the tighter curvature so it doesn't spring loose when you feed it into the machine.
* Preheat the bed: the print will stick better. Do that from settings.
* Make sure the nozzle and bed temperature are correct (these can be reset by GCODE)
* Bambu Studio: You can adjust various settings in Bambu Studio (such as the layer height) as well as load multiple STL files into the same build
* Unloading/reloading filament: Follow the instructions on the machine. Make sure you don't put the wrong filament in. It should be 1.75mm thick (not the 2.85mm filament used by the Ultimakers).
* When using the AMS, make sure the correct filament type and colour are selected in Bambu Studio before starting the print.

### Minimising waste

Reduce: Does a solid object need to be solid inside? Often it doesn't - a hollow object will use up less filament, so consider reducing the infill (side effect: reduces the rigidity of object).

When using the AMS for multi-colour or multi-material printing, consider the amount of filament used during material changes and purging.

Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.

Disposal: If all else fails, put waste in the workshop bin

# Troubleshooting

Here's an [online troubleshooting guide](https://www.simplify3d.com/support/print-quality-troubleshooting/) for the most common 3D printing problems.

If the advice below doesn't solve the problem, please create a new issue to let us know.

## The object isn't sticking to the printer base

If your print doesn't stick to the printer base panel), usually because it has a small contact area, you can spread a dash of Prittstick on to help stick it down

## Too much stringing/printing too thin

You can adjust the speed and temperature of the plastic extrusion while it is running if you are getting too much stringing or the material is too thin. Stringing can also be reduced by increasing the retraction distance.

Note: The information on the Bambu Labs site is excellent, and is definitely the place to start. If you're still stuck, there is also lots of useful information available from Bambu Lab and on YouTube.

# Maintenance

Daedalus and its AMS are privately owned and are on loan to DoES Liverpool. Maintenance, servicing and repairs are handled by the owner.

* If the machine or AMS is broken or needs maintenance, create an issue in the issue tracker (link in Troubleshooting above)

* Label the issue: `Tool: 3D Printer - Bambu A1 - Daedalus`

* If broken, add a `Broken` label (this triggers various systems to flag the machine unavailable)

* If maintenance is required, add a `Maintenance` label (the machine is working, but needs TLC)

* Please do not dismantle the printer or AMS, replace parts or attempt repairs. Repairs and servicing are handled by the owner.

* If parts need purchasing or replacing, please report the issue rather than purchasing or fitting parts independently.

* Consumables: [Materials: 3D Printer Filament](https://github.com/DoESLiverpool/somebody-should/wiki/Materials%3A-3D-Printer-Filament)