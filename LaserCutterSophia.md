## DoES "Sophia the Smaller Laser Cutter" Information

We have two laser cutters.  The information below is for the smaller laser cutter (Sophia the smaller red one), which will be the laser most people use.  The larger laser (Gerald the Gigantic) has a £2 surcharge to cover costs, and should only be used when your project needs the greater size and power.  See [[LaserCutterGerald]] for details on the larger laser cutter.  There is also a [[Sticky Label printer]] on the same computer for general use.

### Booking
See [[LaserCutting]] for details on how to book Sophia. 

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

##### For each cut
  1. Make sure layers are in the correct order, i.e. etching before cutting
  1. Make sure you have specified the correct settings for each layer: cut vs engrave, and power & speed settings.
  1. Place material in laser cutter and then **focus laser**, top of "ruler" should be level with flat metal part of laser head.
  1. **REMOVE BED ADJUSTMENT TOOL** 
  1. _**CHECK TO MAKE SURE THAT YOU REMOVED BED ADJUSTMENT TOOL**_
  1. Check that you've set the Laser Origin (blue diamond/dot on the screen around t to the place you expect. TOP-LEFT is usually set: Observe the TOP and LEFT labels on Sophia's bed so you can predict where it will cut from.
  1. Click "Download" in software, "Delete All" and "Download Current"
  1. Click "Test" button to make sure your cut will fit on your material.
  1. Close lid
  1. Press Start to start cutting.

A more detailed [[UserGuideSophia]].

Some [[LaserCutterTraining]] information.

There is a separate page on [[LaserCutterInkscape]].

## Materials
For power and speed settings for materials cut on Sophia see [[CutEtchSettingsSophia]]  
General details of materials suitable for laser cutting and suppliers are listed in [[LaserMaterials]].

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
  * Generally you have placed the origin in the wrong place in **Immediate mode** or the artwork is bigger than the work area. (Note that someone else may have changed the origin from where you expect it to be)
 * Won't seem to Datum properly; head plate continues past Datum point and makes grinding noise.
  * Hit stop and check the metal bar at the back end of the mirror/cut head plate clears the screw at the top of the bed in the top-left corner; if it hits or scrapes the screw it wont hit the datum point. A gentle bend upwards should allow it to clear the screw.
 * If a dxf file or folder path contains non-ascii characters, the import process may fail silently, i.e. when importing, the file will appear to open, but no cutting shapes appear. Renaming the offending file/folder will fix the issue. 

## Maintenance
For maintenance notes see [[MaintenanceSophia]]

