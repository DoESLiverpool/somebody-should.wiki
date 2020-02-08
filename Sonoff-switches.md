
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
> mosquitto_sub -v -h mqtt.local -t "+/ip"

Commands to set the LED and relay are of the form:
> mosquitto_pub -t ESPURNA_A6F5FA/[relay|led]/+/set -m [1|0] 

The standard [release builds for espurna](https://github.com/xoseperez/espurna/releases) do not enable mDNS (which is required to convert "mqtt.local" into the ipnumber of the broker on our network.  

See also [[Sonoff provisioning]]