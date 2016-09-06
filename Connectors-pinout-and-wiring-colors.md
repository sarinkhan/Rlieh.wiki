For this project, we chose to establish a few rules about the pinouts of the connectors, and about the wires colors.
This page will present this "standard".

First off, why this standard? When it comes to sensors, each one has a specific pinout. However, most of the sensors use either 3 connectors (VCC, GND and signal) or 4 (VCC, GND, SDA and SCL for I2C sensors). In order to be able to plug the sensors easily, we decided to use connectors that prevents reverse plugging, and always use the same pinout when possible, so that if the user can physically plug a sensor, it should work, or at least not fry anything.

About the base used for the pinout, we decided to use the same as grove for 3 pins sensors : GND, VCC, Signal.
Having VCC and GND nearby means that we can twist the wires to reduce the electromagnetic noise if needs be, and thus get a cleaner signal. We also decided to use a consistent colour scheme, that we'll describe below.

As for the I2C sensors, we simply used the pinout of the I2C add-on for LCDs.

## Connectors
For 2,3 and 4 pins connectors, we used KF2510, in 2,3 and 4 pins versions. All of those connectors can only be plugged one way. It should thus be impossible to plug a device backward and fry something. The connectors also stay in place quite well, their only downside is their height if the circuit must be compact.
The male connectors are directly soldered on the boards, whereas the female part has metal bits that must be crimped to the cable. A crimping connector is the tool to use, but it can be done with pointy pliers. For a good contact when not using a crimping tool, i remove the cable sleeve on a small bit of the cable, and insert it in the crimp so that the sleeve is in contact with the first pair of tabs, and only the second pair of tabs comes in contact with the metallic wire. I then compress the tabs onto the cable sleeve to lock it in place, then the second pair of tabs on the metallic wire, then a small solder spot on this very part. Since the sleeve is in the crimp, it won't break at the solder point. Until now, i had no cables breaking, although i mistreated some of them quite heavily.
Here are some links to connectors kits on aliexpress : 
* [KF2510-2pin with male and female connectors and crimps](https://www.aliexpress.com/store/product/50set-lot-KF2510-KF2510-2-connector-2-54mm-2pin-free-shipping/1110249_32598382048.html)
* [KF2510-3pin with male and female connectors and crimps](http://www.aliexpress.com/item/50set-lot-KF2510-KF2510-3-connector-2-54mm-3pin-free-shipping/32598585132.html)
* [KF2510-4pin with male and female connectors and crimps](https://www.aliexpress.com/store/product/50set-lot-KF2510-KF2510-4-connector-2-54mm-4pin-free-shipping/1110249_32600475156.html)


Also, if you are looking for a crimping tool, you can [read this discussion on eevblog about such tools, with links](http://www.eevblog.com/forum/reviews/crimping-dupont-vh-xh-ph-and-kf2510/).


## Cables
As for cables, the go to cable is 


## Digital sensors
When viewing the connector from the side with the 3 small windows, the pinout will be the following : 

| black   | red         | blue       |
| ------- |:-------:    | -----:     |
| GND     | VCC         | Signal     |
| ground  |+VCC(5v/3.3V)| digital pin|


## Analog sensors
When viewing the connector from the side with the 3 small windows, the pinout will be the following : 

| black   | red         | yellow    |
| ------- |:-------:    | -----:    |
| GND     | VCC         | Signal    |
| ground  |+VCC(5v/3.3V)| analog pin|





## I2C sensors
When viewing the connector from the side with the 4 small windows, the pinout will be the following : 

| black   | red         | green     | yellow   |
| ------- |:-------:    | -----:    | -----:   |
| GND     | VCC         |    SDA    | SCL      |
| ground  |+VCC(5v/3.3V)|    A4     | A5       |


