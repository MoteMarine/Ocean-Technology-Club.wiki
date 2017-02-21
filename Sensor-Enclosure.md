![parts](http://i.imgur.com/mTNxhmJ.jpg)

### Parts List

```
Two Formufit Table Caps
1.5 inch cut of 1 inch PVC
.25 inch cut of 1 inch PVC
1 inch ID o-ring
3 in machine screws and nuts
.24 inch sheathe wire
Submersible cord grip
Plumber's putty
Epoxy
```

We'll construct the sensor's enclosure in two separate parts. The first is the half that houses the MCP9808 temperature sensor, the sensor half. We use the second half to connect the sensor to the AboveWater board. This half includes a submersible cord grip that secures the cable that runs to the surface. The BelowWater Arduino connects to both and sits in the middle.

![hole](http://i.imgur.com/C4me9X4.jpg)

The first step is to solder 1.5 inch lengths of wire to the BelowWater Arduino. See BelowWater Hardware for more details. Solder the other ends of these wires to the male end of the four pin connector. We'll use this connection to interface with the sensor.

#### Sensor Half

Choose one of the Formufit table caps to use for the sensor half. Drill a small hole in cap. The hole should be large enough to fit the four 20-guage wires. Each of these wires will connected to the temperature sensor.

Sand and clean both of the 1.5 inch and .25 inch cuts of the 1 inch PVC. Mix a small amount of the epoxy. Once the epoxy starts to gel, spread it onto the .25 inch and adhere that to the outside of the table cap. Make sure the drill hole sits in the middle of the ring. Insert the wires from the sensor from the outside of the enclosure. The sensor should now sit between the outer ring.

With the wires now inside the cap, insert them into the female end of the connector we soldered to the Arduino.

Cover the hole from the inside of the cap with a small bit of putty. This will prevent epoxy from leaking through. Mix another small amount of epoxy. Once it gels, apply it to the underside of the sensor and ensure it's seated fully below the lip of the .25 inch cut. Wait 20-30 minutes while mixing the rest of the epoxy. Finally, continue to add the rest of the epoxy until it reaches the lip of the cut. Leave it to dry for at least 24 hours.

#### Connection Half

Drill a half inch hole in the other table cap. The submersible cord grip should fit through snuggly. Construct the cord grip with the o-ring seated on the outside of the cap.

![cable half](http://i.imgur.com/CJZswVO.jpg)

##### Building the cable

Starting with a four-wire 20-guage cable, strip the wires on one end. Crimp pins onto each wire and insert them into to a six pin Dupont connection. The wires connect to the power, ground, rX, and tX header pins of the BelowWater Arduino. Feed the cable through the cord grip from within the table cap. The Dupont connector should now be inside the cap. Crimp and construct a four pin Dupont connector for the wires on the top side. Take note of the colors of each connection. These will come into play when interfacing with the AboveWater Arduino.

![sensor](http://i.imgur.com/br16IVJ.jpg)

#### Construction

Insert the 1.5 inch cut into one table cap. Friction should keep it in place once it's inserted. Fit the o-ring over the lip that is now hanging from the cap. Insert the Arduino's headers to the six pin connector from the top side board. Attach the female connector that's attached to the Arduino to it's female counterpart. Fit the remaining table cap over the lip that hangs from the other. Insert three screws through the holes in each of the wings. Secure and tighten each of the screws with a nut.

![sensor](http://i.imgur.com/fvxSZXS.jpg)