# Heat Press User Guide

** We currently have two working heat presses (thanks to everyone at Maker night esp. JR and Paul). We need to decide which one to keep, after which we can name it. We've used the older looking heat press with heat transfer vinyl but Wikipedia also mentions the following: Printable Heat Transfer Vinyl, Inkjet Transfer Paper, Laser Transfer Paper, Plastisol Transfers, Sublimation (needs a dedicated printer and special sublimation inks). They can also be used to soften acrylic for shaping.

## Cutting

*	It should be feasible to cut by hand
*	Create cutting files using Inkscape or similar and then cut with the Roland vinyl cutter (user guide here: https://github.com/DoESLiverpool/wiki/wiki/RolandVinylCutter. The settings should be the same as for standard sign vinyl. Some thicker vinyls may need slightly higher pressure.
*	Heat transfer vinyl consists of a thin vinyl layer with a matte glue backing which is either clear or white. Unlike standard sign vinyl, the carrier sheet is on the front and is clear and glossy. 
*	You need to cut from the back of the vinyl (the matte glue side) which means that ##the image needs to be reversed before printing## (in Inkscape, choose Edit - Select All, then Object - Flip Horizontal)
*	Weed out the unwanted vinyl leaving the image on the carrier sheet

>There is a small light sensor on the left front of the machine, which must be covered by the vinyl, in order for the cutter to function.  On very bright days, the sun may shine through light coloured vinyl resulting in the machine reporting as no roll present.  To counter this you can create a shadow by standing in the right place, or stick something over the light sensor.

###Preparing your vector graphic

*	We cut with Inkscape, which uses SVG files as default, but it can import a range of files.  [See here](http://wiki.inkscape.org/wiki/index.php/Frequently_asked_questions#What_formats_can_Inkscape_import.2Fexport.3F).  
*	Importing to Inkscape can change vector dimensions and cause other issues, and so we highly recommend that you download Inkscape youself (free for multiple platforms), and ensure your vector is correct in inkscape before you come to DoES.
*	Your Inscape vector must be stroke only, not fill, or it will cut each line twice and ruin your cut.
*	When printing you will rotate your vector by 90 degrees anti-clockwise, cutting along the length of the vinyl cutter.  Position your graphic accordingly, to make best use of the roll. (e.g. a tall vector will be upright on screen, and be cut sideways on the machine.)
*	Set your page to be the size of your vector. (File> Document Properties. ‘Resize page to drawing or selection’)
*	You **height** cannot be bigger than the number shown on the machine, giving the available cutting width.  This is always smaller than the width of your roll.

###Using the computer

>If the laptop screen doesn’t display, you’ll need to angle it at about 30 degrees, and reboot to get it working.

*	The vinyl cutter is controlled by a small silver "Advent" laptop to the right of the machine. (This may change shortly).  Log on with the user "OFFCUT".
*	Open Inkspace, and open and check your vector.
*	Ensure the total height of your vector in mm is less than the **width** given by the machine when you set-up your vinyl
*	File > Print
*	Choose properties.  In the height, enter the number taken from the vinyl cutter.  In the width, enter the width of your vector.
*	Ensure the box ‘Rotate 90 degrees’ is ticked.
*	Save properties, and Print

###The actual Cutting

*	As soon as you hit print, the machine will feed through the roll, back and forth, positioning itself to cut, and begin to cut.
*	It will now cut your shape.
*	When it finishes (It’s very quick), it will likely say ‘Wrong numbers’.  This means it has run out of data, and is finished.
*	To reset the machine a move the cutting head out of the way, press the button to the left of enter, then press enter again twice.

>The cut will start from the very highest point of your vector on the *screen*, regardless of whether that highest part of the shape is on the left or the right.  Because of the 90 degree rotate, on the *machine* this highest point is now the left-most point of your cut.  The cut will start from the exact highest point, and move left or right, depending on your shape.  (So if the highest point is at the centre of your image, it will need space to move both sides.  If your highest point is on the left of the image, it will only move right from the starting point.  Try and visualise your image rotated on the vinyl.)

###Hacking to save vinyl

The cutter can be quite wasteful in terms of where it prints, so you can hack it slightly, to get better use of the material.
*	As soon as you’ve hit print, once the vinyl starts being moved around, press the enter key.  This will pause the cutter  once it’s done positioning.  You can now see where it is planning to start cutting.
*	You can now use the lever to lift the rollers, and reposition your Vinyl to a better position.  Ensure that the light sensor is still covered and that you’ve left enough room for your full cut (bearing in mind the explanation above).  Drop the rollers back onto the vinyl and press enter again to unpause.

###Applying the cut vinyl

*	If you find the cuts are not quite right you may need to replace the blades; ask someone for help.
*	Give yourself some clear workspace
*	Remove and cut the completed vinyl. Use a FRESH blade on a scalpel and carefully unpick the negative of the design but take EXTRA CARE you don’t lift up the part you want by mistake; it will stick to the negative parts (the parts you dont want) and be irretrievable! Do a section at a time and use the scalpel to lightly cut the vinyl but NOT the backing.
*	Take the low tack transparent roll of application tape and roll evenly onto the prepared vinyl and its backing: there is a knack to this; use a cardboard roll
*	When applying to your surface make sure it’s clean then CAREFULLY peel off the vinyl from its backing using the transparent low tack application tape & ensure you don’t lose any items. Use your finger or a plastic squeedgy (near the machine) to make sure it adheres to the application tape.
*	Lightly place on surface; don't fully commit until you sure it’s in the right spot then press vinyl to surface through tape FIRMLY.
*	You can press down smaller sections of vinyl using the back of a spoon, or appropriate object.
*	Finally gently remove the application tape.
*	Done!

## Tips and Vinyl Stock

*	I use [MDP supplies](http://www.mdpsupplies.co.uk/categories/sign-vinyl-supplies.asp) on the Wirral who do quick delivery but you can pickup from their shop also. You need to buy the 610mm width tape of the length you require. 
*	Try not to use text characters of less than 20mm high; the plotter can jam text that’s cut too small or most likely cut the vinyl but end up fouling up when it comes to application stage. Also you will find some fine cyrillic/italic text can foul up also, you have to experiment!
*	Nottinghack have the smaller version of our cutter, and are using it with an HP JetDirect 300 network print server.  They've also found the manual for it, which can be downloaded from their wiki https://wiki.nottinghack.org.uk/wiki/Signmaker

## Troubleshooting

If printing fails, you can try reseating the parallel cable into the cutter, and the USB into the laptop.  Also try removing any USB drives. (One of then worked once!)
