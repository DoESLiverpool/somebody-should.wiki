_**This machine is dangerous, please do not use unless you know what you are doing.**_

In the Metal Work room is a [CNC-Step Router](https://www.cnc-step.com/cnc-router/) Type S720 T with a 720x420mm bed, 110m Z-axis travel.  The spindle is a [Suhner UAD 30-RF 1050W](https://www.cnc-step.com/milling-motor-suhner/) unit.  For latest news about its status, see [the issues list](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20CNC%20Mill%20-%20Kinetic%20NC).

The computer beside the machine is integral to the system because it interfaces to the [KinetiC-NC](https://www.cnc-step.com/cnc-software/kinetic-nc-cnc-control-software/) controller which drives all the motors.  

To make it work, turn it on at the switch on the box, log on to the computer, open the KinetiC-NC software and go to the "Jog" panel where there are controls to move it left-right-up-down at various speeds.  You can load in NC code and run it.  The controller turns the spindle on and off, but does not control its speed -- you need to set that on a dial on the side of the spindle.   

## Accessories

### Collets
We have three: 1/4inch, 8mm, 1/8inch.  It takes two spanners to bot the collet it (one on the nut and one on the spindle).  You must tighten the collet up enough so it doesn't fly out and get damaged.  You must use the correct collet size for the bit or it will jam.  

The type of collet is a DIN6388 EOC8 or DIN6388 Type 401E.  We are investigating if replacements can bought from [CNC-Plus](https://cnc-plus.de/en/Collets---Clamping-Nuts/Collets-for-Kress-and-AW-FSE-Milling-Spindle-Motors-.html) at 15Euros each.  

### Milling bits

These are scattered over the place and not well organized.  
https://github.com/goatchurchprime/transition-CAM/blob/master/feedsandspeeds.ipynb

## Clamping
The most common method is to drill holes in the part and screw it down to the sacrificial bed.  

This is sometimes a problem with thin flexible material that is pulled in the middle by the direction of the flukes of the cutter. 

## Tool length zeroing
There is a touch probe block that can be re positioned and tested using a macro available in the KinetiC-NC software.  Sometimes zeroing is done by eye and trapping a piece of paper against the bed.  

There are different conventions of either setting the zero to the top of the stock and milling into the negative Z, or setting it to base of the stock.  There button on the right that zeroes each of the three axes individually to where it is currently situated.  Watch out for the G53 and G43 modes.  The controller has many different offset modes. 

## Software

Software to generate CNC toolpaths (aka G-Code) is not universal.  Fusion 360 and FreeCAD are both installed on the same computer as the controller for convenience.  The software that came with the machine [Construcam-3D](https://www.cnc-step.com/cnc-software/cad-cam/) was not popular.  For any CAM software you need a post-processor made for the machine to generate the G-code that it accepts.  

### Fusion 360
We have an educational install, and it's able to make 


# Usage notes

![CNCStep router in situ](https://cl.ly/3t1A062a320Q/IMG_0416.jpg)


To power on the CNC router use the switch on the control box that sits atop the unit. It looks like this:

![The CNCStep control unit.](https://cl.ly/323r2n2A0z0y/IMG_0413.jpg)

Note that the controller will start and stop the spindle, you do not need to touch that. However you will need to set the speed of the spindle appropriate for the task you're doing. There is a list of suggested spindle speeds maintained on the machine with the KinetiC-NC software installed.

The latest instructions for using the KinetiC-NC software are printed out next to the PC, and on the desktop as a Word document.

In the back left of the unit is the depth set puck. Ensure that the button on top of the puck is below the bit before you run the z0 set macro. The puck on this machine looks like this:

![The z0 puck for the CNC Router](https://cl.ly/2b2J380s063F/IMG_0417.jpg)

# Links

* [DoES CNCStep project page](https://github.com/DoESLiverpool/CNCStep) - file issues here!
* [The CNC Router](https://www.cnc-step.com/cnc-router/)
