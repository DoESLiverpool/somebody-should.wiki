MQTT is a lightweight publish/subscribe messaging protocol applicable to many scenarios such as controlling and monitoring all the equipment in the space.

After [extensive discussions](https://github.com/DoESLiverpool/somebody-should/issues/616) we have a MQTT broker running on the RaspberryPi (also used for something else important that @skos-ninja knows about) in the switch cabinet under the domain **mqtt.local**.

### Getting started from your laptop

Install [mosquitto](https://mosquitto.org/download/) and then try the following commands:

To see all messages, type: `mosquitto_sub -v --host mqtt.local --topic '#'`

To publish a message, type: `mosquitto_pub --host mqtt.local --topic this/that/777 -m "Hooray"`

### Voice control
There is a portable voice control RaspberryPi with headphone and microphone set based on the [Google AIY voicekit](https://aiyprojects.withgoogle.com/voice/) with [additional code](https://github.com/goatchurchprime/vocopi) which publishes the text of all spoken messages to the topic "vocopi/spoken" and will play the words of any messages published to the topic "vocopi/tohear" (prepend with a pair of numbers, eg "12,20" to get a two-tone identifying blip around the words). 

This has been used to play the Eliza, understand local commands (eg "What did I say", "Max volume"), and run the coffee making checklist.  But the power will be that any device can subscribe to this topic and respond when it gets the right code-word.

### A big nodered display on the big screen
https://oneguyoneblog.com/2017/06/20/mosquitto-mqtt-node-red-raspberry-pi/

See https://github.com/DoESLiverpool/somebody-should/issues/803


