If the external libraries are not yet installed:

```
The ClientConnect program relies on a few external libraries to
run properly. First, the ArduinoJson library can be installed
by accessing Sketch -> Include Library -> Manage Libraries.
Search json and install the latest version available. Second,
we need to configure the IDE to interface with the Huzzah ESP8266
chip.

Open the preferences window from the menu and locate Additional 
Boards Manager URLs in the text box we need to add 
http://arduino.esp8266.com/stable/package_esp8266com_index.json.
Next, like the previous installation, access Sketch -> Include 
Library -> Manage Libraries. Search ESP8266 and install the 
latest version available.
```

Plug the FTDI to USB cable into the HUZZAH, so that when the HUZZAH is right-side-up, the cable has the green wire on the left and the black wire on the right.

Open the ClientConnect file in the Arduino IDE either by selecting it from the menu or copying and pasting your code.

Under the "Tools" menu:
- Board: should be "Adafruit HUZZAH ESP8266"
- CPU Frequency: is set to 80 MHz, the "Flash size:" is set to 4M (3M SPIFFS), and "Upload speed:" is set to 115200.
- Port: should be set to your correct COM port.

Then put the Huzzah board into bootloader mode by pressing and holding the GPIO button, pressing and releasing the reset button, then releasing the GPIO button.

The red LED above the GPIO button should remain dimly lit if the chip successfully entered the boot loader mode.

Press the upload button, and wait for the upload process to complete.  