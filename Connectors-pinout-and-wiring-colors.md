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
As for cables, the go to cable is stranded tinned coper cable with a silicon jacket. Those are commonly called "silicon wires". Those cables are more expensive than regular, basic PVC coated wires, but they are considerably more durable. The silicon coating is softer, thus the cable is easy to route, and can easily bend. With PVC coating, it's not unusual to have it breaking at bends. This coating also can withstand up to 200°C, and as low as -60°C. When making such a project, what it does is protecting you from destroying a cable by touching it with your soldering iron. I don't say that you should do that, but it can endure this for a short time with no damage, whereas PVC melts instantly.

As those are higher quality cables, the conductors also are of higher quality, with tinned multi strands cables inside, and the electrical characteristics are known and reliable. For some cheaper cables, those are not mentioned, or not true.

### On solid core cables
Be careful to not chose solid core cable (unless you want it for something), as it's rigid, and you have to bend it to shape to route it. It can be useful at times, but it won't withstand continuous bends in various directions. Those are good for bending once, and not touching it. So you can have some of this, but it's generally not your standard cable. 

### Cable gauge
For Rlieh, you can have most or all of your cable as 26AWG. Those have a 0.4mm diameter for the connector (add the cable jacket to get the total size), and can handle up to 2.2A of current. For our application, this is generally enough, and it's a good balance between thinness and current. Thinner cables may also be harder to crimp.
Those cables are enough for most of the connections, except those that would drain high current.
For those, it is possible to use two cables, thus doubling the total current capacity, or use a bigger cable, such as 24AWG (0.51mm conductor diameter) for up to 3.5A, or even 22AWG(0.65mm conductor diameter) for up to 7A.

I generally have 26AWG in all colours, and 24/22AWG in red and black, as we're only going to have power cables carrying this much current.

As a quick rule of thumb, i consider than 1 meter of LED strip drains approximately 1A on 12V, so with 26AWG we're good for up to 2m.

You can refer to [the table in this link to know the max current, connector size and other parameters for each AWG size](http://www.powerstream.com/Wire_Size.htm).

### colours : red, black, yellow, blue, and green.
As for colours, we'll use some almost all the time. We'll need 5 colours :
* red for VCC;
* black GND;
* yellow for analog signals and SCL;
* blue for digital signals;
* green for SDA.

Note that the cable colours are for readability of the circuit, and it's not needed work. However, always using red and black for VCC and GND helps preventing catastrophes, and having at least another colour for signals help.
I'd recommend to buy a good length of red and black (say 10m), less yellow and blue (5m) and quite less green (2m).
I overestimated by quite a lot the required length if you only do one Rlieh, but the cables should be useful for other projects. And having spare lengths allow you to have long cables where wanted, but also make mistakes and replace the cable if needs be.

Here is [a link on a seller on aliexpress that sells such cables on rolls](https://www.aliexpress.com/item/10M-32-8FT-26-AWG-Flexible-Silicone-Wire-RC-Cable-26AWG-30-0-08TS-Outer-Diameter/32675592367.html). Those slightly more expensive than without the rolls but a LOT tidier and compact than the rat's nest that you'll get after a while without the roll :)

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


