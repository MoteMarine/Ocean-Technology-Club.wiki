#### To flash an Arduino 
- plug in the ftdi cable
- make sure nothing else is connected to its RX and TX pins
- select "Arduino Pro or Pro Mini" and the correct port.

#### To flash the ESP8266
- make sure to select the option for the HUZZAH esp8266 board
- put the board into bootloader mode
    * Make sure it is powered up
    * Press and hold the GPIO button
    * While holding this button, press and release the RESET button
    * Once you have released the reset button, you can release the GPIO button
    * To confirm your board is in bootloader mode, check to see if the red on-board GPIO LED is lit dimly
