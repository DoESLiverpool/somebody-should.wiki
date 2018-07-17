In addition to the physical [[Rooms]] here is a summary of the information services that we rely on.  A lot of it is kept in github projects under the [DoES Liverpool organization github account](https://github.com/DoESLiverpool).  If you sign up to github and you can be added to the team as a member in order to maintain the wiki, issues list and codebase.  The people who maintain these things can be found in the [[partial list of members]].

Software that is not to do with the whole hack-space, such as that which runs the laser cutters or vinyl cutters, is noted for each piece of [[equipment]].

## Wiki at [github.com/DoESLiverpool/wiki](https://github.com/DoESLiverpool/wiki/wiki/)
Place for this page and other things, such as our lists of equipment and instructions on how to use them.  This stuff needs to be kept up to date as things change and acquire more knowledge about the equipment that needs to be shared.  

(The content used to be hosted wiki.doesliverpool.com, but few people got accounts on it, and even fewer kept it up to date, so it was migrated pursuant to [issue 97](https://github.com/DoESLiverpool/somebody-should/issues/97)

## Issues list at [github.com/DoESLiverpool/somebody-should](https://github.com/DoESLiverpool/somebody-should/issues)
This is the general-purpose hack-space debugger to report, for example, if the coffee maker has broken.  Stuff we're going to buy often gets discussed here.

## Weeknotes at https://doesliverpool.com/
This is the word-press blogging site that publishes the weekly weeknotes, and is the official static holding page for the hack-space.  (All the really useful up-to-date information is maintained in this wiki, which it links to.)  

The weeknotes are generated semi-automatically on Mondays using the https://github.com/DoESLiverpool/weeknote-generator code on the basis of people who tweet a message (preferably with a picture) with the hashtag #weeknotes who's account is followed by the DoESLiverpool twitter account.  Ask Adrian to be twitter-followed and start weeknoting!  

Weeknotes can also be emailed to you.  

## Doorbot
Our system of controlling entry to the rooms and tracking who's coming in when (for billing purposes if you have chosen to pay on a day-rate).  It uses keyfobs or your RFID credit card.  The code is at: https://github.com/DoESLiverpool/doorbot-setup and we probably need instructions on how the lists get updated and maintained, and how people log in to it.  

The maintenance of the access list is not automated enough [issue 166](https://github.com/DoESLiverpool/somebody-should/issues/166).

## Twitter
I think Adrian manages https://twitter.com/doesliverpool account and tries to post up events

## Networking 
The incoming fibre has lots of internet and comes into the room in the networking rack 
behind the meeting nook.  

The network comes into the Baltic Broadband router which gives us a 192.168.1.x IP currently (we are waiting on a static IP) and then our router is in front of that running in the 10.x.x.x range.

You should be using DHCP with our network and you will be served an IP anywhere from 10.0.29.1 - 10.0.32.254.
The gateway should be picked up as 10.0.0.1 and subnet as 255.0.0.0.

Our router, switches and access points are configured via the UniFi controller which is installed on a raspberry pi in the network rack and accessible from https://10.0.0.2:8443/. One of the organisers or @skos-ninja has the login and can configure or reset things as needed.

### Services
The main MQTT broker is running from a RaspberryPI at the front room beside the TV.  
See [[MQTT services]] for progress with it.

## Calendars and booking
The front page website has some embedded calendars: https://doesliverpool.com/calendar/
We have google calendars known as (1) the events calendar, (2) small laser cutter calendar, (3) large laser cutter calendar.  

There is also (1) laser cutting booking system for both lasers, under https://doesliverpool.youcanbook.me/ and (2) the Dinky room booking system at https://newdinky.youcanbook.me/

Some of our events show up in [defnetmedia liverpool digital events calendar](http://defnetmedia.com/tech-news/item/1656-liverpool-digital-events-calendar.html), though it's not obvious if we're feeding the information to them specifically, or they're copying it over themselves.  

## Accounts and billing
This is mostly managed by Sean the administrator using an on-line accounting system called [FreeAgent](https://www.freeagent.com/).  As a member or occasional visitor who buys time on the laser cutter, you will receive by email PDF invoices (and reminders if you haven't paid) urging you to transfer money into our Co-op bank account.  Please include payment references to make it easier to reconcile the statements.  

At the end of the year we need to file our accounts with the tax office and with companies house.  

DoESLiverpool also manages the room rent, electricity, heating, wifi, phone bills and coffee supply, so you don't have to.  




