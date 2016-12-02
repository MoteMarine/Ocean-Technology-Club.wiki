- If an error occurs, always refer back to the original file that you were trying. Always save a copy of this file, and use some sort of revision history.
- To reprogram the arduino, simply plug in the ftdi cable, make sure nothing else is connected to its RX and TX pins, select "Arduino Pro or Pro Mini" from the board drop down, and your correct COM port.
- To reprogram the ESP8266, you must put the board into bootloader mode and then follow the same steps listed above. Make sure when you select your board, you select the option for the HUZZAH board.
* To put your HUZZAH into bootloader mode:
    * Make sure it is powered up
    * Press and hold the GPIO button
    * While holding this button, press and release the RESET button
    * Once you have released the reset button, you can release the GPIO button
    * To confirm your board is in bootloader mode, check to see if the red on-board GPIO LED is lit dimly
    * If you have any questions or concerns, look online at the ESP8266 forums and you'll find plenty of tips and     tricks
- The _config file is formatted so that each item is in order, so it is received correctly by the ESP8266
- Once you add another field to _config, you must make that change to the ClientConnect.ino file, and re-upload that program to the ESP8266