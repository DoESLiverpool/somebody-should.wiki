DoorBot is the name for our system of managing access to the space through the external door to the Tapestry and also the internal doors to DoES Liverpool.

Currently it involves four Raspberry Pi boards, running the [logcards](https://github.com/DoESLiverpool/logcards) software, as follows:

* doorbot1 - Controls the events room door
* doorbot2 - Controls the main room door
* doorbot4 & doorbot5 both control the external double doors and the shutter, they respond to different key fob readers
    * doorbot4 - Responds to the key fob reader inside the shutter
    * doorbot5 - Response to the key fob reader outside the shutter, on the street