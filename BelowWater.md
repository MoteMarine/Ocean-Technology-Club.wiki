If you haven't already installed the external libraries:

```
The BelowWater Arduino's code relies on the external library 
`Adafruit_MCP9808.h` to interface with the temperature sensor. 
After opening the Arduino IDE navigate the menu to 
`Sketch -> Include Library -> Manage Libraries`. 
Search `mcp9808` andinstall the latest version available from 
Adafruit.
```

With the library installed we can now compile and upload the sketch to the Arduino Pro Mini.

Plug the FTDI to USB cable in to your Arduino, so that the green wire is on the left and the black wire on the right.

Open the BelowWater.ino file either by opening the downloaded file through `file -> open...` or copying and pasting to the editor.

In the `Tools' drop down we need select the appropriate options for our chip.
- The board should be set to "Arduino Pro or Pro Mini".
- Processor should be "ATmega328 (5V, 16MHz)".
- The port option is dependent on your machine -- mine was `dev/cu.usbserial-A105BYHH`

Now hit the upload button (checkmark), and you're done!

## Testing

Once the code is uploaded you may want to test the sensor to check that your wiring is correct. With the FTDI cable still plugged in open up the `Serial Monitor`. As of writing this, you can find the open button, a magnifying glass, in the top right of the IDE window. 

When the new window pops up make sure that the baud rate is set to 9600.

In the text entry bar we'll need to send the Arduino a message telling it to measure the temperature. Every command is of the form "t" + integer + "z". The "t" character tells the Arduino we want to measure the temperature, the integer declares how many readings we want it to average before returning, and the "z" ends the message. 

If all is well a measure of current temperature in Celsius should be printed to the screen.

#### Next

Once you can see the temperature we're ready to get started with the [[AboveWater]] hardware.