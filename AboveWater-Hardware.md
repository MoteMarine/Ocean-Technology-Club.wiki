### Wiring

The AboveWater Arduino is responsible for gathering all of the relevant data that
the Huzzah chip needs to construct a JSON message. Thus, this chip needs to
be connected to, and is responsible for configuring, both the DeadOn RTC and the SD
Breakout. This Arduino also has a serial connection to the BelowWater Arduino,
but that chip handles all configuration on its own.

First, insert one of the Arduino Pro Mini's into the breadboard according to the following
diagram. For a better view you can open the appropriate `.fzz` file in the previously downloaded
application Fritzing.

![Above](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/AboveDiagram.png)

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