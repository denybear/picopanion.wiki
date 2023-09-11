# Overview
For this project, you need:
* a raspberry pico
* a Novation Launchpad mini (mine is MK1, ie. the oldest hardware version; I guess it should work with newer versions)
* a [pico audio](https://shop.pimoroni.com/products/pico-audio-pack?variant=32369490853971) board from Pimironi
* optional switches to be connected to pico's GPIO

# Electronics
Electronic diagram is very easy.  
## Block diagram
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture3.png)

## Breadboard
* Optional switches are connected to GP13 (reset position in the song), 14 (stay in position / progress position in the song), 15 (stay in position / progress position in the song)
* Power is 5V, 500mA-1A (connected to VBUS - GND)  

Note that electronics is based on "pull-up" of switch GPIO pin, ie. when the switch is not active (that is open), GPIO is considered as UP. When switch is active, GPIO pin is brought DOWN by connecting to the ground via the closed switch. 

This design avoids sending voltage to pico GPIO pins, saving extra resistors (which would be required to limit current in case we would input voltage to pico pins).   

![](https://github.com/denybear/picopanion/blob/main/pictures/Picture4.png)

## Finished product
To make it easier to use:
* I created a wooden casing, containing PI pico board, pico-audio external board, as well as a 5V power bank allowing to power PI pico without any external chord/power. This is the kind of power bank you can buy to charge mobile phones.
* Power bank is soldered to pico's VBUS and GND.
* PICO micro-USB plug is connected to Novation Launchpad Mini's MIDI micro-USB input plug (via micro-USB male to USB type A female cable, then USB type A male to micro-USB male cable). Novation Launchpad Mini is used as UI (user interface).
* GPIOs 13, 14, 15 and ground (GND) are connected to TRRS female jack. By using a TRRS male-male cable, I can connect the raspberry pico to an external UI device (see pictures below). I did this one from a simple plastic tube and a 3D-printed cradle hosting 3 switches+caps I recycled from an old mechanical keyboard... This external device is great as anyone can use picopanion with only 2 fingers, without thinking too much about it.   

My finished project actually looks like this:   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture5.png)   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture6.png)   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture7.png)


 
