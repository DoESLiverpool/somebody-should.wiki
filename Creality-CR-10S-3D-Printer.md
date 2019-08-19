# Specification

|               |               | Default       |
| ------------- | ------------- | ------------- |
| Min. Layer Thickness | 0.1 mm (in some cases 0.05 mm)  | |
| Printing Precision | ±0.1 mm  | |
| Nozzle Diameters | 0.2 mm, 0.3 mm, 0.4 mm  | 0.4mm 
| Printing Speed | ≤200 mm/s | |
| Compatible filaments | PLA, TPU, Wood, Copper, Rubber  | |
| Standard Print Size | 300 x 300 x 400 mm | |

# Recommended Print Settings

These may need to change dependent on filament in use but these figures are a good start

| PLA           |               |
| ------------- | ------------- |
| Nozzle Temperature | 215  | |
| Bed Temperature | 65  | |

# Background

AlexL bought this in on advice from JohnC as it's a keenly priced printer that can give good results. 

It's a "technician's" printer in the sense that it needs some tweaking and some tender loving care to get the best out of it. It's extremely moddable so fits well with the DoES ethos.

I bought the printer via Amazon at around £360. When investigating be a little careful as there's an older version of the CR10-S which is cheaper and a newer version with dual Z-axis and a filament-out light sensor.

The printer currently in use at DoES is the 2nd Creality CR-10S we've had. The first failed after a few months with a heating error. JR investigated and it appeared the bed heating connector was under-specified for the current going through it. The solder on the connector was melting and eventually we believe the MOSFET gave out. This appears to be a problem others have had with the printer. Ref: [here](https://www.thingiverse.com/groups/creality-cr-10/forums/general/topic:29148)

We need to keep an eye on this problem and if it starts to re-occur we may need to chagne out the MOSFET or some such. Currently the connectors at the back are at a nominal room temperature but we should keep checking these.

# Hardware Build

The printer comes mostly pre-assembled in a flat pack form. The vertical chassis needs bolting to the horizontal chassis but the head is all mounted and ready to go. All in all it's a straightforward job to get it setup.

Advice: Check the chassis is all levelled out when putting it together.

I've mounted the glass base with some large crocodile clips until I can find a better solution. These need to be kept out of the way of the print head as it moves around so are best not moved.

# Software Setup

I've upgraded the standard Creality firmware to the OpenSource Marlin firmware version 1.9

This gives: "INSTALLING MARLIN 1.1.9 ON YOUR CR-10S WITH MESH BED LEVELING, THERMAL PROTECTION, BETTER MENU LAYOUT AND FINALLY POWER RESUME"

For details see [here](https://www.printedsolid.com/blogs/news/installing-marlin-1-1-9-on-your-cr-10s-with-mesh-bed-leveling-thermal-protection-better-menu-layout-and-finally-power-resume)

The process is quite simple. Download an update utility XLoader, the firmware binaries, then write these from a Windows laptop via a USB CDC (serial) connection.
 
#  Setting up for a print

## Cleaning the glass base

- The advice is *not* to use any glue on the base. 

- Instead you can wash down the glass base with warm water. Use a soft cloth so as not to scratch the glass. Any glue left by other users melts away easily.

- Then dry and squirt some glass cleaner on the glass.

- Clean with paper towel until you hear the "squeak" all over the glass.

- Then replace on the heater base and put the crocodile clips back, taking care to keep them out of the way of travel of the print head. This is an example of reasonable placement for the crocodile clips.

![](https://ibin.co/4s2sD1IMtt9o.jpg)

## Bed Levelling

### Manual Levelling

- Get a post-it note. We are going to put this underneath the print head at various positions around the glass base to check that we have the right distance between the head and the surface of the glass. If you can move the post it note around underneath the head freely you have too much distance. If you can't move the post it note at all you have too little distance. At the correct distance you should be ablet to move the paper around and feel some "grab" from the head.

- The easiest way to start this process is to power on the Creality CR-10S and press the knob on the front to bring up the menu. Then rotate the knob to move to 

[TBD - Insert pic]

- The mesh bed levelling will move to each of nine positions on the bed, moving each time you click the knob. Initially we are physically levelling the bed using the wheels underneath so we only care about the four corners, each corner corresponding to a wheel.

- Start at the front left, and rotate the wheel underneath the corner until you feel the "grab" on the post it note.

- Then move to front right, back left, and back right repeating the operation.

This should give you a first approximation to a level bed which may be good enough for your prints.

### Software Mesh Levelling

