The most professional prints come from the UP Plus 2.  DoES has two at the moment, a red one (called Rose) and a blue one (called Violet). They both have a build envelope of 140W x 140D x 135H mm.

An UP printer probably the simplest to use, providing you have Windows (running in a VM also works) or Mac OSX as your operating system.

# First Use

The first step you need to do is to install the software for it.  Go to [pp3dp.com](http://www.pp3dp.com/) and follow the Support link there to find the download.

Once you've installed the software, **then** plug in the printer via USB.

# Using it from Linux via a Windows install on Virtualbox

If, as AdrianMcEwen has, you've got a VM in Virtualbox with Windows installed on it, you can use that to drive the UP Plus 2.  Before the Windows version will see the printer, you'll have to enable USB sharing.

 1. Install the UP Plus 2 software and drivers the same as you would for a normal Windows install
 1. Install the [Virtualbox Extension Pack](https://www.virtualbox.org/wiki/Downloads Oracle VM) so you can use USB 2.0
 1. Add yourself to the vboxusers group so that Virtualbox has access to the USB devices: {{{sudo usermod -aG vboxusers <your username>}}}
 1. Reboot your computer (I seemed to need that for the changes to groups to propagate through fully)
 1. In the settings for the VM on Virtualbox, enable the USB controller, and enable USB 2.0 (EHCI) Controller.
 1. Either add a USB device filter to pass through all devices, or add one for the UP Plus 2 specifically (it will need to be plugged in to show up for that)

You should now be good to go.

# Using the Printer
 1. Plug the UP Plus 2 into your computer
 1. Run the UP software
 1. Set the platform to pre-heat ("3D Print" -> "Preheat platform" in the menu).  Before you kick the print off you should get the temperature of the platform as close to 110&deg;C as you can.  Using the (upside-down box) cover will help that, but you'll probably still only get it to around 105&deg;C
 1. Follow the instructions in the UP Plus 2 user manual (which will have been installed at the same time as the software - find it from your Start menu)

NB: You can generally skip the calibration steps, as the printer will (most likely) still be calibrated from the last time it was used

# Log
(This will probably move onto its own page sometime when we get things more organised here)

 * 20140702 - AdrianMcEwen - Nothing to report, mostly just providing this as an example of the log format :-)

# 3d Filament
Obviously, from time to time our filament will run out - either that, or you might want a particular colour. If you want to purchase filament, you can do so from [3dfilaprint](http://3dfilaprint.com/).
