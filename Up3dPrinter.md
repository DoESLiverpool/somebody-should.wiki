The easiest 3D printer to get started on is the **Up Plus 2**.  We have two of these at the moment (**Rose** and **Violet**).  Their build envelope is 140mm X 140mm x 135mm(height).  They can print ABS or PLA (although results are generally better with ABS).  

To operate them from Windows or MacOS go to [pp3dp.com](http://www.pp3dp.com/) and follow the Support link there to install the software.  Then run the UP software and plug the USB cable into your computer.  

Go to "Maintenance" -> "Initialize" to so the printer finds its reference point.  

Drag and drop an STL file into the window and position it on the bed.  

Go to "3D Print" -> "Print" (leave all settings alone) to slice and download the shape to print.  The time to completion is pretty accurate.  

### Problems

#### My print is curling up off the bed during printing.

Set the platform to pre-heat ("3D Print" -> "Preheat platform" in the menu).  Before you kick the print off you should get the temperature of the platform as close to 110&deg;C as you can.  Using the (upside-down box) cover will help that, but you'll probably still only get it to around 105&deg;C
 1. Follow the instructions in the UP Plus 2 user manual (which will have been installed at the same time as the software - find it from your Start menu)

#### I only have Linux on my computer
If, as AdrianMcEwen has, you've got a VM in Virtualbox with Windows installed on it, you can use that to drive the UP Plus 2.  Before the Windows version will see the printer, you'll have to enable USB sharing.

 1. Install the UP Plus 2 software and drivers the same as you would for a normal Windows install
 1. Install the [Virtualbox Extension Pack](https://www.virtualbox.org/wiki/Downloads Oracle VM) so you can use USB 2.0
 1. Add yourself to the vboxusers group so that Virtualbox has access to the USB devices: {{{sudo usermod -aG vboxusers <your username>}}}
 1. Reboot your computer (I seemed to need that for the changes to groups to propagate through fully)
 1. In the settings for the VM on Virtualbox, enable the USB controller, and enable USB 2.0 (EHCI) Controller.
 1. Either add a USB device filter to pass through all devices, or add one for the UP Plus 2 specifically (it will need to be plugged in to show up for that)

You should now be good to go.

#### It's run out of filament
Obviously, from time to time our filament will run out - either that, or you might want a particular colour. If you want to purchase filament, you can do so from [3dfilaprint](http://3dfilaprint.com/).
