There are two major tasks that go into building a temperature sensor. First we have to build out all of the hardware. This includes constructing an enclosure for the sensor, soldering pins to chips, and building the circuit. Once all of our boards are built and wired properly we have to flash their software with the proper configuration. Though most of the code has been written for you, we'll need to set the time on the RTC, write the configuration file to the SD card, and fine tune the logic to meet our exact needs.

## Required Materials

### Required Hardware

* [Sparkfun DeadOn RTC](https://www.sparkfun.com/products/10160)
* [Adafruit 5v SD Breakout](https://www.adafruit.com/products/254)
* [Adafruit Huzzah ESP866](https://www.adafruit.com/products/2471)
* [2 x Arduino Pro Mini](https://www.adafruit.com/products/2377)
* [Adafruit MCP9808](https://www.adafruit.com/products/1782)
* [Sparkfun Large Solderable Breadboard](https://www.sparkfun.com/products/12699)
* [Large Breadboard](https://www.adafruit.com/products/239)
* [Jumper Cables](https://www.sparkfun.com/products/10897)
* [Solid Core Wire](https://www.sparkfun.com/products/11367)

### Required Software

* [Arduino IDE](https://www.arduino.cc/en/Main/Software)
* [Fritzing](http://fritzing.org/download/?donation=0)
* [Atom Text Editor (Or Equivalent)](https://atom.io)

#### External Libraries

* [Sparkfun DS3234](https://github.com/sparkfun/SparkFun_DS3234_RTC_Arduino_Library)
* [Adafruit MCP9808](https://github.com/adafruit/Adafruit_MCP9808_Library)
* [Huzzah Esp8266](https://github.com/esp8266/Arduino)