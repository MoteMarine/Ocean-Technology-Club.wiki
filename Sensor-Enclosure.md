The sensor's enclosure is constructed in two separate parts. The first is the half that houses the MCP9808 temperature sensor, the sensor half. The second includes a cord grip that secures a cable run to the surface and connects to the AboveWater board. The BelowWater Arduino connects to both and sits in the middle.

First solder 1.5 inch lengths of wire to the BelowWater Arduino. See BelowWater Hardware for more details. Solder the other ends of these wires to the male end of the four pin connection.

#### Sensor Half

Drill a small hole in one Formufit table cap large enough to fit the four 20-guage wires connected to the temperature sensor. Sand and clean both of the 1.5 inch and .25 inch cuts of the 1 inch PVC. Mix a small amount of the epoxy. Once the epoxy starts to gel spread it onto the .25 inch and adhere it to the outside of the table cap. Make sure the drill hole sits in the middle of the ring. Insert the wires from the sensor from the outside of the enclosure. The sensor should now sit between the outer ring. 

With the wires now inside the cap, solder them to the female end of the connector we attached to the Arduino.

Add a small bit of putty to cover the hole we drilled from the inside of the cap. This will prevent epoxy from leaking through. Mix another small amount of epoxy. Once it gels, apply it to the underside of the sensor and ensure it's seated fully below the lip of the .25 inch cut. Wait 20-30 minutes while mixing the rest of the epoxy. Finally, continue add epoxy to the inside of the pocket until it reaches the lip of the cut.

#### Connection Half

Drill a half inch hole in the other table cap. The submersible cord grip should fit through snuggly. Construct the cord grip with the o-ring seated on the outside. of the cap.

##### Building the cable

Starting with a four-wire 20-guage cable, strip the wires on one end. Crimp pins onto each wire and insert them into to a six pin Dupont connection. The wires should connect to the power, ground, rX, and tX pins respectively on the BelowWater Arduino's headers. Feed the cable through the cord grip from within the table cap. The newly constructed Dupont connector should now be inside the cap. Now crimp and construct a four pin Dupont connector after stripping the wires on the top side.