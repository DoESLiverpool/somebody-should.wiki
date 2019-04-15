MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.

## MQTT Broker

There is an MQTT broker running on the RaspberryPi wired into the network in the main room with the DNS name "mqtt.local" and set up from ballina.  

It can also be accessed through its own hotspot "DoESLiverpool-MQTT" and stable ip-number "10.3.141.1".  If you connect your wifi-enabled MQTT devices to this network then they can be taken elsewhere (with a copy of the MQTT-broker) for demonstration purposes.  However, for local infrastructure, connections to the main "DoESLiverpool" wifi is preferred 

## Node-red

At present the node-red instance is also on the same Rpi with an [official 7inch touchscreen](https://shop.pimoroni.com/products/raspberry-pi-7-touchscreen-display-with-frame) capable of showing a small dashboard with multiple tabs that you can swipe between.  

You can log on to the Node-red screen using http://mqtt.local:1880 or preview the dashboard at http://mqtt.local:1880/ui which shows on the touchscreen display.  

We expect to move the node-red flow system to a different Rpi with its own databases and backups of flows, for the sake of reliability.


## Doing MQTT from the command line

Install [mosquitto](https://mosquitto.org/download/) and then try the following commands:

To see all messages, type: `mosquitto_sub -v --host mqtt.local --topic '#'`
 (sometimes you need mqtt.localdomain)

To publish a message, type: `mosquitto_pub --host mqtt.local --topic this/that/777 -m "Hooray"`

## Sonoff/Espurna devices

[Espurna](https://github.com/xoseperez/espurna) is the firmware that's been flashed onto the Sonoff switches (both the basic model and the POW2 power measuring unites) that can be wired into the mains cable supply of any device (fan, computer, laser cutter, kettle, etc).

### Operating

The mDNS lookup on the espurna/sonoff plugs doesn't work, so we have to program in the ip number directly.  
 
mqtt.local on DoESLiverpool wifi is 10.0.29.167 (this can change, which is a problem)
mqtt.local on DoESLiverpool-MQTT is 10.3.141.1 (stable as it's the Rpi wifi, but weak signal from one device without an )

The last 3 bytes of the mac address is written on the box.  If it successfully connects, you can get the ipnumber of it by doing:
`  mosquitto_sub -v -h mqtt.local -t "+/ip"`
Commands to set the plug start are:
`  mosquitto_pub -t ESPURNA_A6F5FA/[relay|led]/+/set -m [1|0] `

You can then get on to the espurna dashboard (a webpage served by the sonoff/esp8266 device) at that ipnumber with username admin, password bubbl1n0 where you can get a very comprehensive web interface to chane any settings, like wifi connections, power reading interval, pre-programmed on-off schedule, etc.  

#### Wiring up

To set one up, cut a cable and wire up the connections remembering that there is a Live Brown bear under the Neutral Blue sky on the Green/Yellow Earth.

Then connect to its hotspot, password is fibonacci, then go to 192.168.4.1 where the user is admin, password is fibonacci.  The page forces you to change it immediately, so set it to bubbl1n0.

Because we want lots of good data, go to Sensors and set the Read interval to 1 second, Report every 1, and then Save.  Go to MQTT and do Enable MQTT, set MQTT Broker to 10.0.29.167 or 10.3.141.1 depending on wifi network to be connected to and Save.  Go to Switches and set Boot mode to Always ON (esp if it's for power monitoring rather than control).  Go to WIFI and then add either the DoESLiverpool or DoESLiverpool-MQTT network.  It's useful to write the lower 6 hex characters of the mac address onto the box with an indelible marker that are used to create its default device name.  


## ESP32 MQTT devices

### Temperature and IR sensor
https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/projects/IRtemp_to_mqtt.ipynb
This could be combined with a CO2 and humidity sensor type thing, maybe on the pillar in the middle of the room, as it's possible to run a wire up from the power socket there.

## Other MQTT devices

### MQTT to voice device
like at: https://github.com/DoESLiverpool/somebody-should/issues/809


### Galvo level
Also looks like a coffee level pointer.  https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/projects/mqtt2galvo.ipynb  (Currently on loan.)


#### Doorbots
These don't yet have any MQTT responses, but should do, so we can plot them.  
https://github.com/DoESLiverpool/somebody-should/issues/949

### Video analysing devices
We have the tech to convert live stream to data (eg using a camera looking at the coffee pot).  This needs to be rebuilt.


## Old provisioning of the Rpi (before using ballina technology)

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