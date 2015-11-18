## DoES "Sophia the Smaller Laser Cutter" Information

We have two laser Cutters.  The information below is for the smaller laser cutter (Sofia the smaller), which will be the laser most people use.  The larger laser (Gerald the Gigantic) has a £2 surcharge to cover costs, and should only be used when your project needs the greater size and power.  See [[LaserCutterGerald]] for details on the larger laser cutter.

### [Booking](http://doesliverpool.com/laser-cutting-workshop/#calendar)

## Check list
##### General prep
 1. Turn laser on 5 minutes before cutting.
 1. Place exhaust tube out of window pointing **up** (if you point it down then the smoke goes straight into the office below!)
 1. Check water output tube has water coming out

##### For each cut
  1. Make sure layers are in the correct order, i.e. etching before cutting
  1. Make sure you have specified the correct settings for each layer: cut vs engrave, and power & speed settings.
  1. Place material in laser cutter and then **focus laser**, top of "ruler" should be level with flat metal part of laser head.
  1. **REMOVE BED ADJUSTMENT TOOL** 
  1. _**CHECK TO MAKE SURE THAT YOU REMOVED BED ADJUSTMENT TOOL**_
  1. Click "Download" in software, "Delete All" and "Download Current"
  1. Click "Test" button to make sure your cut will fit on your material.
  1. Close lid
  1. Press Start to start cutting.

Some [[LaserCutterTraining]] information.

There is a separate page on [[LaserCutterInkscape]].

## Reporting Problems

Should you have a problem when using the laser cutter and the technician, or another suitable organiser is not available to look at the machine at the time, you should report what's happened, and the state of the cutter on the DoES Liverpool [Issues list](https://github.com/DoESLiverpool/somebody-should/issues Issues List). (requires a github account)

You should:
 1. Make a quick summary of the problem in the title,
 1. Provide details of the chain of events that caused the problem (detailed enough that someone can recreate the same conditions again),
 1. Mark the issue with the label of the cutter, i.e. **Sophia the Smaller Laser Cutter** or **Gerald the Gigantic Laser Cutter**,
 1. If the cutter in question is not suitable for anyone to use, mark the issue with the label **Broken**, otherwise mark it **Bug**,
 1. If the problem has been caused by a particular cut file, save it to the **Error** folder on the respective cutter's computer and give the name in the issue.

## Common Problems 

 * Reports "Soft Stop" on the control panel with double beep: 
 * Generally you have placed the origin in the wrong place in **Immeadiate mode** or the artwork is bigger than the work area. 
 * Won't seem to Datum properly; head plate continues past Datum point and makes grinding noise.
 * Hit stop and check the metal bar at the back end of the mirror/cut head plate clears the screw at the top of the bed in the top-left corner; if it hits or scrapes the screw it wont hit the datum point. A gentle bend upwards should allow it to clear the screw.

## Cut/Etch Settings
Using a power of 10 appears to do nothing, 11 and up should give some useful effect.  If it doesn't seem to be etching at all (it's going over the area, but isn't making any impression) then check you don't have a double-line in the path (seems to sometimes happen with Inkscape when you do stroke-to-path)

**Using power of 50 or below is typically better than using 50-100**

#### Data after 2015-08 maintinace
| 3040 (tube)|   |  Etch Speed | Etch power  |  Cut speed | Cut power(/corner) | Date last confirmed |
|------------|---|-------------|-------------|------------|--------------------|---------------------|
| 5mm |Acrylic -- JRPeterson| -  | - | 4 | 50 | 2015-08 |
| 3mm |Glass -- ChrisHuffee| 40 | 35 | - | -  | 2015-08 |

##### Old data 
| 3040 (tube)|   |   |  Etch Speed | Etch power  |   |  Cut speed | Cut power(/corner) | Date last confirmed |
|------------|---|---|-------------|-------------|---|------------|--------------------|---------------------|
| 3mm | Plywood — PatrickFenner | | 250 | 40 | | 7 to 10 | 50(40) |
| 3mm | MDF — PatrickFenner | | 250 | 35 | | 7 | 50(40 or 50) |
| 2mm | MDF | | 15 (Drawing) | 50 (Drawing) | | 15 | 50(40) |
| 3mm | Acrylic — PatrickFenner | | 250 | 35 | | 6,7 | 50 |
| 3mm | Acrylic (line engrave) — PatrickFenner | | 250 | 16(12) | | - | - |
| 3mm | Acrylic — JRPeterson | | 250 | 15 | | 10 | 50 | 2013-09-23 |
| 1mm | Acrylic (black under white laminate) -- JRPeterson | | 300 | 18 | | 20 | 50 | 2013-09-24 |
| 300gsm | Craft Card — PatrickFenner | | 250 | 11 | | 50 | 50(40) |
| 1.5mm | Mountboard — PatrickFenner | | - | - | | 50 | 50 |
| 2mm | Mountboard — | | - | - | | 50 | 25 |
| 0.8mm | Polypropylene — PatrickFenner | | - | - | | 10 | 25(15) |
| 80gsm | paper - | | 150 | 22 | | 150 | 26/16 |
| 1.5mm | Leather - | | | | | 10 | 50/20 |
| 0.125mm | Mylar | | | | | 300 | 22(16) |
| 3mm | Birch Ply - GOOD :) | | 400 | 40 | | 8 | 50 |
| 3mm | Birch Ply :( | | 300 | 45 | | 10 | 100 |
| 3mm | Birch Ply (suggested from experimentation with HPC) | | 300 | 45 | | ~17 | 100 |
| 3mm | Birch Ply (still doesn't always cut all the way through) | | 300 | 45 | | 14 | 100 |
| 3mm | Corrugated Cardboard (Draw rather than cutting out - JohnMcKerrell) | | | | | 200 | 20 |
| 3mm | Perspex (PF's Tested Settings) | | 200 | 30 | | 8 | 100 / 95 |
| 1.5mm | Laminated Perspex (AMc's Tested Settings - etches through to next colour) | | 200 | 30 | | 12 | 50 / 45 |
| - | Trebor Extra Strong Mints | | 500 | 20 | | | |
| - | Ice White Canford Card (From art shop on ground floor, Gostins) | | 250 | 11 | | 200 | 50 |
| - | Kendal Mint Cake | | 100 | 20 | | | |
| - | Tic Tacs - Etch potentially a bit deep | | 300 | 30 | | | |
| ~1mm | Mounting Card | | 250 | 30 | | 150 | 100 / 60 |
| | Lolly sticks | | 300 | 25 | | | |
| 6mm | Random B&Q ply brought by Bruce - too slow, burns | | - | - | | 100 | 1 |
| 6mm | Random B&Q ply brought by Bruce - too slow, still smokey but cuts | | - | - | | 100 | 5 |
|3mm | Birch ply, etching 1mm deep | | 140 | 50 | | | |
| 1.5mm | Felt (12"x12" squares from Abakhan) | | 400 | 12 (11 also works for v faint) | | 400 | 30 / 20 |
| 0.75mm | Synthetic Craft Felt (small sheets from PoundLand ) | | - | - | | 400 | 15 |
| ~0.75mm | Acetate (transparency) sheet | | - | - | | 25 | 20(15) |

**The Following were provided in the instructions with the laser. We've been told these are more of a guideline**

| 3040 (tube)|   |   |  Etch Speed | Etch power  |   |  Cut speed | Cut power(/corner) | Date last confirmed |
|------------|---|---|-------------|-------------|---|------------|--------------------|---------------------|
| 3mm | Perspex | | 200 | 21 | | 6 | 100 |
| 5mm | Perspex | | 200 | 21 | | 3 | 100 |
| 10mm | Perspex | | 200 | 21 | | 1 | 100 |
| 1.5mm | Birch Ply | | 200 | 17 | | 8 | 100 |
| 3mm | Birch Ply | | 200 | 17 | | 5 | 100 |
| 5mm | Birch Ply | | 200 | 17 | | 2 | 100 |
| 6mm | Ply | | 200 | 17 | | 1 | 100 |
| 3mm | MDF | | 200 | 25 | | 5 | 100 |
| 4mm | MDF | | 200 | 25 | | 4 | 100 |
| 6mm | MDF | | 200 | 25 | | | |
| 3mm | Corrugated Cardboard (has a tendency to catch fire) | | 200 | 20 | | 12 | 100 |
| 3mm | Hardboard | | 200 | 20 | | 3 | 100 |
| 2mm | Craft foam (Rennies - labelled rubber foam sheet) | | 150 | 20 | | | |
| - | Walnut veneer | | 400 | 25 | | 400 | 30(25) |
| - | Etching glass | | 100-200 | 50 | | n/a | n/a |

## General Info & Size 
The DoES Liverpool Laser Cutter is an [LS3040 from HPC Laser](http://hpclaser.co.uk/index.php?main_page=product_info&cPath=1&products_id=80)

The kerf (width of cut made by the laser) is 0.15mm (usually this doesn't make any difference, but it's handy to know).

The bed size is supposedly A3 but due to some "features" of its layout we can only fit specific sizes of material, this diagram illustrates:

![](https://raw.githubusercontent.com/wiki/DoESLiverpool/wiki/lasercut.png)

 * Resting on the outer edges does mean that the material is raised from the honeycomb by a very small amount
 * The posts holding the bed up mean that the bed is a fair bit smaller than it looks
 * This diagram shows the size of material that will fit on the bed. Please note that there are small areas on the lower and right area which the laser does not reach which are not displayed on the image above.

== Suppliers ==
We've found the following suppliers of consumables:

 * https://www.kitronik.co.uk/ (Nottingham) They have poplar (soft) and birch ply and a range of perspex
 * http://www.diyclick2buy.com/ (Liverpool based)
 * http://www.hindleys.com/ (JMU use them)
 * http://hpclaser.co.uk/index.php?main_page=product_info&products_id=21 (Where we got the laser cutter from)
 * http://www.hobarts.com/ (Mentioned on London Hackspace wiki)
  * The current stock of 3mm ply came from Hobarts and is good quality.
 * http://www.laserscript.co.uk/phpBB3/viewtopic.php?f=9&t=294 (Huge selection from HPC's forum)
 * http://www.modelshop.co.uk/category/Raw_Materials/Wood_Sheet/Ply,l.html?sortBy=FeaturedDesc (Recommended by Point Five)
 * http://www.sheetplastics.co.uk/ - Various colours plastic, available pre-cut to A4 or A5, or for a touch more can be cut to size. (Used by PF if you want to see samples)
 * http://www.trentplastics.co.uk/
 * http://www.thestencilstudio.com/cut-your-own-168-c.asp (for Mylar sheets for stencils, etc)
 * http://www.908ltd.co.uk/webshop - not used yet, but lots of laminate and engraving supplies
A useful [http://lasercuttingshapes.com/page/materials overview of materials that work well].

Martin Raynsford has a good list of suppliers at http://msraynsford.blogspot.co.uk/p/materials.html

London Hackspace have a useful [Laser Cutter](http://wiki.london.hackspace.org.uk/view/Equipment/LaserCutter) page on their wiki, as does Adafruit on http://www.ladyada.net/library/laser/index.html their wiki (which includes details on etching iPods, laptops, etc. although their cutter is an Epilog, so isn't directly comparable)

There's an excellent library of different materials and how well they cut at http://www.cutlasercut.com/laser-cutting-materials-laser-engraving-materials and another (including mention of some which are no-go for cutting, like PVC) at http://www.lasercuttingshapes.com/page/materials

There's been a bit of discussion about laser-cutting rubber stamps, so http://wiki.nottinghack.org.uk/wiki/Laser_Stamps might be of interest.  The Epilog "how to cut rubber stamps" instructions talk about using a special driver that means you etch stuff with \_/ sort of profile rather than |_| profile, but it's not clear how essential that is.

If buying laminate acrylic (to allow you to etch through one colour to expose a different colour), Hobarts gave these instructions on working out which kind you need:

 * White on black - Here you engrave away the surface to reveal black underneath. Therefore your sign will be white with black lettering.
 * Black on white - The opposite to the above. Here you engrave away the surface to reveal white underneath. Therefore your sign will be black with white lettering.
For 1.5mm laminate, need really low power.  Maybe speed of 200 to etch, with low power.  Probably something like speed 25, power 40 for cutting.

For etching acrylic, light etching is better, and if you use cast acrylic you should get a nice white etch.  Blue film on the acrylic usually means it's extruded, whereas white film (or Perspex labelling) means it's cast.

If you're wanting to make a box, then http://boxmaker.rahulbotics.com/ makes generating the drawings much easier.

## "Do Not Cut" Materials
You can not cut vinyl on a laser cutter as it releases chlorine gas which is both noxious and corrosive so is dangerous to inhale and seriously damages the laser cutter. You also can not cut metal on our particular laser cutter as it is not powerful enough and reflects the beam, damaging the cutter.

http://hackaday.com/2015/03/14/how-to-identify-plastics-before-laser-cutting-them/ has some instructions on how to perform a hot-wire test to check what an unidentified material contains to see if it's unsafe to cut.

## Cleaning
There are three mirrors to clean outside the focusing head, and one mirror and a lens on the focusing head.

Pour a bit of alcohol into the cap, then dip the cotton bud into it (doesn't need to be very wet) and wipe (not particularly hard) the mirrors to clean them.

For the focusing head, loosen the screw on top, turn the retaining clip round and tighten the screw up again when it's out of the way. With a blob of blu-tak, remove the mirror and clean it, then replace it and fasten it in with the retaining clip

Removing the lens: Loosen the screw holding on the air nozzle, and carefully remove that. Then unscrew the lens holder - if the lens doesn't come away with it, remove the mirror and gently push the lens down from above with a cotton bud. Clean with a cotton bud and alcohol

To clean the bed, remove it and soak overnight in Oxy Clean (the powder cleaner that comes in an blue(?) bottle)

## Adjusting
#### Optics 
 * You shouldn't need to adjust the tube mirror ever.
 * If you're having problems where it cuts fine to the left-hand side, but not the right, it's more likely to be the second mirror.
 * The third mirror (the moving one) is just to reflect the beam 90 degrees over to the final mirror, so getting the beam into the centre isn't essential - just needs to be in the same place at either end of its travel.
 * If the cutting problems are front to back, then it's the third, moving mirror that needs adjusting.
 * Test on perspex as it's a much more stable material.  6-8 speed should cut 3mm
 * If adjusting focus (as it can affect things at times), only need to change by 1mm or so either side
#### Levelling the Bed
If the four screw threads which raise and lower the bed get out of sync then it's possible for the bed to end up skew and jammed.  The best way (found so far) to fix it is to use the callipers to measure the heights of the bed at each screw thread in order to work out which one(s) need adjusting, and then using pliers (gripping the top cm of the thread as that isn't used in general operation) to either stall three of the threads while adjusting the "main" thread, or multiple sets of pliers to stall relevant threads while adjusting other threads manually with the pliers.

## Configuration
Config is set in the laser cutter software: File → Bed Settings. However, to pass those changes through to the laser cutter it's self (i.e. to set auto-datum on/off) you need to download any revised configuration to the cutter motherboard by using [DownLoad] → [Download CFG].

## User Guide
(Thanks to Becka Lawson for writing this after her visit to DoES)

## Turning on and preparing the laser cutter
Turn key (on the right side of the machine) to start laser cutter - it makes a lot of noise so you'll know when it's on. Leave for 5 min to warm up. If it beeps press escape to reset.

Open window to vent. There is a black bin with a lid on it to the left of the machine; DO NOT put any rubbish in here as it is to do with ventilating the fumes from the machine. Hang the white ventilation tube out of the window, ensuring it faces upwards.

Pick material (offcuts under machine or buy stuff) from the drawers beneath the machine. The top drawer contains offcuts from previous projects – useful if you are just experimenting with ideas. Materials are also available for purchase, but you are welcome to bring your own if you wish. Place material (eg acrylic or plywood) on bed, metal mesh inside the machine (open lid right up). The maximum thickness that the small laser cutter can cut is 5mm.

To move the laser head, you press the arrows surrounding the Z button on the laser cutter (doesn't always work, hold down for a bit to get it to move and before this works you might need to hit escape to clear selections - should have 4 lines on display, top line "File LASER" when it is ready to move).

Set the laser focus by moving the laser head (the part that points down) to somewhere clearly visible and DIRECTLY ABOVE THE MATERIAL (as you need the laser focus to be on the correct height for the material that you are cutting) then place the brown plastic square that says "ruler" (which should be hanging on screw on front of the laser cutter) vertically on top of material. Adjust the bed so the TOP of the 'ruler' is level with the top of the flat  piece of metal perpendicular to the head of the laser head (which is the bit with the yellow warning about the laser). If this needs adjusting use the small tool (attached to the power key by a green cable-tie) to rotate the nut on the bottom right of the metal tray (there are 4 bolts on each side of the bed holding it together) so the whole tray goes up or down. You might need to rotate it around several times, it's just mechanical. **You MUST remember to remove the ruler when you are satisfied that the material is at the correct height for the laser – do NOT leave it in the machine!**

## Inkscape Files
Easiest to create your drawings using Inkscape. Use 0.1mm line thicknesses throughout. Make sure that, at a minimum, lines to be cut are coloured differently to lines that are to be engraved as you'll need to use different speed and power settings for these. Colour nearby parts in different colours so that the laser doesn't overheat the plastic and start burning when it tries to cut lots of lines near to each other (the Laser Systems software cuts each colour in turn, use as many colours as you need).

If you have text that you want to engrave or cut, remember that it must be transformed into an object. In Inkscape, this is done by highlighting your text and clicking path>path to object. Note these objects may then not be "watertight" so need to correct for this by smoothing in the Laser Systems software, see later.

## Using the laser cutting software
Transfer your Inkscape file to the local pc (password bubblino) using Dropbox or Skybox etc or create the file on the local PC itself. Change file to dxf in Inkscape (or maybe go from Inkscape to Corel then to dxf, this might work better). Open laser cutter software (Laser Systems 5.3) which crashes a lot (maybe try switching off the laser cutter and on again to get it going) by clicking on the blue "spark" icon on the taskbar. To open your document in Laser Systems, go to **File-Import** (NOT File-Open) and select your dxf document. The Laser Systems software crashes a lot, so don't worry if it doesn't import your file first time. You may have to close and reopen the software several times – ensuring that your drawing file isn't open anywhere else on the PC seems to help! However, it is just temperamental.

Check your file still looks OK - some extra lines may have appeared that weren't visible on your Inkscape file (on hidden layers) so delete them. More subtly, if size matters double check it is still the correct size because the Inkscape to dxf conversion often seems to mess with the size. If the size has changed then select all of your drawing and use the left side graph/ruler icon which tells you the current width and height in mm and change these to whatever it should be (go back to your Inkscape file, select all and check size).

The black rectangle (probably in the bottom left relative to your drawing) shows the maximum extent of the laser cutter bed. Drag your drawing so it is on top of this rectangle. If your drawing is bigger than the bed then you'll have to rescale it so it fits inside.

Set the speed and power settings  for each line (see box on top right) are dependent on which material you are using - what it is and how thick it is - see the DOES wiki wiki.doesliverpool.com/LaserCutter for settings other people have used. There is also a whiteboard behind the main door with suggested speed and power settings,  e.g. cutting 3mm acrylic is 7/50 and cutting 5mm acrylic can be cut at 4/50 (speed/power) and can be engraved at 220/20. Engraving requires higher speed and lower power. There is rarely any need to increase the power above 50. Corner speed may be irrelevant for acrylic, however may matter for less durable materials such as cardboard (where I think you want it to be slower).

Order the lines in the order you want them to be cut (so can select and move the lines up and down, again top right box) - the top line here is the one cut first. Do the engraved lines FIRST because these don't go right through the material so nothing should move when these are cut. Sometimes when you cut right through the part will fall down a bit so any subsequent cuts might not be perfectly aligned.

## Send file to laser cutter
To send the image to the laser printer, click DOWNLOAD near the bottom right of the Laser Systems screen. Click “Del All” to delete the previous project sent for cutting, then click “Download Current” to send your document to the laser printer. Once all the boxes that appear disappear, the document has been sent! If any error messages pop up concerning engraving and polylines, just click OK to get it to finish the download then you need to go back to the file on the pc in Laser Systems and select all the text (which is the bit that will have holes in) and go to top menu, Tools - Unite Lines with default tolerance and it will connect all lines then resend to printer. Hopefully this time around it won't give you any error messages.

## Place acrylic and set laser cutter head position 
Might be best to put the acrylic right against the edge of the bed if your drawing has a straight line. The rectangle on the PC screen is not oriented the same way as the bed of the laser cutter, the mesh bed is orientated 90 degrees to the left (ACW) relative to the screen. To get the laser positioned to the top left corner of the rectangle on the screen, move the laser cutter head to the bottom left corner of your material (is the nearest corner on the left relative to yourself). Press the arrows on the laser cutter next to Z button to move the head so is EXACTLY in the corner where you want it to start cutting and press escape to get out.  It helps if you put the material in roughly the right place to start with. You can't move the laser head off the bed so don't worry about going too far.

Now press "test" and the laser head will move in a rectangle to show you the extent of the area that will be cut (this can only be done after you have downloaded your file to the laser cutter; before that point it will show you the extent of the previous file) so you can check if it falls out of area (ie off the material). If necessary readjust the position of the head again (use the arrows as before, if it beeps then just press escape) and/or change the size of your drawing so it will fit onto the acrylic.

## Start cutting! 
When ready close the lid (it won't cut if it is open) then press the start button (start/pause next to test button) to start cutting.

You must stay by the laser cutter and keep checking to make sure it doesn't catch fire - if it does press **pause** (and you can open lid to blow out any flames). Do NOT press stop otherwise it will start again from scratch. If necessary use the emergency stop button. There should be an internal light so you can see inside but the bulb currently seems bust (button next to emergency button).
