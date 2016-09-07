# Things that could be improved on RLieh

## Commands to add
* commands to set the time of the RTC
* commands to set the date of the RTC
* return the number of connected temp sensors
* return if a DHT sensor is connected
* return the type of DHT sensor

### Coming in V1.2
* return the status of the lights
* set the maximum light level
* get the set maximum light level


## remember the previous exact light status before a power loss
On a power loss, the lights reverts to default mode, which is off.
If needs be, they will fade in again. However, if the fade time is set
to a large value, it will take some time, altough it already has faded in.
Perhaps it should be able to fade in faster if it has to fade in when
much later than the normal fade in hour.

This can however be managed with the raspberry pi, that can set the fade speed,
and later on revert it back to the normal value.

However, if using only the arduino, as of now it has no way of doing that.

## Independent management mode for each line of the LCD
It may be interesting to add the possibility of switching each line of the LCD to managed, temporary managed or auto mode.
It would thus allow the user to print some message on line 0 and 1, but keep temperatures on line 2 and time/date on line 3.

