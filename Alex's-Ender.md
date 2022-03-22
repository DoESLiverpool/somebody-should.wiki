![resized-image-Promo](https://user-images.githubusercontent.com/94469375/159513696-b870726d-ca39-4178-8402-81557211853e.jpeg)

Quick links: [[Usage|Alex's-Ender#using the machine]] • [[Troubleshooting|Alex's-Ender#troubleshooting]] • [[Maintenance|Alex's-Ender#maintenance]]

| Nickname | Make | Model | Where | Manual | Issue Tracker | Status |
| -------- | ---- | ----- | ----- | ------ | ------------- | ------ |
| TBD | Creality | [Ender 3](https://www.creality.com/goods-detail/ender-3-3d-printer) | [[Workshop\|Rooms#main-room]] | TBD | [Tool: 3D Printer - Alex's Ender 3](https://github.com/DoESLiverpool/somebody-should/issues?q=is%3Aissue+is%3Aopen+label%3A%22Tool%3A+3D+Printer+-+Alex%27s+Ender+3%22) | TBC |

![Class Green Equipment](./img/risk/class-green.png)

See [full safety information below](#safety-precautions)

# Overview

The 3D printer is driven using Octoprint.  Connect to that by going to [http://alex-ender3.local](http://alex-ender3.local) or [http://10.0.50.3](http://10.0.50.3), rather then the IP address listed on the sticker on it.

The config for the Marlin firmware on it is stored in https://github.com/DoESLiverpool/marlinconfigs/

### Specifications

_TO-DO_

* **Build Volume:** 220mm (W) × 220mm (H) × 250mm (D) (??” × ??” × ??”)
* **Layer resolution:** ?? 0.15, 0.20, 0.25, 0.30, 0.35, 0.40mm
* **Print speed:** ?
* **Travel speed:** ?
* **Filament diameter:** 1.75 mm
* **Nozzle diameter:** ?
* **Operating nozzle temperature:** ? - ?°C
* **Operating heated bed temperature:** ?
* **Printing technology:** Melted Extrusion Manufacturing (MEM)
* **Supported Printing Material:** ABS, ABS+ and PLA; for best results use PLA
* **Supported File Formats:** [STL](https://en.wikipedia.org/wiki/STL_(file_format))

# Using the machine

To use this machine, you'll need to:

* Follow safety precautions
* Design 3D object
* Convert to G-Code
* Set printer filament
* Print the object

Let's get started...

### Safety precautions

This is a consumer-oriented machine, so it's very safe to use. Just be careful of the "hot end" that does the printing, it gets... hot.

![Class Green Equipment](./img/risk/class-green.png)

* [[Workshop Safety]]

_TO-DO_

### Hints & tips

At present the bed level is a touch too close to the nozzle.  @amcewen has found that setting the first layer thickness to 0.3mm in Cura is a good workaround.

Printing...
 * **PETG** Start with the default PETG settings in Cura, but adjust the extruder temperature to 246&deg;C and set the speed to 30mm/s.  Use blue painter's tape on the bed so that it doesn't come adrift while printing.

_TO-DO_

# Troubleshooting

If the advice below doesn't solve the problem, please [create a new issue](https://ultimaker.com/en/resources) to let us know.

_TO-DO_

# Maintenance

* If the machine is broken or needs maintenance, create an issue in the issue tracker (link in _Troubleshooting_ above)
    * Label the issue: `Tool: 3D Printer - Alex's Ender 3`
    * If broken, add `Broken` label (this triggers various systems to flag the machine unavailable)
    * If maintenance required, add `Maintenance` label (the machine is working, but needs TLC)
    * If parts need purchasing, add `Shopping` label
* Spare parts are kept in a box in the 3D printer supplies cupboard underneath the printers. 
* Consumables: [[Materials: 3D Printer Filament]]

# See also

* [Wikipedia: 3D Printing](https://en.wikipedia.org/wiki/3D_printing)
* Tool: 3D Printer - Ultimaker 2