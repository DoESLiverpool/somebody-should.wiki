![Rose](./img/tools/rose.png) ![Violet](./img/tools/violet.png)

| Nickname | Make | Model | Where | Manual | Issue Tracker | Status |
| -------- | ---- | ----- | ----- | ------ | ------------- | ------ |
| "Rose" | [Beijing Tiertime Technology Co., Ltd.](http://www.tiertime.com/products/desktop_3d_printer) | UP Plus 2 | Workshop | [PDF](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/Manuals/UP%20Plus%202%20users%204.6.5.pdf) | [Tool: 3D Printer - UP3 (Rose)](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%203D%20Printer%20-%20UP3%20%28Rose%29) | TBC |
| "Violet" | [Beijing Tiertime Technology Co., Ltd.](http://www.tiertime.com/products/desktop_3d_printer) | UP Plus 2 | Workshop | [PDF](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/Manuals/UP%20Plus%202%20users%204.6.5.pdf) | [Tool: 3D Printer - UP3 (Violet)](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%203D%20Printer%20-%20UP3%20%28Violet%29) | TBC |

# Overview

These machines print physical 3D objects, making them ideal for prototyping product designs.

### How it works

_TO-DO_

### Specifications

* **Build Volume:** 140mm (W) × 140mm (H) × 135mm (D) (5.5” × 5.5” × 5.3”)
* **Layer Thickness:** 0.15, 0.20, 0.25, 0.30, 0.35, 0.40mm
* **Supported Printing Material:** ABS, ABS+ and PLA; for best results use ABS or ABS+
* **Supported File Formats:** STL, UP3

### What you'll need

1. A 3D model
    * _TO-DO_
2. Printer filament
    * We have spools of several common types of filament in the workshop:
        * We charge based on the length and type of filament used
        * If you've used up a reel of filament, or want more colours, [create an issue](https://github.com/DoESLiverpool/somebody-should/issues/new) to let us know so we can order some
    * Or, you can buy your own filament and bring it with you to the workshop:
        * Use 2.85mm PLA filament (it's often listed as 3mm on websites)
        * A good supplier is [Faberdashery](http://www.faberdashery.co.uk/products-page/).

> Filament can come on a coil, rather than a roll, so you will need to roll it up on one of the empty spools before you can use it. Take care not to get everything tangled by looping the coil on a broomstick, and wind it as tightly as you can. Recommended also to stand the spool on a heated bed of the printer for ten-twenty minutes to adapt it the tighter curvature so it doesn't spring loose when you feed it into the machine. 

# Using the machine

To operate them from Windows or MacOS go to [pp3dp.com](http://www.pp3dp.com/) and follow the Support link there to install the software.  Then run the UP software and plug the USB cable into your computer.  

Go to "Maintenance" -> "Initialize" to so the printer finds its reference point.  

Drag and drop an STL file into the window and position it on the bed.  

Go to "3D Print" -> "Print" (leave all settings alone) to slice and download the shape to print.  The time to completion is pretty accurate.  

# Minimising waste

### Use less resources

* Avoid: Don't print useless stuff.
* Reduce: Does a solid object need to be solid inside? Often it doesn't - a hollow object will use up less filament.
* Recycle: Depending on the plastic used, it can go in the recycling bins near the kitchen.
* Disposal: If all else fails, put waste in the workshop bin

_It would be nice if we could create a [Precious Plastic](https://preciousplastic.com/en/) recycling system._

# Troubleshooting

### The print is curling up off the bed

Set the platform to pre-heat:

* From menu: `3D Print` > `Preheat platform`
* Before you print, you should get the temperature of the platform as close to 110&deg;C as possible.
* Using the a cover (upside-down box) will help, but you'll probably still only get it to around 105&deg;C
* Follow the instructions in the UP Plus 2 user manual (see link at top of this page)

### Printing from Linux

Use a Virtualbox VM with Windows installed on it. Before the Windows version will see the printer, you'll have to enable USB sharing:

* Install the UP Plus 2 software and drivers the same as you would for a normal Windows install
* Install the [Virtualbox Extension Pack](https://www.virtualbox.org/wiki/Downloads Oracle VM) so you can use USB 2.0
* Add yourself to the vboxusers group so that Virtualbox has access to the USB devices: `sudo usermod -aG vboxusers <your username>`
* Reboot your computer to ensure changes are applied fully
* In the settings for the Virtualbox VM, enable `USB Controller` and `USB 2.0 (EHCI) Controller`
* Either add a USB device filter to pass through all devices, or add one for the UP Plus 2 specifically (it will need to be plugged in to show up for that)

### It's run out of filament

Obviously, from time to time our filament will run out - either that, or you might want a particular colour. If you want to purchase filament, you can do so from [3dfilaprint](http://3dfilaprint.com/).

# Maintenance

_TO-DO_

# See also

_TO-DO_