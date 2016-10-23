## DoES "Sophia the Smaller Laser Cutter" Information

We have two laser cutters.  The information below is for the smaller laser cutter (Sophia the smaller), which will be the laser most people use.  The larger laser (Gerald the Gigantic) has a £2 surcharge to cover costs, and should only be used when your project needs the greater size and power.  See [[LaserCutterGerald]] for details on the larger laser cutter.

### [Booking](http://doesliverpool.com/laser-cutting-workshop/#calendar)
To book Sophia for a day / half day check availability in the [calendar](http://doesliverpool.com/laser-cutting-workshop/#calendar)
[Both](https://calendar.google.com/calendar/embed?height=600&;wkst=1&;bgcolor=%23FFFFFF&;src=doesliverpool.com_3a7t1mug53qbloackgno6u2mqk%40group.calendar.google.com&;color=%230F4B38&;src=doesliverpool.com_uf4b6b79iq6dd7to8rsm8egpgs%40group.calendar.google.com&;color=%236B3304&;ctz=Europe%2FLondon)
## General Info & Size 
The DoES Liverpool Laser Cutter is an [LS3040 from HPC Laser](http://hpclaser.co.uk/index.php?main_page=product_info&cPath=1&products_id=80)

The kerf (width of cut made by the laser) is 0.15mm (usually this doesn't make any difference, but it's handy to know).

The bed size is supposedly A3 but due to some "features" of its layout we can only fit specific sizes of material, this diagram illustrates:

![](https://raw.githubusercontent.com/wiki/DoESLiverpool/wiki/lasercut.png)

 * Resting on the outer edges does mean that the material is raised from the honeycomb by a very small amount
 * The posts holding the bed up mean that the bed is a fair bit smaller than it looks
 * This diagram shows the size of material that will fit on the bed. Please note that there are small areas on the lower and right area which the laser does not reach which are not displayed on the image above.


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

A more detailed [[UserGuideSophia]].

Some [[LaserCutterTraining]] information.

There is a separate page on [[LaserCutterInkscape]].

## "Do Not Cut" Materials
You can not cut vinyl on a laser cutter as it releases chlorine gas which is both noxious and corrosive so is dangerous to inhale and seriously damages the laser cutter. You also can not cut metal on our particular laser cutter as it is not powerful enough and reflects the beam, damaging the cutter.

http://hackaday.com/2015/03/14/how-to-identify-plastics-before-laser-cutting-them/ has some instructions on how to perform a hot-wire test to check what an unidentified material contains to see if it's unsafe to cut.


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
 * If a dxf file or folder path contains non-ascii characters, the import process may fail silently, i.e. when importing, the file will appear to open, but no cutting shapes appear. Renaming the offending file/folder will fix the issue. 

## Suppliers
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

## Maintenance
For maintenance notes see [[MaintenanceSophia]]

