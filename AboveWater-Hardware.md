
The AboveWater Arduino is responsible for gathering all of the relevant data that
the Huzzah chip needs to construct a JSON message. Thus, this chip needs to
be connected to, and is responsible for configuring, both the DeadOn RTC and the SD
Breakout. This Arduino also has a serial connection to the BelowWater Arduino,
but that chip handles all configuration on its own.

### DeadOn

First, insert one of the Arduino Pro Mini's into the breadboard according to the following
diagram. For a better view you can open the appropriate `.fzz` file in the previously downloaded
application Fritzing.

![Above](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/AboveDiagram.png)

### Wiring

We'll first focus on connecting to the DeadOn RTC and setting it's time. The relevant connections can be seen in the diagram. Try to use the same color jumper cables if possible -- problems are much easier to spot when you have color as a reference.

```
Blue - 12 (Arduino) -> MISO (DeadOn)
Yellow - 8 (Arduino) -> MOSI (DeadOn)
White - 11 (Arduino) -> SS (DeadOn)
Green - 13 (Arduino) -> SCLK (DeadOn)
Black - Ground (-) -> INT (DeadOn)
Red - Power (+) -> VCC (DeadOn)
Black - Ground (-) -> GND (DeadOn)
```

The DeadOn RTC is responsible for keeping time. Though its able to do so on its own after being built, we have to set it with today's date and the current time for a reference point. 

#### Setting the clock

With the FTDI cable plugged into the Arduino that is wired to the DeadOn RTC open the `SetDateTime.ino` file in either the Arduino IDE or editor of your choice.

Edit each of the variables with the integer representation of their respective values.

Once we've inputted the proper date and have the file open in the Arduino IDE select the following options under the `Tools` menu:

- Board: "Arduino Pro or Pro Mini".
- Processor: "ATmega328 (5V, 16MHz)".
- Port: whichever COM port your cable is plugged into on the computer.

Press the upload button.

#### Checking the time

Now that we've uploaded our code we need to check that the time is correct. Open the `Serial Monitor` and set the baud rate to `115200`. 

Type a single `d` and press enter.

You should see a line of text printed to the screen representing the current date and time.

Mine shows `12/9/16 16:37:43`.

![Above](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/AboveSdDiagram.png)

### Sd Breakout

Next we'll work on interfacing with our SD card reader. First, with the Arduino from the previous step still inserted add the SD breakout board to the breadboard according to the diagram.

### Wiring

```
White - 10 (Arduino) -> CS (SD)
Yellow - 11 (Arduino) -> DI (SD)
Blue - 12 (Arduino) -> DO (SD)
Green - 13 (Arduino) -> CLK (SD)
Black - Ground (-) -> GND (SD)
Red - Power (+) -> 5V (SD)
```

#### Writing Configuration

Open `WriteConfig.ino` in the Arduino IDE. With the FTDI plugged into the AboveWater Arduino and the wiring to the SD card intact press the upload button.

Once the upload is successful, open the `Serial Monitor` and set the baud rate to `9600`.

You should see a string with all of the configuration variables set in the code and no errors.

Mine shows `5,1,1,Phillippi Creek,27.27,-82.53,10`.

### Sensor

The last component connected to the AboveWater Arduino is the BelowWater hardware -- more specifically the Arduino.

![Sensor](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/BelowDiagram.png)

### Wiring

```
White - 2 (Arduino) -> Tx (Below)
Green - 3 (Arduino) -> Rx (Below)
Black - Ground (-) -> GND (Below)
Red - Power (+) -> VCC (Below)
```

### Next Steps

We know that our wiring is correct and that everything is configured properly. The next step is to flash the [[AboveWater]] software.