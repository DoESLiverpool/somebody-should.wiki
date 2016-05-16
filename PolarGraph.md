# DRBO PolarGraph

The slightly strange drawing machine hanging on the wall is a [DRBO PolarGraph](http://stuartchilds.com/drbo/).

# Issues tracking

... Is here: https://github.com/DoESLiverpool/Tosca/issues


## Instructions for using it
 
 * Installing the software.  Either:
  * Follow the instructions from http://www.instructables.com/id/Polargraph-Drawing-Machine/step11/Controller-software-install/ 
  (particularly on Windows and Mac, where there are pre-built binaries)
  * Or...
   1. Install Processing
   1. Download the source and unpack it somewhere
   1. Copy the Processing Libraries into the relevant location for your Processing install (by default it's in your sketchbook folder in a sub-directory you create called "libraries")
   1. Rename the source folder in either applications.windows32 or applications.macosx (whichever you think is closer to your system, but it shouldn't matter) to "polargraphcontroller"
   1. Start Processing
   1. Open the polargraphcontroller.pde from inside the polargraphcontroller folder that you just renamed
   1. Run it.
  * Use the DoES Samsung Netbook, which already has it installed.

 * Using the software
  * Follow the steps from http://www.instructables.com/id/Polargraph-Drawing-Machine/step18/Finish-configuring-your-controller/ 
  using the page size, etc. from below

## Tips and Tricks 

 * If you find that the buttons on the controller software don't seem to do anything, or if they seem to drag the buttons around the screen, 
 try pressing the Alt key and trying again.  If you Alt-Tab to a different application it seems to get the UI in a weird state, 
 and you have to hit Alt again to reset it.
 * If the images are skewed, check the machine size, etc.

## Sizing 

The size should be downloaded from the Polargraph's Arduino, but in case it's not, these are the important settings (as tested on Polargraph v1.2.5)

|      A    |   B      |
|-----------|----------|
| Machine Width (on the whiteboard) | 1180 |
| Machine Height (on the whiteboard) | 880 |
| Page Width (Openlabs poster) | 840 |
| Page Height (Openlabs poster) | 590 |
| Page Pos X (Openlabs poster) | 177 |
| Page Pos Y (Openlabs poster) | 180 |
| mm per rev | 91 |
| Steps per rev | 200 |
| Step multiplier | 8?  Maybe needs to be 16 (that was what it was set to before I started playing with it recently) |

TODO: Add the settings for the speed, etc., and machine size and suggested page size
