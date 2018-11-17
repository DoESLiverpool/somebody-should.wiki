MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.

After [extensive discussions](https://github.com/DoESLiverpool/somebody-should/issues/616) we have a MQTT broker running on the RaspberryPi.  

The same RaspberryPi also has an [official 7inch touchscreen](https://shop.pimoroni.com/products/raspberry-pi-7-touchscreen-display-with-frame) displaying node-red and is situated on the wall between the kitchen and the nook.

### Doing MQTT stuff from node-red
You can log on to the Node-red screen using http://mqtt.local:1880 or preview the dashboard at http://mqtt.local:1880/ui which shows on the touchscreen display.  

Try to keep the screens the right dimensions to fit on the 7 inch display.  It can have multiple tabs that you swipe between.  


### Doing MQTT stuff from a command line

Install [mosquitto](https://mosquitto.org/download/) and then try the following commands:

To see all messages, type: `mosquitto_sub -v --host mqtt.local --topic '#'`
 (sometimes you need mqtt.localdomain)

To publish a message, type: `mosquitto_pub --host mqtt.local --topic this/that/777 -m "Hooray"`


### Maintenance
At some point this will break the SD card on the Rpi, so we need a way to rebuild the system from scratch.  Also, it would be good to get the node-red connecting to databases (or files) that are on a shared directory.
There's this:
   https://oneguyoneblog.com/2017/06/20/mosquitto-mqtt-node-red-raspberry-pi/
See also https://github.com/DoESLiverpool/somebody-should/issues/803

### MQTT devices

#### MQTT to voice device
like at: https://github.com/DoESLiverpool/somebody-should/issues/809

#### Temperature and IR sensor
https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/projects/IRtemp_to_mqtt.ipynb
This could be combined with a CO2 and humidity sensor type thing, maybe on the pillar in the middle of the room, as it's possible to run a wire up from the power socket there.

#### Galvo level
Also looks like a coffee level pointer.  https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/projects/mqtt2galvo.ipynb

#### Espurna Sonoff Pow plug
It's wired up to Sophia now, and could turn it on and off remotely, but is used for counting up the hours use and hopefully releasing the number for weeknotes.

#### Doorbots
These don't yet have any MQTT responses, but should do, so we can plot them.  
https://github.com/DoESLiverpool/somebody-should/issues/949

#### Video analysing devices
We have the tech to convert live stream to data (eg using a camera looking at the coffee pot).  This needs to be rebuilt.

#### Freshness of water record
See issue https://github.com/DoESLiverpool/somebody-should/issues/870
