There are many tasks that go into building a temperature sensor, and they can largely be grouped into two categories -- hardware and software. 

Each component that makes up the sensor has at least one hardware task, and every active component, including the ESP8266 and the two Arduinos, has at least one software task.

The two most common hardware tasks are [soldering](https://learn.sparkfun.com/tutorials/how-to-solder---through-hole-soldering) and [wiring](https://learn.sparkfun.com/tutorials/working-with-wire). These are necessary so that boards and sensors are able to pass information back and forth. Other hardware tasks include building the enclosures and setting up the power source.

Secondly, we have software tasks. Though most of the code has been written for you, we'll need to set the time on the DeadOn RTC, write the configuration file to the SD card, and fine tune the logic to meet our exact needs. We also have to flash each program to its respective board.

When we first start building our sensors most of the wiring will be done using [breadboards](https://learn.sparkfun.com/tutorials/how-to-use-a-breadboard) and jumper cables. These will help us get a good understanding about how the sensor works and make it is to fix any mistakes. Connections aren't permanent, so we can always move things around; however, this also means connections can easily come undone on accident. Once everything is set up properly we'll move everything over the solderable breadboard, for a more permanent home, and get the sensor ready for the field.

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