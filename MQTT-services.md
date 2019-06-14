MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.  See [[Sonoff switches]] for MQTT controlled mains power monitors and switches.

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


## ESP32 MQTT devices

### Temperature and IR sensor
https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/projects/IRtemp_to_mqtt.ipynb
This could be combined with a CO2 and humidity sensor type thing, maybe on the pillar in the middle of the room, as it's possible to run a wire up from the power socket there.

## Mains controlled devices
See [[Sonoff switches]].

## All other sensors
The all-in-one code that handles many I2C sensors wired onto an ESP32 is at:
https://github.com/goatchurchprime/jupyter_micropython_developer_notebooks/blob/master/Sensor_Kennel/Main.ipynb
This can run an OLED screen (if it exists), connect to the MQTT server, and run WEBREPL (for debugging purposes).  The code is based on an adaptation of the asynchronous MQTT library with mDNS implemented.  

To do Webrepl, run `mosquitto_sub -v -h mqtt.local -t "+/ip"` to get its ip-number (this is uploaded with retain=True so it will be there even when the device has crashed).  Then paste in the ip-number into http://micropython.org/webrepl/ click "Connect" and type in the password "wpass".  This gives you the micropython command line as though you have the serial wire connected.  You may need to click Ctrl-C a few times to get a response.  Reboot the device with a Ctrl-D.

|Device name|sensor|location| 
|----|----|----|
|whitesp|Infrared thermometer|Room29|
|esp32silver2|SI7021 humidity|Room1|
|esp32silver2|Dallas 8 string|Room1-29|
|esp32co2|CO2 sensor|Room1|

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