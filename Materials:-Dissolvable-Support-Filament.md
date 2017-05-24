Dissolvable filaments allow you to 3D print more complex objects, but you'll need a dual-extruder to use them:

* One extruder is devoted to your primary printing material (eg. PLA or ABS)
* The other is devoted to the dissolvable support material (eg. PVA or HIPS)

## PVA

PVA (Polyvinyl Alcohol) is primarily used as a support for PLA. When placed in water, the PVA will dissolve away leaving just the PLA.

But... It's a bit of a nightmare to work with:

* It absorbs moisture from the air
    * Keep in a sealed airtight bag, ideally with some silica gel desiccant, when not in use
* It has somewhat erratic extrusion
    * Lots of experimentation is required to get it working well with your printer
    * There is lots of variation between different brands of PVA
    * Increasing extrusion rate (and, consequently, retraction rate) often helps
* It's very sensitive to changes in temperature
    * You might need to open the 3D printer enclosure to reduce ambient temperature
    * Do NOT use internal cooling fan
* It doesn't adhere to print beds very well
    * Use glue, hairspray and/or heated bed to improve adhesion
* It doesn't adhere to PLA very well
    * If using rafts, print them in PVA rather than PLA

If you can find the settings sweet spot for it, however, you'll be able to create some spectacular PLA objects.

## HIPS

HIPS (High Impact Polystyrene) and is similar to, and designed for use with, ABS. When placed in a solution of Limonene, the HIPS will dissolve away leaving just the ABS.

While it's much easier to work with than PVA, it can't be used with filaments that are affected by Limonene - such as PLA.

## Alternatives

You can often avoid the need for overhang supports by making your overhangs incline at >45&deg; angle - modern slicers and printers are usually able to handle those without the need for supports.

Some other filament types can be dissolved, but often require nasty chemicals - here's a summary of the methods I'm aware of:

* `PVA` dissolves in `Water`
* `HIPS` dissolves in `D-limonene`
* `ABS` dissolves in `Acetone`
* `PLA` partly dissolves in `Ethyl Acetate`, fully dissolves in `Weld-On #5`

There are other ways to create 3D objects - such as CNC milling machines, SLA printers, etc.