# Rlieh serial communications guide
Rlieh is able to communicate through the serial/uart port.
The default speed is 115200 bauds, and the timout is 50ms, so 0.05s.

The serial port outputs nothing unless a commend is issued. The amount of outputs changes in function
of the verbosity setting.

In order to communicate with the Arduino part, one can simply plug the USB cable, put the "don't reset on serial connection " jumper, and open the serial port at 115200 bauds, with a 0.05s timeout, then send commands.

Now, we'll describe the communication protocol used.
## RGB LED indicators commands
### setting LED color
format :**led01:LN:RRR:GGG:BBB**
LN represents the Led Number, from 0 to N-1, and it has to be on 2 chars. RRR, GGG, and BBB are the intensity of the Red, Green, and Blue channels.
It has to be on 3 chars, with 000 being the channel off, and 255 the max value, with the channel fully on.
LN starts at 0, but this will probably change in next version, beginning at 01, and 00 being reserved to set all LED to some state, in order to have an uniform behaviour of all commands.
Since v1.1

Example : 
```
led01:01:128:000:128
``` 
### setting all LEDs color (soon to be deprecated)
format :**led00:RRR:GGG:BBB**
Unlike the previous command, there is no need to pass down the led number
RRR, GGG, and BBB are the intensity of the Red, Green, and Blue channels.
It has to be on 3 chars, with 000 being the channel off, and 255 the max value, with the channel fully on.
We are considering removing this command, so please don't use it in your programs until we have stated on this matter.
Since v1.1

Example : 
```
led00:000:255:000
``` 

## lcd commands
### printing something on a line : lcd01
format :**lcd01:RR:CL:MESSAGE**

Example : 
```
lcd01:00:00:hello world
``` 

RR represents the line, on two characters, and CL represents the column, also on two characters.
It will thus print on the selected line (first line is 0), starting at the CL position on the line (0 is the first position).
MESSAGE represents the text to be printed.

### clearing a line : lcd02
format : **lcd02:LL**
It clears the specified line. LL must be on two characters (int).
If the LCD was in automatic mode, it switches to temporary managed mode.

Example : 
```
lcd02:00
``` 

### Clear the entire lcd : lcd03
format : **lcd03**
there is no argument for this command. It clears the whole LCD.
If the LCD was in automatic mode, it switches to temporary managed mode.

Example :
```
lcd03
``` 

### Turning the LCD back light off : lcd04
format : **lcd04**
there is no argument for this command. It shuts the back light of the LCD off.
If the LCD was in automatic mode, it switches to temporary managed mode.
Since v1.0.

Example :
```
lcd04
``` 

### Turning the LCD back light on : lcd05
format : **lcd05**
there is no argument for this command. It turns the back light of the LCD on.
If the LCD was in automatic mode, it switches to temporary managed mode.
Since v1.0.

Example :
```
lcd05
``` 

## variables settings and printing
All the commands consist of a 5 characters command, followed or not by arguments. Each field is separated by ':'.
**commd** prints the corresponding variable
**commd:value** sets the corresponding variable to value

### Verbosity : verbo
format : **verbo:X**
Sets the verbosity of the system, i.e. how much it will output things on the serial port.
X must be a single character, and the value must be within this list : 
* **0**=silent (the system ouptuts nothing on the serial port)
* **1**=normal (the system outputs things when asked, normal behaviour)
* **2**=errors (same as normal, and errors are also printed on the serial port)
* **3**=debug  (the system prints all of the above, but also messages for most of the actions)
The returned value is a int.
Since v1.0.

Example reading :
```
verbo
``` 
Example setting :
```
verbo:1
``` 

### lcd temporary managed timeout : lcdto
format : **lcdto:XX**
XX is the time in seconds after which the system switch from temporary managed mode to auto mode for the LCD.
It does not affect managed mode. X can be any size.
value in seconds.
The returned value is a int.
Since v1.0.

Example reading :
```
lcdto
``` 
Example setting :
```
lcdto:120
``` 

### lcd mode : lcdmd
format : **lcdmd:X**
Sets the mode for the LCD, between auto, managed and temporary managed. The value of X must be one of the following : 
* 0=AUTO      	     (fully auto mode)
* 1=MANAGED          (managed by the pi)
* 2=TEMPO_MANAGED    (temporarily managed by the pi)
The returned value is a int.
Since v1.0.

Example reading :
```
lcdmd
``` 
Example setting :
```
lcdmd:1
``` 


### lights temporary managed timout : ligto
format : **ligto:XX**
XX is the time in seconds after which the system switch from temporary managed mode to auto mode for the lights.
It does not affect managed mode. X can be any size.
value in seconds.
The returned value is a int.
Since v1.0.

Example reading :
```
ligto
``` 
Example setting :
```
ligto:3600
``` 

### lights mode : ligmd
format : **ligmd:X**
Sets the mode for the lights , between auto, managed and temporary managed. The value of X must be one of the following : 
* 0=AUTO      	     (fully auto mode)
* 1=MANAGED          (managed by the pi)
* 2=TEMPO_MANAGED    (temporarily managed by the pi)
The returned value is a int.
Since v1.0.

Example reading :
```
ligmd
``` 
Example setting :
```
ligmd:0
``` 

### lights quick fade time : liqft
format : **liqft:XX**
XX is the slow fade time, used for normal fade operations (when auto turning on, for instance). X can be any size.
value in milliseconds, delay between 2 modifications of thePWM rate.
The returned value is a int.
Since v1.0.

Example reading :
```
liqft
``` 
Example setting :
```
liqft:50
``` 

### lights slow fade time : lisft
format : **lisft:XX**
XX is the slow fade time, used for normal fade operations (when auto turning on, for instance). X can be any size.
value in milliseconds, delay between 2 modifications of thePWM rate.
The returned value is a int.
Since v1.0.

Example reading :
```
lisft
``` 
Example setting :
```
lisft:7000
``` 

### lights turn on hour in auto mode : ligh1
format : **ligh1:XX**
XX is the hour of the day at which the system should start fading out in AUTO mode(int).
The returned value is a int.
Since v1.0.

Example reading :
```
ligh1
``` 
Example setting :
```
ligh1:08
``` 

### lights turn off hour in auto mode : ligh2
format : **ligh2:XX**
XX is the hour of the day at which the system should start fading out in AUTO mode(int).
The returned value is a int.
Since v1.0.

Example reading :
```
ligh2
``` 
Example setting :
```
ligh2:20
``` 

### set lights fade speed to quick speed : lisqf
format : **lisqf:XX**
XX is the ID of the light to set to quick fade speed.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
The returned value is a int.
Since v1.0.

Example reading :
```
lisqf
``` 
Example setting :
```
lisqf:01
``` 


### set light fade speed to slow (regular) speed : lissf
format : **lissf:XX**
XX is the ID of the light to set to slow fade speed.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
The returned value is a int.
Since v1.0.

Example reading :
```
lissf
``` 
Example setting :
```
lissf:00
``` 


### set light fade speed to parameter value : lisfs
format : **lisfs:XX:YY**
XX is the ID of the light to set to quick fade speed.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
YY is the desired fade speed, in milliseconds.
YY can be any size (within reason), positive value.
Since v1.0.

Example reading :
```
lisfs
``` 
Example setting :
```
lisfs:01:500
``` 


## Lights control
### setting lights to fade in : li_fi
format : li_fi:XX
XX is the ID of the light to fade.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
Since v1.0.

Example :
```
li_fi:00
``` 

### setting lights to fade in : li_fo
format : **li_fo:XX**
XX is the ID of the light to fade.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
Since v1.0.

Example :
```
li_fo:02
``` 

### set lights instantly to a state, without fading : liset
format : **liset:XX:Y**
XX is the ID of the light to set.
If XX==00, all lights will be affected.
Numbering thus begins at 1 here.
Y is the desired status, 0 for off, 1 for on
Since v1.0.

Example :
```
liset:00:1
``` 

## reading sensors values
### get temperatures : getTC
returns the Temperature in Centigrade degrees.
format : **getTC:XX**
XX is the ID of the temperature sensor to print.
If XX==00, all sensors will be printed at once, separated by a semicolon  ';'.
Numbering thus begins at 1 here.
The returned value is a float, with 2 decimals.
Since v1.1

Example :
```
getTC:01
``` 

### get temperature from DHT sensors (air temp) : getTA
returns the Temperature in Centigrade degrees.
format : **getTA**
As of now, only one DHT sensor is supported, so no arguments are required.
The returned value is a float, with 2 decimals.
Since v1.1

Example :
```
getTA
``` 

### get humidity from DHT sensors : getH1
returns the Temperature in percentage.
format : **getH1**
As of now, only one DHT sensor is supported, so no arguments are required.
The returned value is an int, from 0 to 100 %.
since v1.1

Example :
```
getH1
``` 

### get heat index from DHT sensors : getHI
Returns the heat index in Centigrade degrees.
format : **getHI**
As of now, only one DHT sensor is supported, so no arguments are required.
The returned value is an float, with 2 decimals. This value is computed on the Arduino from the temperature and the humidity. It was included in the Adafruit library for the DHT sensors, so we included it, but it could be computed on the Raspberry Pi.
Since v1.1

Example :
```
getHI
``` 


If no command is recognized, there will be an error message if the verbosity is set to error or more.

## Communicate in python & sample codes
In order to program new functionalities, it will be necessary to send commands from the Pi to the Arduino and get the response if it exists. We will now see how to do that in python. Note that this will also work on any computer with the adequate version of python, and able to talk to the serial port (USB or UART).

### Minimal code to send a command, without answer.
If we want to send a command and don't care for the answer, here is the minimal code. In this example, we'll ask the system to fade all the lights in(li_fi to fade in, argument 00 for all lights).

```python
#needed for serial communications
import serial
#the serial port on the system, may change, this is good on the pi
serial_device='/dev/ttyAMA0'
#communication speed, in bauds. Must be the same as in the arduino code.
uart_speed=115200
#timeout delay. Same as in arduino code.
uart_timeout=0.05
#opening the serial port with the specified parameters
ser =  serial.Serial(serial_device, uart_speed, timeout=uart_timeout)
#sending the command to the serial port
ser.write("li_fi:00")
```

### Send a command, read the answer and print it.
This time, we'll send a command, and read the answer. Note that all commands don't return answers, depending on the verbosity. In this example, we'll ask for the temperature of the first probe.

```python
import serial
serial_device='/dev/ttyAMA0'
uart_speed=115200
uart_timeout=0.05
ser =  serial.Serial(serial_device, uart_speed, timeout=uart_timeout)
ser.write("getTC:01")
#now we read  the returned value :
T1 = ser.readline()
#the following line simply prints it.
print(T1)
```




