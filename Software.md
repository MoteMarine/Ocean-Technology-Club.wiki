### Required Software

#### Arduino IDE
This is the program we'll use to modify and upload our programs. The IDE also makes it possible to connect to the board via FTDI cable and view serial output, which is very helpful for debugging.

First go to [this](https://www.arduino.cc/en/Main/Software) link and download the latest version of the Arduino IDE. As of writing this, the most current version is 1.6.13. If you're using a Mac drag the downloaded application to the `Applications` folder and double click to start it. Go to the Arduino [help](https://www.arduino.cc/en/Guide/HomePage) page for more information or if you're using a different OS.

Now that we have our IDE installed we need to gather a few necessary external [libraries](https://www.arduino.cc/en/Guide/Libraries).

### External Libraries

#### DS3234

The DS3234 library is hosted on [Github](https://github.com/sparkfun/SparkFun_DS3234_RTC_Arduino_Library). Navigate to the page, and click on the green drop down button `clone or download`. Choose `download zip` and find downloaded file in your downloads page.

From within your Arduino IDE navagate to `Sketch -> Include Library -> Add .ZIP Library`. Navigate to the downloaded folder and select `Choose`.

#### MCP9808

Installing the MCP9808 library is very similar process.

Go to this [link](https://github.com/adafruit/Adafruit_MCP9808_Library), and click on the green drop down button `clone or download`. Choose `download zip` and find downloaded file in your downloads page.

From within your Arduino IDE navagate to `Sketch -> Include Library -> Add .ZIP Library`. Navigate to the downloaded folder and select `Choose`.

#### SD

Go to this [link](https://github.com/adafruit/SD), and click on the green drop down button `clone or download`. Choose `download zip` and find downloaded file in your downloads page.

From within your Arduino IDE navagate to `Sketch -> Include Library -> Add .ZIP Library`. Navigate to the downloaded folder and select `Choose`.

#### ESP8266

Open the Preferences window in the Arduino IDE -- `Arduino -> Preferences...`.

Enter `http://arduino.esp8266.com/stable/package_esp8266com_index.json` into `Additional Board Manager URLs`. 

Open the `Boards Manager` from `Tools -> Board -> Boards Manager...` and install esp8266 platform.

You can find more information [here](https://github.com/esp8266/Arduino).

#### Arduino JSON

ArduinoJson is available in Arduino's Library Manager. You can automatically install it from there.

Open the `Boards Manager` from `Tools -> Board -> Boards Manager...` and search for ArduinoJSON.

#### Adafruit SD Card

ArduinoJson is available in Arduino's Library Manager. You can automatically install it from there.

Open the `Boards Manager` from `Tools -> Board -> Boards Manager...` and search for ArduinoJSON.


### Optional Software

#### Fritzing
[Fritzing](http://fritzing.org/download/?donation=0) is the application used to create this wiki's wiring diagrams. All the files are hosted in our repository, so if you'd like to open them up to get a better view or modify your own version this application might be of use.

#### Atom

Though the Arduino IDE is perfectly good for editing your code, Atom has some additional features that make it more enjoyable. It's not required, but you can find it [here](https://atom.io) if you're interested.

 