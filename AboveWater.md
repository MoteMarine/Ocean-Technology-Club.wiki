### Uploading

Plug the FTDI to USB cable in to your Arduino, so that when the Arduino is right-side-up, the cable has the green wire on the left and the black wire on the right.

Open the belowWater file in the IDE.

Under the "Tools" menu:
- Board: "Arduino Pro or Pro Mini".
- Processor: "ATmega328 (5V, 16MHz)".
- Port: whichever COM port your cable is plugged into on the computer.

Press the upload button and wait for the upload process to complete.

### Testing

This code operates much like the BelowWater program, so it can be tested in the same way.

Once the code is uploaded you may want to test that your wiring is correct. With the FTDI cable still plugged in open up the `Serial Monitor`. As of writing this, you can find the open button, a magnifying glass, in the top right of the IDE window. 

When the new window pops up make sure that the baud rate is set to `115200`.

In the text entry bar we'll need to send the AboveWater Arduino a message telling it to go ask for the temperature. This board is only looking for the character `d`. type a single `d` and press enter. 

If all is well a measure of current temperature in Celsius should be printed to the screen.

#### Next

Once you can see the temperature we're ready to get started with the [[ClientConnect Hardware]].