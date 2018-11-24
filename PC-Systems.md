# Overview

As of 24/11/2018 there are four PC systems setup in the DoES workshop, all with varying installs of Windows and relevant software for their use case and purpose. In the future, much of this may be ported to Linux and use open source software once it is competent enough to completely replace the existing workflows.

does-sophia-pc: providing Laser cutting services via Sophia and label printing services via the Dynmo Labelwriter 450

does-gerald-pc: providing Laser cutting services via Gerald

does-roland-pc: providing vinyl cutting services via the Roland [TBD]

cncroom: providing cnc routing services and more via Kinetic-NC

The password for each system is "bubblino"

# Operating System

Each PC system has varying builds of Windows 7 and Windows 10 (32 and 64 Bit) installed. 

This decision was made as chosen as both the laser cutting software required by Sophia/Gerald (LaserCut 5.0 and LaserCut 5.3) and Kinetic-NC on the CNC Router do not install under alternative operating systems. Open source solutions will be evaluated in the future.

The installation on the Laser systems is 32-bit *not* 64-bit as the LaserCut security dongle (SmartDog) drivers appear to be 32-bit only. Attempting to install on a 64-bit Windows 7 results in a failure.

# Core Software (Laser Cutters)

Chrome - web browser

Avast Antivirus (Free) - anti-virus protection

DropBox - linked to DoES laser cutting cloud storage

# Core Software (CNC Router Kinetic-NC)

Vivaldi - web browser

### Cad Software:
- FreeCad
- LibreCad
- OpenSCAD
- KinetiC-NC
- Autodesk Fusion360
- FlatCAM

Cygwin: useful for Linux-like operations within Windows

Linux Subsystem for Windows: Linux operations like cygwin, but more native

Obs Studio/Obs Classic: Useful for livestreaming operation of the CNC

VLC Media Player: Viewing live feeds of rtmp server, general media viewing

MPV: More modern and optimized than VLC, useful for viewing things controlled by CLI and more

Notepad++: Proper text editor for Windows that integrates into the context menus of the operating system

VirtualBox: In case any software is not compatible with the Win10 install, we can virtualize older systems and get it working

# Maker Support Software (All PCs)

Inkscape: used for creation of EPS/DXF files for use with LaserCut

Gimp: may be of use for file conversion

QCad: may be of use for file conversion

Corel Draw X5: unlicensed trial - DFKJS-DFJKS-DFJK49-DFK (yet to try)

Corel Draw X4: license key is DR14R22-TJ4SD4U-E7ZQY39-5X8BUUU

Sublimation Printer "Bella" drivers - follow procedure [here](https://github.com/DoESLiverpool/wiki/wiki/Ricoh-3110DN-Sublimation-Printer-(Bella)) 

# Device Support Software

Laser Cut 5.0: used with "old" security dongle for Gerald

Laser Cut 5.3: used with "new" security dongle for Sophia

DLS842Setup: device driver and Dynmo application for LabelWriter 450

# Installation files location

All installers can be found in the DoES Gitlab [here](https://gitlab.com/DoESLiverpool/PC-Installation-Files)

NB. You will need to be granted access to the GitLab space. Contact a DoES director/organiser for details.