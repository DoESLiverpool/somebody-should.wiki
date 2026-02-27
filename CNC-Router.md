![CNC-Step Router](https://user-images.githubusercontent.com/26458780/73422394-c4eb7080-4320-11ea-89c6-799d61044ed1.png)

Quick links: [[Usage|CNC-Router#using the machine]] • [[Troubleshooting|CNC-Router#troubleshooting]] • [[Maintenance|CNC-Router#maintenance]]

| Nickname | Make | Model | Where | Manual | Issue Tracker | Status |
| -------- | ---- | ----- | ----- | ------ | ------ | ------ |
|  | [CNC-Step Router](https://www.cnc-step.com/cnc-router/) | Type S720 T | [[CNC Workshop\|Rooms#metal-working-room]] | TBC | [Tool: CNC Mill - Kinetic NC](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20CNC%20Mill%20-%20Kinetic%20NC) | TBC |

![Class Red Equipment](./img/risk/class-red.png)
![Wear ear protection](./img/risk/wear-ear-protection.png)
![No loose clothing/hair](./img/risk/no-loose-clothing.png)
![Do not leave unattended](./img/risk/do-not-leave-unattended.png)
![No lone working](./img/risk/no-lone-working.png)

See [full safety information below](#safety-precautions)

# Overview

_** ⚠️  This machine is dangerous, DO NOT USE unless you have been trained in its use.**_

In the Metal Work room is a [CNC-Step Router](https://www.cnc-step.com/cnc-router/) Type S720 T with a 720x420mm bed, 110m Z-axis travel.  The spindle is a [Suhner UAD 30-RF 1050W](https://www.cnc-step.com/milling-motor-suhner/) unit.  For latest news about its status, see [the issues list](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20CNC%20Mill%20-%20Kinetic%20NC).

The computer beside the machine is integral to the system because it interfaces to the [KinetiC-NC](https://www.cnc-step.com/cnc-software/kinetic-nc-cnc-control-software/) controller which drives all the motors.  

To make the router work, turn the controller on with the red switch on the front of the box, log on to the computer, open the KinetiC-NC software and go to the "Jog" panel where there are controls to move it left-right-up-down at various speeds.  You can load in NC code and run it.  The controller turns the spindle on and off, but does not control its speed -- you need to set that on a dial on the side of the spindle.   

## Accessories

### Collets
We have three: 8mm, 6mm (slightly damaged), 3mm, 1/4inch, 1/8inch=3.175mm.  It takes two spanners to bot the collet it (one on the nut and one on the spindle).  You must tighten the collet up enough so it doesn't fly out and get damaged.  You must use the correct collet size for the bit or it will jam.  

### Milling bits

See the [[CNC tool crib]] for list and records.

## Clamping
The most common method is to drill holes in the part and screw it down to the sacrificial bed.  

This is sometimes a problem with thin flexible material that is pulled in the middle by the direction of the flukes of the cutter. 

## Tool length zeroing
There is a touch probe block that can be re positioned and tested using a macro available in the KinetiC-NC software.  Sometimes zeroing is done by eye and trapping a piece of paper against the bed.  

There are different conventions of either setting the zero to the top of the stock and milling into the negative Z, or setting it to base of the stock.  There button on the right that zeroes each of the three axes individually to where it is currently situated.  Watch out for the G53 and G43 modes.  The controller has many different offset modes. 

## Software

Software to generate CNC toolpaths (aka G-Code) is not universal.  Fusion 360 and FreeCAD are both installed on the same computer as the controller for convenience.  The software that came with the machine [Construcam-3D](https://www.cnc-step.com/cnc-software/cad-cam/) was not popular.  For any CAM software you need a post-processor made for the machine to generate the G-code that it accepts.  

The computer is connected to [the DoES freenas](https://github.com/DoESLiverpool/somebody-should/wiki/Digital-infrastructure#shared-storage) which you should use for sharing and transferring files from your own computer to save the hassle of memory sticks.

### Fusion 360
We have an educational install, and it's able to make toolpaths.  

Toolpaths are made using the manufacture workflow. [This post processor](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/CNCMill/kineticNC.CPS) must be used when exporting.

See [this guide](https://knowledge.autodesk.com/support/fusion-360/learn-explore/caas/sfdcarticles/sfdcarticles/How-to-add-a-Post-Processor-to-your-Personal-Posts-in-Fusion-360.html) for how to install post processors into fusion.

### FreeCAD

Our good friend [Jo Hinchcliffe](https://mastodon.social/@concretedog) has written an excellent guide to using Freecad.
[https://hackspace.raspberrypi.com/books/freecad](https://hackspace.raspberrypi.com/books/freecad)

Toolpaths are made using the Path workbench. A brief guide to creating a part from an SVG can be found at [https://github.com/DoESLiverpool/somebody-should/wiki/Freecad---CNC-toolpath-from-SVG](https://github.com/DoESLiverpool/somebody-should/wiki/Freecad---CNC-toolpath-from-SVG)   

~~There is a [Freecad post-processor](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/CNCMill/kineticnc_post.py) which you can use by adding to your Freecad macros folder.~~   
The Freecad [CAM workbench](https://wiki.freecad.org/CAM_Workbench) has KineticNCBeamicon2 post processor which largely works for this machine. NB If your version of FreeCAD is from before the implementation of [these fixes](https://blog.freecad.org/2025/09/10/wip-wednesday-10-september-2025/) you may see errors with a missing carriage return between M05 and M09 codes, this can be edited in the Kineticnc software.

# Using the machine

_TO-DO_
[English version manual for the Kinetic NC controller software (PDF)](https://www.cnc-step.com/wp-content/uplo
ads/2018-11-10-User-Manual-KinetiC-NC.pdf) 

#### NB: Details of the new Spindle motor can be found in this [issue](https://github.com/DoESLiverpool/somebody-should/issues/1921)


### Safety precautions

**This needs to be documented**

![Class Red Equipment](./img/risk/class-red.png)

* [[Workshop Safety]]

# Troubleshooting

If the advice below doesn't solve the problem, please [create a new issue](https://github.com/DoESLiverpool/somebody-should/issues/new) to let us know.

_TO-DO_

# Maintenance

* If the machine is broken or needs maintenance, create an issue in the issue tracker (link in _Troubleshooting_ above)
    * Label the issue: `Tool: CNC Mill - Kinetic NC`
    * If broken, add `Broken` label
    * If maintenance required, add `Maintenance` label
    * If parts or consumables need purchasing, add `Shopping` label

# See also

* For anyone having an issue with the CNC where adaptive clearing is leaving bits on contours. My situation was that the tool although was small enough to go through a gap was not.
The correct way to do this (Thanks Martin!!!)
Use adaptive clearing and in the passes section of 2D adaptive select stock to leave and choose a value to leave on your contours (for me 1mm was good).
Then remove the remaining material by using the 2D contour tool.

* Add useful links here
