For this project, we chose to establish a few rules about the pinouts of the connectors, and about the wires colors.
This page will present this "standard".

First off, why this standard? When it comes to sensors, each one has a specific pinout. However, most of the sensors use either 3 connectors (VCC, GND and signal) or 4 (VCC, GND, SDA and SCL for I2C sensors). In order to be able to plug the sensors easily, we decided to use connectors that prevents reverse plugging, and always use the same pinout when possible, so that if the user can physically plug a sensor, it should work, or at least not fry anything.

About the base used for the pinout, we decided to use the same as grove for 3 pins sensors : GND, VCC, Signal.
Having VCC and GND nearby means that we can twist the wires to reduce the electromagnetic noise if needs be, and thus get a cleaner signal. We also decided to use a consistent colour scheme, that we'll describe below.

As for the I2C sensors, we simply used the pinout of the I2C add-on for LCDs.

## Connectors
For 3 pins connectors, we used .... connectors, that can only be plugged in one way.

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


