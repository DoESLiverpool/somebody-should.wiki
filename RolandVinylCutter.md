![Roland CAMM-1 CX-24/12](./img/tools/roland-rat.png)

| Make | Model | Manual | Issues | Status |
| ---- | ----- | ------ | ------ | ------ |
| [Roland DG Corporation](https://www.rolanddg.co.uk/products/vinyl-cutters) | CAMM-1 CX-24/12 | [PDF](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/Manuals/cx-12-24_use_manual_r5.pdf) | [Tool: Vinyl Cutter & Plotter (Roland Rat)](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20Vinyl%20Cutter%20%26%20Plotter%20%28Roland%20Rat%29) | TBC |

# RolandVinylCutter User Guide

**Vinyl cutting works by cutting through just the vinyl layer, while leaving the backing untouched.  You then remove the vinyl you don’t want, leaving just your image, before applying application tape to the non-sticky side, removing the backing paper and sticking the whole thing to your surface.  Very carefully you then remove the backing tape, leaving each individual shape on the surface.  As you might imagine this can be very delicate, and you’ll want to think carefully about the sections of your design and how you will apply it. Text below 30mm high just does not work with this cutter well; can become a nightmare!  Some fonts are easier to cut than others!**

We have some older scraps of Vinyl lying around, which you are free to use.  We suggest you buy your own for any extensive work.  See below for the shop we use.

## Making it work

### Inserting and positioning the vinyl

*	Turn the machine on at the switch on the left.  Push down the roller lever at the very back right of the machine to release the rollers.  If you look inside the front of the machine, you will see the rollers lift.
*	If you look at the rollers, you’ll see some areas of the machine directly above them are shaded in blocks of white/silver.  This is where you can position the rollers depending in the size of your vinyl sheet/roll.  You can only position these when the rollers are lifted.  The large block of white on the left **must** have a roller under it.  You can position the other under any block you like.  The machine will **only** cut between the two rollers.
*	Put your roll of Vinyl into the machine from behind, and position it under the rollers.  
*	Pull the lever up to lower the rollers.  Click the "Enter" button so it scans the width of the vinyl.  It will be a number like 140mm or 400mm.  You’ll need this to cut.  (It is approximately the width between the rollers as the cutter is unable to pull and cut outside the region where the material is held down.)  You are ready to cut.
*	If you need to reset the machine, press the button to the left of enter, then press enter again twice.  This will return it to it’s origin.

>There is a small light sensor on the left front of the machine, which must be covered by the vinyl, in order for the cutter to function.  On very bright days, the sun may shine through light coloured vinyl resulting in the machine reporting as no roll present.  To counter this you can create a shadow by standing in the right place, or stick something over the light sensor.

### Preparing your vector graphic

*	We cut with Inkscape, which uses SVG files as default, but it can import a range of files.  [See here](http://wiki.inkscape.org/wiki/index.php/Frequently_asked_questions#What_formats_can_Inkscape_import.2Fexport.3F).  
*	Importing to Inkscape can change vector dimensions and cause other issues, and so we highly recommend that you download Inkscape youself (free for multiple platforms), and ensure your vector is correct in inkscape before you come to DoES.
*	Your Inscape vector must be stroke only, not fill, or it will cut each line twice and ruin your cut.
*	When printing you will rotate your vector by 90 degrees anti-clockwise, cutting along the length of the vinyl cutter.  Position your graphic accordingly, to make best use of the roll. (e.g. a tall vector will be upright on screen, and be cut sideways on the machine.)
*	Set your page to be the size of your vector. (File> Document Properties. ‘Resize page to drawing or selection’)
*	You **height** cannot be bigger than the number shown on the machine, giving the available cutting width.  This is always smaller than the width of your roll.

### Using the computer

>If the laptop screen doesn’t display, you’ll need to angle it at about 30 degrees, and reboot to get it working.


*	The vinyl cutter is now controlled by the `does-roland-pc` shuttle in the workshop. Turn it on and login to the `does-roland-pc`user with the password `bubblino`. Full details of the new PC system in the workshop [available here](https://github.com/DoESLiverpool/wiki/wiki/PC-Systems)
*	The vinyl cutter was previously controlled by a small silver "Advent" laptop to the right of the machine. If you wish to continue using this fire it up and log on with user "OFFCUT". Not recommended as the screen sometimes disconnects and fails to display.
*	Once on `does-roland-pc` Open Inkspace, and open and check your vector.
*	Ensure the total height of your vector in mm is less than the **width** given by the machine when you set-up your vinyl
*	File > Print
*	Choose properties.  In the height, enter the number taken from the vinyl cutter.  In the width, enter the width of your vector.
*	Ensure the box ‘Rotate 90 degrees’ is ticked.
*	Save properties, and Print

### The actual Cutting

*	As soon as you hit print, the machine will feed through the roll, back and forth, positioning itself to cut, and begin to cut.
*	It will now cut your shape.
*	When it finishes (It’s very quick), it will likely say ‘Wrong numbers’.  This means it has run out of data, and is finished.
*	To reset the machine a move the cutting head out of the way, press the button to the left of enter, then press enter again twice.

>The cut will start from the very highest point of your vector on the *screen*, regardless of whether that highest part of the shape is on the left or the right.  Because of the 90 degree rotate, on the *machine* this highest point is now the left-most point of your cut.  The cut will start from the exact highest point, and move left or right, depending on your shape.  (So if the highest point is at the centre of your image, it will need space to move both sides.  If your highest point is on the left of the image, it will only move right from the starting point.  Try and visualise your image rotated on the vinyl.)

### Hacking to save vinyl

The cutter can be quite wasteful in terms of where it prints, so you can hack it slightly, to get better use of the material.
*	As soon as you’ve hit print, once the vinyl starts being moved around, press the enter key.  This will pause the cutter  once it’s done positioning.  You can now see where it is planning to start cutting.
*	You can now use the lever to lift the rollers, and reposition your Vinyl to a better position.  Ensure that the light sensor is still covered and that you’ve left enough room for your full cut (bearing in mind the explanation above).  Drop the rollers back onto the vinyl and press enter again to unpause.

### Applying the cut vinyl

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

### Blade force

Different materials will require different force from the blade. When the vinyl is loaded you can Test the force. Use the arrow keys on the front panel to position the vinyl and the plotter head and hold the 'TEST' button for half a second, you should be able to peel the circle it draws away easily, leaving a square. If the plotter cuts this with no issue then everything is just right and you don't have to change anything.

The blade may cut too deep so you will have to **decrease** the force, or it won't cut deep enough so you will have to **increase** the force. See the section, changing the blade force.

#### Changing the blade force

- With the material loaded, rotate the dial until the left hand of the display reads 'FORCE'
- Press 'MENU/PARAM' to move the cursor to the right hand side of the display.
- Rotate the dial to amend the grams of force
- Press 'MENU/PARAM' to apply the force selected, the cursor will move back to the right
- Hold the 'TEST' for half a second to see the results
- Repeat above process as necessary 

### User manual

The manual is stored on the desktop of the cutter PC and also [available here](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/Manuals/cx-12-24_use_manual_r5.pdf)
