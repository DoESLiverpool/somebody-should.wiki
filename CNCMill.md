![Proxxon MICRO miller MF 70](./img/tools/proxxon-cnc.png)

| Nickname | Make | Model | Where | Manual | Issue Tracker | Status |
| -------- | ---- | ----- | ----- | ------ | ------------- | ------ |
| | [Proxxon Gmbh](http://www.proxxon.com/en/micromot/lathe_and_milling_systems.php) | MICRO miller MF 70 | [[Workshop\|Rooms]] | [PDF](https://github.com/DoESLiverpool/somewhere-safe/blob/master/Workshop/Manuals/Proxxon%20MICRO%20miller%20MF%2070.pdf) | [Tool: CNC Mill - Proxxon](https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20CNC%20Mill%20-%20Proxxon) | TBC |
| |CNC-Step | High-Z 720 | (All set up but operating instructions are a work in progress) |

![Class Orange Equipment](./img/risk/class-orange.png)
![Do not leave unattended](./img/risk/do-not-leave-unattended.png)
![Wear eye protection](./img/risk/wear-eye-protection.png)
![Wear ear protection](./img/risk/wear-ear-protection.png)
![No loose clothing/hair](./img/risk/no-loose-clothing.png)
![No lone working](./img/risk/no-lone-working.png)

See [full safety information below](#safety-precautions)

# Overview

This machine is used for [milling](https://en.wikipedia.org/wiki/Milling_\(machining\)), a process whereby a rotating drill bit is used to remove material from a solid object.

It has a special skill: You can use it to mill PCBs, see [[MillingPrintedCircuitBoardsOnTheProxxon]].

The [ugraded](https://github.com/DoESLiverpool/somebody-should/issues/1338) firmware is Grbl V1.1, which has the capability of touch probing.  (We need to add a new wire for the probe from the base circuit board.)

Try using https://github.com/vlachoudis/bCNC for managing the G-code uploading and bed levelling.


### How it works

Whereas a 3D printer starts with nothing and iteratively adds stuff to get the desired object, a mill starts with a block of something and iteratively removes stuff to get the desired object. It uses the same 3D model file format as the Ultimaker 3D printers.

It's a bit more complex to use, however. For example, depending on the hardness of the material being milled, and the desired resolution of the milling, you have to manually choose a specific drill bit.

### Specifications

* Bed size: 92mm (X) x 83mm (Y) x ~70mm (Z)
* The Z height is only approximate; it depends on the length of your bit, height of the sacrificial bed, etc.

### History

The machine was donated by Martin Dunschen and Julian Todd, who had been using it to test some CNC software they developed. It was originally hooked up by parallel port to a PC running MS-DOS. There are some photos and a video of the original machine from [back in 2005](http://www.freesteel.co.uk/wpblog/2005/10/dusty-desktop/).

The machine has since been upgraded to facilitate [CNC milling](https://en.wikipedia.org/wiki/Milling_\(machining\)#Computer_numerical_control). For information on how we did that, see [[Proxxon Upgrade to CNC]].

# How to use it

https://github.com/DoESLiverpool/somebody-should/wiki/Proxxon-Upgrade-to-CNC ???

Yeah, good luck with that :)

### Safety precautions

The CNC Mill is a dangerous tool and poses serious risk of injury if improperly used or damaged.

![Class Orange Equipment](./img/risk/class-orange.png)

* [[Workshop Safety]]

### Reducing waste

* **Reduce:** Make your original block of material is as close to the dimensions of the desired 3D object as possible to reduce milling waste
* **Recycle:** Depending on the material being milled, it might be possible to recycle it in the recycle bins near the kitchen.
* **Disposal:** For any remaining waste, please put it in the workshop bin.

# Troubleshooting

?

# Maintenance

?

# See also

* [Understanding milling bits](http://blog.inventables.com/2014/07/milling-101-understanding-milling-bits.html)
* [How to approach CNC milling](http://lcamtuf.coredump.cx/gcnc/)
* [CNC router demystified](http://100kgarages.com/blog/2013/04/cnc-router-bits-demystified/)