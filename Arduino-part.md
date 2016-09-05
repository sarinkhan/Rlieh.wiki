Rlieh relies on a program running on an Arduino, as well as programs running on a Raspberry pi.
We'll discuss the Arduino part in this page.

## IDE version
Rlieh was developed/tested with Arduino v1.6.6.  It was programmed without any version specific methods, and thus should work fine with any version, excluding bugs in previous version of the Arduino IDE.
If known incompatibilities are found, they'll be described here. As of now, none are known.

## Libraries
First of all, let's review the required libraries.

**Wire.h** is used for I2C devices, and comes with the Arduino IDE, so no installation is required from the user.
For more on this library, feel free to consult the [Wire.h official documentation page](http://www.arduino.cc/en/Reference/Wire).

**OneWire.h** is used for the Dallas 1-wire protocol used by the DS18B20 temperature sensors. It also comes with the Arduino IDE, and that means that no installation is required from the user.
For more on this library, feel free to consult the [OneWire.h official documentation page](http://playground.arduino.cc/Learning/OneWire).

**DallasTemperature.h** is used to read temperature from DS18B20 temperature sensors. It does not come with the Arduino IDE, so **it must be installed**. In the Arduino library installer, it is **DallasTemperature by Miles Burton, Tim Newsome, Guil Barros, Rob Tillaart**. I used version 3.7.6 to develop Rlieh.
For more on this library, feel free to consult the [DallasTemperature documentation page](http://milesburton.com/Dallas_Temperature_Control_Library), and the [DallasTemperature library github](http://github.com/milesburton/Arduino-Temperature-Control-Library).

**LiquidCrystal_I2C.h** is used for the I2C LCD used on the control panel. The regular LiquidCrystal won't do, as it doesn't support I2C add-on boards. It does not come with the Arduino IDE and therefore **must be installed**.
In the library manager, it is labelled as **LiquidCystal_I2C by Marco Schwartz**, and version 1.1.0 was used to develop Rlieh.
For more on this library, feel free to consult the [LiquidCrystal_I2C library github](http://github.com/marcoschwartz/LiquidCrystal_I2C).

**RTClib.h** is used for the DS3231 RTC module used to keep track of time. It does not come with the Arduino IDE, and thus **must be installed**. In the library manager, it is labelled as **RTClib by Adafruit**, version 1.2.0 have been used for this project. For more on this library, feel free to consult the [RTClib by Adafruit github](http://github.com/adafruit/RTClib).

**DHT.h** is used for the DHT11/DHT22/AM2302 temperature and humidity sensor. It does not come with the Arduino IDE, and thus **must be installed**. In the library manager, it is labelled as **DHT sensor library by Adafruit**, version 1.2.3 have been used for this project. For more on this library, feel free to consult the [DHT sensor library by Adafruit github](http://github.com/adafruit/DHT-sensor-library).

### What do i need to install?
To summarize what we have described earlier, in order to compile Rlieh, the following libraries must be installed : 
* [DallasTemperature by Miles Burton, Tim Newsome, Guil Barros, Rob Tillaart](http://github.com/milesburton/Arduino-Temperature-Control-Library)
* [LiquidCystal_I2C by Marco Schwartz](http://github.com/marcoschwartz/LiquidCrystal_I2C)
* [RTClib by Adafruit](http://github.com/adafruit/RTClib)
* [DHT sensor library by Adafruit](http://github.com/adafruit/DHT-sensor-library)
The name mentioned here is what appears in the library manager (sketch/include a library/manage libraries), but the link provided can also be used to download the latest versions.



