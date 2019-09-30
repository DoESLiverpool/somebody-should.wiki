
[Espurna](https://github.com/xoseperez/espurna) is the firmware that's been flashed onto the Sonoff switches (both the basic model and the POW2 power measuring units) that can be wired into the mains cable supply of any device (fan, computer, laser cutter, kettle, etc).

## Table of known devices

The ESPURNA-XXXXX is the last three bytes of the mac-address in hex and used to generate the MQTT topic.

| host  |  device  |    ssid  |   thing | (ip number) | mDNS |
|-------|----------|----------|---------|-------------| ---- |
| ESPURNA-8E010B | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | VR computer           | 10.3.141.199 | Y |
| ESPURNA-8E30FD | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Sophia laser          | 10.0.38.12   | Y |
| ESPURNA-?????? | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Gerald laser          | ??????????   |   |
| ESPURNA_4EAD1D | ITEAD_SONOFF_POW    | DoESLiverpool      | Coffee machine        | 10.3.141.164 |   |
| ESPURNA_8DF40E | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Coffee machine (2)    | 10.0.38.3    | Y |
| ESPURNA-A7A42B | ITEAD_SONOFF_BASIC  | DoESLiverpool      | Electric Hob          |              |   |
| ESPURNA-547CD9 | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Ultimaker Felicity    | 10.3.141.122 | Y |
| ESPURNA-8DFE16 | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Ultimaker Adam        | 10.0.38.7    | Y |
| ESPURNA-5483B8 | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | CNC Machine           | 10.0.38.6    | Y |
| ESPURNA-6821B6 | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Fridge                | 10.0.38.5    | Y |
| ESPURNA-B1DB1E | ITEAD_SONOFF_POW_R2 | DoESLiverpool      | Creality CR10_S       | 10.0.38.109  | Y |

## Operating through a webpage or MQTT

All devices are set to log on to the "DoESLiverpool" wifi network and connect to the "mqtt.local" broker.  You can verify these ip-numbers with the command:
`mosquitto_sub -v -h mqtt.local -t "+/ip"`

Commands to set the LED and relay are of the form:
`mosquitto_pub -t ESPURNA_A6F5FA/[relay|led]/+/set -m [1|0] `

The standard [release builds for espurna](https://github.com/xoseperez/espurna/releases) do not enable mDNS (which is required to convert "mqtt.local" into the ipnumber of the broker on our network.  

## Wiring and setting up
The Sonoff is based on an ESP8266 controller, which we erase and reflash with [Espurna](https://github.com/xoseperez/espurna/) firmware and configure to connect to our local mqtt broker.

Unscrew your new Sonoff and and wire up a USB-to-Serial converter by propping the header pins into the serial holes (make sure to use 3.3V).  Hold down the button on the Sonoff as you plug it in (to enable the boot mode), then execute:

`esptool.py --port /dev/ttyUSB4 erase_flash`

Repeat by pulling the USB connector out, holding the button and pushing in again, then execute:
 
`esptool.py --port /dev/ttyUSB4 write_flash --flash_size 1MB --flash_mode dout 0x00000 itead-sonoff-pow-r2...firmware.bin `

Alex has built Espurna firmware with Platform.IO following the [xoseperez/espurna/wiki/PlatformIO instructions](https://github.com/xoseperez/espurna/wiki/PlatformIO), applying [this change](https://github.com/DynamicDevices/espurna/commit/bae5d2e9c3bcfdca637f8ebcd68653705d3f49e7) to the settings.  The backup binary images are in [DoESLiverpool/somewhere-safe/tree/master/Network/Sensors/Espurna/Sonoff-R2](https://github.com/DoESLiverpool/somewhere-safe/tree/master/Network/Sensors/Espurna/Sonoff-R2).  

It is possible to do Over-The-Air updates through the Espurna webUI when Alex makes new binary images with the latest features.  

One feature we are waiting for is a [https://github.com/xoseperez/espurna/issues/1697](button relay lock) that is waiting on a pull request.  This will disable the relay switch in cases where we want to purely measure the power draw, but never turn the device off (eg the fridge).  

Pull out the USB and connect again.  The Sonoff is  now running the Espurna software.  There will be a blue flashing light (to signify wifi hotspot mode) and the button will toggle the relay state.  

Connect to the wifi hotspot of the form "ESPURNA-XXXXXX".  The Wifi password will be "fibonacci".  Then go to the page "http://192.168.4.1"  and fill in the credentials user: "admin", password: "fibonacci".  

You will be forced to change this password, so set it to "bubbl1n0".  Powercycle the Sonoff again by pulling out the USB and connecting again and login to the wifi and webpage with this new password.  

You now have access to the Espurna WebUI.  Test the switch/relay works to verify you are logged onto the device you think you are.  Note down the name of the device, which is of the form "ESPURNA-XXXXXX".  

On the **MQTT tab**, set Enable: "Yes", Broker: "mqtt.local", then click "Save".  

On the **Sensors tab**, set Read interval: "1 seconds", Report every: "1", then click "Save".

On the **Switches tab**, set Boot mode: "Always ON", then click "Save".

On the Wifi tab, set Network SSID: "DoESLiverpool", Password: "decafbad00", then click "Save".  Say "Yes" to the dialog asking to reboot and reconnect.

Connect to the DoESLiverpool wifi and type:
`mosquitto_sub -h mqtt.local -v -t "+/ip"`
to see the new Sonoff/Espurna name and ip number.  You will need it go get to the WebUI in order to change settings, schedules or upload new Firmware.  

If you've messed up the connection to the mqtt broker and it doesn't connect in order to give out its ipnumber, you can still find your device using a command like "sudo arp-scan 10.0.38.0/24" (or similar).

Put the Sonoff back in its box, write the 6 hex digits on the box, or on the side of the device in indelible ink (or even better, use a vinyl lettering).  

When you come to connect it to a mains cable, remember that there is a **Live Brown bear under the Neutral Blue sky on the Green/Yellow Earth**.

