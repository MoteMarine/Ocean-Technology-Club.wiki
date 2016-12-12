### Wiring

![Above](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/AboveDiagram.png)

The AboveWater Arduino is responsible for gathering all of the relevant data that
the Huzzah chip needs to construct JSON message. Thus, the AboveWater chip needs to
be connected to, and is responsible for configuring, both the DeadOn RTC and the SD
Breakout. The AboveWater Arduino also has a serial connection to the BelowWater Arduino,
but that chip handles all configuration on its own.

First, insert one of the Arduino Pro Mini's into the breadboard according to the following
diagram. For a better view you can open the appropriate `.fzz` file in the previously downloaded
application Fritzing. We'll focus first on wiring and setting the DeadOn RTC. We'll follow the same
diagram to connect the two components. Try to use the same color jumper cables if possible -- this
will make trouble shooting much easier.

```
Blue - 12 (Arduino) -> MISO (DeadOn)
Yellow - 8 (Arduino) -> MOSI (DeadOn)
White - 11 (Arduino) -> SS (DeadOn)
Green - 13 (Arduino) -> SCLK (DeadOn)
Black - Ground (-) -> INT (DeadOn)
Red - Power (+) -> VCC (DeadOn)
Black - Ground (-) -> GND (DeadOn)
```