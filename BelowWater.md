The BelowWater Arduino's code relies on the external library `Adafruit_MCP9808.h` to interface with the temperature sensor. After opening the Arduino IDE navigate the menu to `Sketch -> Include Library -> Manage Libraries`. Search `mcp9808` and install the latest version available from Adafruit.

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

