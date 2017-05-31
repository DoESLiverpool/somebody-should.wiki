# Issues tracking

Old issues are here: https://github.com/DoESLiverpool/Tosca/issues

New issues are proposed to put into the general list here: https://github.com/DoESLiverpool/somebody-should/labels/Tool%3A%20Polargraph%20%28Tosca%29

# Current instructions:

1) Turn on the switch at the mains that powers the BB through its microUSB lead.

2) The ipnumber has been fixed to 192.168.0.61

otherwise you have to do: 'sudo arp-scan 192.168.0.0/24 | grep 84:eb'

3) Go to http://192.168.0.61:3000/ide.html 
find the tab in the bottom panel for a shell window at `root@servotosca:/var/lib/cloud9#` and type: `./gopolar.sh`

This executes the startup eqeps and runs the socket serving webserver

4) go to http://192.168.0.45/static/polarmotion.html
With the websocket connected, see how you can drag the yellow disk and have the red disk follow it

Follow the instructions there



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
