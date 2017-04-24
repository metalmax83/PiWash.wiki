# PiWash

This GitHub project contains the source code of and information about my record cleaning machine "PiWash".
PiWash is a fully automated record cleaner which is based on an old Dual 1224 turntable and features a Raspberry Pi 2 as its brain. The main ideas come from Nugman's great [waschimmo](https://github.com/Nugman/Waschimmo), but I put in some thinking as well. :-)

One of the main differences to the aforementioned waschimmo is that the brain of the machine is a RPi in lieu of an Arduino. There are several reasons for this the most important of which is that i do not really like writing C-style code. Don't get me wrong, I am well able to, but imho Python enables you to write just so much more beautiful code. Also, the webinterface would have been hard to manage on an Arduino basis. Lastly, i had one lying around, so RPi it is.

### Features and Highlights
* Fully automated record cleaning machine
* Raspberry Pi at heart, code written in python
* Automatic application of washing fluid 
* Automatic point suction arm w/o any thread
* 20x4 LCD Display
* 4 Buttons for operating and menu navigation
* Supply tanks for fresh and used cleaning fluid in the housing
* Capacity sensors for fluid levels
* Drain tap for used fluid
* Filler plug for fresh fluid
* Slim brush arm with vibrating goat hair brush and automatic lift
* Webinterface for convenient configuration of parameters

### Current Status
Work is in progress, but my free time is sparse. Here's what I have accomplished so far:
* Dual 1224 is cleared of all unnecessary parts, which is pretty much everything. The only things left are
    * the engine
    * the tonearm (w/o counterweight and cartridge)
    * the axis and holder for the driving wheel
    * the platter
    * the tonearm baseplate (for moving the arm from below)
* The housing is constructed, the turntable is installed in it.
* The code for menu displaying and navigation is roughly finished.
* The first servo, for moving the suctionarm, is installed.
* Experiments for measuring fluid levels capacitively have been successfull.

What's planned next:
* Installing the servo for suction arm lifting
* Building the fluid tanks from sewage pipes (cheap and robust)
* Connecting everything with silicone hoses

What's still to do:
* Cutting out the opening for buttons and display and installing them
* Constructing the brush arm and its lift
* Installing all electronics in the housing (relays, power supply etc.)
* Installing the pumps (vaccuum and peristaltic)
* Keeping the software up-to-date regarding already working hardware parts
* Writing code for the webinterface (I plan to use bottle framework)
* Move all relevant software parameters to config files


