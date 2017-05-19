# Issues tracking

Old issues are here: https://github.com/DoESLiverpool/Tosca/issues

New issues are proposed to put into the general list here: https://github.com/DoESLiverpool/somebody-should/labels/Tosca

# Current instructions:

Current instructions: (taken from https://github.com/DoESLiverpool/Tosca/issues/53 )

1) Turn on the switch at the mains that powers the BB through its microUSB lead.

2a) Find the ip-number:
``` 
 sudo arp-scan 192.168.0.0/24 | grep 84:eb

2b) Apparently the ipnumber is fixed at the router to 61

 ssh machinekit@192.168.0.61
 password: machinekit
```

3) Go to http://192.168.0.61:3000/ide.html 
and using the shell command line window go to the directory:
    /var/lib/cloud9/bbhquad/polarcode

and execute the two lines to enable the eqeps:
```
    echo bone_eqep0 > /sys/devices/bone_capemgr*/slots
    echo bone_eqep1 > /sys/devices/bone_capemgr*/slots
```

(I've attempted to get this to happen at startup, see /lib/systemd/system/eqep.service
but can't right now get it to work.  That service is supposed to call the script 
/var/lib/cloud9/bbhquad/polarcode/)

4) Run the webserver system:
```
    /usr/local/opt/python-3.4.5/bin/python3.4 mainpolar.py
```
5) go to http://192.168.0.45/static/polarmotion.html
With the websocket connected, see how you can drag the yellow disk and have the red disk follow it

6) **We have text drawing capability!** Write text, click on [plot text], then drag it to where you want, and click on [convtospiral], and then click on [followspiral]

# Current code

All the code is running on the Beaglebone itself so you don't need any of your own.  The best place to hack it is through the ide.  Don't forget that there are symbolic links from the repo code (where the python server thing is running) to the static/html directory so that the default BB server serves them.

The code is backed up at: https://bitbucket.org/goatchurch/bbhquad


# Dimensions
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
