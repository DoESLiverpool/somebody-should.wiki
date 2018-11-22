# Overview

For details about this machine's status, see [the issues list](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20CNC%20Mill%20-%20Kinetic%20NC).

In the "metal work" room in DoES is a CNCStep CNC router with a 720x420mm bed.

![CNCStep router in situ](https://cl.ly/3t1A062a320Q/IMG_0416.jpg)

This machine is dangerous, please don't use unless you have been trained.

# Equipment

In the metal room you will find:

* The CNC Router
* One PC connected to the CNC Router with the KinetiC-NC software to drive it
* One PC running Fusion 360 to let you design and generate g-code files

The PCs have their own keyboard/mouse, but share a single monitor via a KVM. To switch between them press, one after another, ctrl-ctrl-1 or ctrl-ctrl-2. On the desktop of the PC connected to the CNC Router you will find instructions on how to drive the CNC Router.

In Fusion 360 you will find that it is set to use the correct KinetiC-NC post processor. The generated NC files should be saved to the Z: drive which is shared with the PC connected to the CNC Router. This KinetiC-NC post processor is not yet available as part of Fusion 360, but you can find it on the DoES [CNCStep project](https://github.com/DoESLiverpool/CNCStep).

The milling motor is a Suhner UAD 30-RF 1050W unit. In the desk draw you will find a series of bits and collets. Currently we have a 8mm, 6mm, and 1/8" collets in stock. Please note the 6mm collet WILL NOT accept 6.35mm (1/4") bits. The type of collet is a DIN6388 EOC8 or DIN6388 Type 401E.

# Usage notes

To power on the CNC router use the switch on the control box that sits atop the unit. It looks like this:

![The CNCStep control unit.](https://cl.ly/323r2n2A0z0y/IMG_0413.jpg)

Note that the controller will start and stop the spindle, you do not need to touch that. However you will need to set the speed of the spindle appropriate for the task you're doing. There is a list of suggested spindle speeds maintained on the machine with the KinetiC-NC software installed.

The latest instructions for using the KinetiC-NC software are printed out next to the PC, and on the desktop as a Word document.

In the back left of the unit is the depth set puck. Ensure that the button on top of the puck is below the bit before you run the z0 set macro. The puck on this machine looks like this:

![The z0 puck for the CNC Router](https://cl.ly/2b2J380s063F/IMG_0417.jpg)

# Links

* [DoES CNCStep project page](https://github.com/DoESLiverpool/CNCStep) - file issues here!
* [The CNC Router](https://www.cnc-step.com/cnc-router/)
* [The milling motor](https://www.cnc-step.com/milling-motor-suhner/)
* [The collet set](https://www.cnc-step.com/collet-kit-kress/)
* [KinetiC-NC software](https://www.cnc-step.com/cnc-software/kinetic-nc-cnc-control-software/)