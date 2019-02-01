TODO: Insert photos to show the process.  In the meantime, check out this Flickr album of the [photos showing the process](https://www.flickr.com/photos/amcewen/albums/72157673591984224) (which will be include inline at some point...)

## Prep Boards
 * Get your PCB made
 * Lasercut (etching with cut settings is better for precision) a solderpaste stencil out of mylar

## Setup
 * Get some spare PCBs the same thickness to use as a border round the one you're going to make
 * Take the solder paste out of the fridge.  For stencilling the tub of paste seems to work better than that in dispenser syringes, the syringes are best for manually applying paste.
 * Set up the reflow oven near your work area
 * Get some masking tape
 * Get the squeegee
 * (optional) Get a flux pen.  More useful if you're manually applying paste, rather than with a stencil
 * Get your parts

## Apply Solder Paste (With a Stencil)
 1. Tape the spare PCBs down to surround the PCB you're going to solder - see photo.  You want a good flat area above that you can swipe down from with the squeegee and space to bring the squeegee down past the PCB you're pasting.  Allowing space below the PCB (so "support" on either side) to slide in the next PCB makes it easier to do lots. ![Photo of boards taped down](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/TapeDownPCBs.jpg)
 1. Position the stencil and visually align the pads, then tape the top edge down (to make a tape hinge to allow the stencil to be lifted without disturbing the registration and therefore paste). ![Photo of the stencil hinged up](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/StencilHinge.jpg)
 1. Apply some paste above the stencil across the top ![Slug of solder paste across the top edge of the stencil](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/PasteReadyToApply.jpg)
 1. Wipe the paste down across the stencil, with a low angle (see photo) to flood the holes ![Squeegee at approx a 30 degree angle to the board ready to wipe paste into the stencil](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/LowAngleSweep.jpg)
 1. Do a second wipe across with a higher angle to remove the excess ![Squeegee at approx a 60 degree angle to the board, ready for second pass](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/HighAngleSweep.jpg)
 1. Carefully lift the stencil and check that there's solder on all the pads ![Checking there's dull grey solder paste on each pad](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/CheckingSolderPaste.jpg)
 1. Remove the PCB ![PCB with paste, ready for component placing](https://raw.githubusercontent.com/DoESLiverpool/somewhere-safe/master/Wiki/ReflowOven/PCBPastedUp.jpg)
 1. Repeat for all the PCBs you're going to solder up in this batch
 1. Once you've done the last board, seal up the tub of solder paste and clean down the squeegee and stencil with paper towel

## Place components
 * Place component(s) **the right way round**.

## Reflow
 1. Switch on the reflow oven with the switch on the back
 1. Power the controller
 1. Load board(s) to be reflowed onto the plate.  Place them carefully so none of the components move.
 1. Close door, making sure the thermocouple wire is routed nicely out of it
 1. Turn the oven timer to "Stay On" and the temperature to maximum
 1. Scroll to the bottom of the menu on the controller, to the item labelled "RoHS-dp" (currently)
 1. Click OK to start the reflow
 1. If you scroll to the top of the menu to "Dashboard", and click OK then you can watch its progress
  :warning: **DO NOT LEAVE THE BOARD UNATTENDED.  RISK OF FIRE** :warning:
 1. Wait for a while until the piezo sounds.  About 3 or 4 minutes.
 * Open the door to let it cool more quickly
 * Wait for it to cool to below 45 degrees before removing from the oven

## Quality Control

If you're looking for an idea of what soldered boards *should* look like after reflow, the [NASA Guidelines, Section 7](http://workmanship.nasa.gov/lib/insp/2%20books/frameset.html) is a good guide. 
