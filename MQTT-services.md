MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.

### MQTT Broker

After [extensive discussions](https://github.com/DoESLiverpool/somebody-should/issues/616) we have a MQTT broker running on the RaspberryPi on the wall by the kitchen with an [official 7inch touchscreen](https://shop.pimoroni.com/products/raspberry-pi-7-touchscreen-display-with-frame).

It is on the ethernet network under "mqtt.local", but can also be accessed through its own hotspot "DoESLiverpool-MQTT" and stable ip-number "10.3.141.1".  This is the preferred access point for remote devices in the room, and means that the broker can be transported to another place (with devices) for demonstrations, and it will all work elsewhere. 

Sometimes the hotspot doesn't start up when you reboot the Rpi, and you need to go to the WiFi dashboard at http://mqtt.local (or localhost if you have a keyboard directly on the Rpi) and select "Configure hotspot" then turn it off and turn it back on again.

### Doing MQTT stuff from node-red
You can log on to the Node-red screen using http://mqtt.local:1880 or preview the dashboard at http://mqtt.local:1880/ui which shows on the touchscreen display.  

Try to keep the screens the right dimensions to fit on the 7 inch display.  It can have multiple tabs that you swipe between.  


### Doing MQTT stuff from a command line

Install [mosquitto](https://mosquitto.org/download/) and then try the following commands:

To see all messages, type: `mosquitto_sub -v --host mqtt.local --topic '#'`
 (sometimes you need mqtt.localdomain)

To publish a message, type: `mosquitto_pub --host mqtt.local --topic this/that/777 -m "Hooray"`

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

You can find its ipnumber "mosquitto_sub -h mqtt.local -t '+/ip' -v" or "sudo arp-scan 10.0.32.0/24 | grep 1d" and then you login with user admin, password bubbl1n0.  Use this to set its preferred wifi network and mqtt broker.  Then the commands are -t ESPURNA_A6F5FA/[relay|led]/+/set -m [1|0] 

#### Doorbots
These don't yet have any MQTT responses, but should do, so we can plot them.  
https://github.com/DoESLiverpool/somebody-should/issues/949

#### Video analysing devices
We have the tech to convert live stream to data (eg using a camera looking at the coffee pot).  This needs to be rebuilt.

#### Freshness of water record
See issue https://github.com/DoESLiverpool/somebody-should/issues/870


### Maintenance

The SD-card on the Rpi can get fail, so here are some steps used to reprovision the latest one, which now has a wifi hotspot, so it can be used off-site without an ethernet connection:

See also https://github.com/DoESLiverpool/somebody-should/issues/803
```
* Install raspbian and update, plugged into ethernet

* sudo raspi-config (to enable ssh and change hostname)

* ifconfig to get the ip number

* from: https://oneguyoneblog.com/2017/06/20/mosquitto-mqtt-node-red-raspberry-pi/

* sudo apt-get install mosquitto mosquitto-clients

* sudo apt-get install nodejs

* sudo apt-get install nodered

* sudo node-red  (makes it run prior to reboot)

* sudo systemctl enable nodered.service

* sudo npm i -g npm@2.x

* In localhost:1880 nodered menu manage pallette install, look for dashboard

* sudo apt-get install avahi-daemon

* sudo nano /etc/hosts; change 127.0.1.1 to host name "mqtt"

Install hotspot installer: https://github.com/billz/raspap-webgui
* wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap

* Connect to wifiname=raspi-webgui password=ChangeMe, then http://10.3.141.1/ Username: admin, password: secret

* Change so that wifiname=mqtt-wifi, password=bubblino; and Auth is admin, arduino

* node-red at http://10.3.141.1:1880/
```