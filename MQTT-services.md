MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.

After [extensive discussions](https://github.com/DoESLiverpool/somebody-should/issues/616) we have a MQTT broker running on the RaspberryPi (also used for something else important that @skos-ninja knows about) in the switch cabinet under the domain **mqtt.local**.

### Getting started from your laptop

Install [mosquitto](https://mosquitto.org/download/) and then try the following commands:

To see all messages, type: `mosquitto_sub -v --host mqtt.local --topic '#'`

To publish a message, type: `mosquitto_pub --host mqtt.local --topic this/that/777 -m "Hooray"`

### Voice control

