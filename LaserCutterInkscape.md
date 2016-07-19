Inkscape is designed for drawing things, it isn't a 2d cad package, but it seems to do the job.

## Exporting

### Might Work
When saving a file for use with lasercutting, use dxf R13 format [Desktop Cutting Plotter (AutoCAD DXF R14)] and use the following setting:

Uncheck "...ROBO-Master..."

Check "...LWPOLYLINE..."

But remember to save the main file in Inkscapes SVG format.

### Works Better
Save the file as an EPS, and then convert it to DXF by either:

 * Using the version of Corel Draw on Sophia's computer
 * Using _pstoedit_ as detailed in https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Other_2D_formats

### Grids
it may be useful to set a grid at the same spacing as the material is thick, this allows joints to be made more easily.

to do this go

File>Document properties>Grids

The grid may be hidden via:

View>grid

### Useful tools
To draw lines use the Bezier tool (shift+F6) or 2 below the spiral tool on the main toolbar.

Paths may be split/broken into separate paths so part may be moved/deleted etc by using the edit paths tool (F2) or second on the toolbar, select a single node and press shift+b.Although this seems to sometimes create "compound paths" that need to be separated using Ctrl+Shift+K.

Duplicate objects by selecting and pressing shift+D

Object>transform (Shift+Ctrl+m) can resize objects predictably.

Change the fill and stroke mode (to no fill and black stroke) by right clicking on the colour bar at the bottom.

### Handy Extensions

 * The [Eggbot software](http://code.google.com/p/eggbotcode/) has some nice extensions for Inkscape with CNC output - e.g. the Hershey text extension provides some new fonts which draw the font as a stroke rather than in the fill
 * https://github.com/hellerbarde/inkscape-boxmaker - a tabbed box generator extension
 * http://boxmaker.rahulbotics.com/ - another tabbed box generator (not Inkscape-specific)
 * Not an extension as such, but http://www.cambam.co.uk/forum/index.php?topic=1557.0 has a nice collection of single stroke fonts
 * https://github.com/Neon22/inkscape-jigsaw - an extension to create jigsaw puzzles and pieces
