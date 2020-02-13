The Liver Bird on the wall in the main room is subscribed to a few MQTT topics, which set various parts of it to different colours.  (Inside it there's a Raspberry Pi and an Arduino - the Pi deals with the MQTT interface and sends commands over serial to the Arduino, which talks to the RGB LEDs)

| Topic | Payload | Description |
| --- | --- | --- |
| `liverbird/paper` | `colour` | set the newspaper to the colour given in `colour` |
| `liverbird/percent` | `percentage`,`from colour`,`to colour`,`top from colour`,`top to colour` | fill `percentage` of the Liver Bird fading from `from colour` to `to colour` and filling in the upper section with a fade from `top from colour` to `top to colour` |
| `liverbird/head` | `colour` | set the head to the colour given in `colour` |
| `liverbird/beak` | `colour` | set the beak to the colour given in `colour` |
| `liverbird/eye` | `colour` | set the eye to the colour given in `colour` |
| `liverbird/row` | `n`,`colour` | set row `n` to the colour given in `colour`.  There are 20 rows |
| `liverbird/column` | `n`,`colour` | set body column `n` to the colour given in `colour`.  There are 10 columns|
| `liverbird/led` | `n`,`colour` | set individual LED `n` to the colour given in `colour` |
| `liverbird/party` | n/a | PARTY! (flash the lights lots).  To stop the party send a `liverbird/fadeout` message |
| `liverbird/fadeout` | n/a | Fade body and leg LEDs to black | 
| `liverbird/body` | `1st col colour`,`2nd col colour`,...,`10th col colour` | set the colour of all the body columns at once |
| `liverbird/defaults` | n/a | reset the legs and beak (at present) to their default colours |

Colours can be definied in a number of ways:
  * Decimal (normal) numbers will be converted to hexadecimal and used as `#RRGGBB`
  * `#hex` numbers will be treated like CSS colours, two digits each of red, green, blue"));
  * `%h|s|v` is treated as three numbers for a colour in the HSV colourspace.  H is the hue (0-255!), S is the saturation (0-255), and L is the value (0-255)
