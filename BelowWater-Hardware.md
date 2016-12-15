### Wiring

![Diagram](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/diagrams/granular/BelowDiagram_bb.png)

##### Requires
```
Arduino Pro Mini
MCP9808 Breakout
Green LED
220 Ohm Resistor
Washer with 1.5 in diameter
24 gauge wire, in colors red, black, green, yellow, and white
6-pin-length of right-angle header
Heat shrink tubing
The tools you will need include:
Soldering iron and solder
Heat gun
Wire cutters
Wire strippers
Needle-nose pliers
```

![Tools](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/tools.jpg)

Solder straight pins to the header on the Arduino Pro Mini.

Cut 5 inch lengths from the red, black, green, and yellow wire.

Strip about a quarter inch of the insulation off each end and twist the exposed
wire gently to ensure they’re bundled together.

Tin each end of the wires using the soldering iron and the solder; check under a
light and magnifying lens to ensure that the wire tip was tinned correctly.

Before you solder the wires in place, bundle them together and place them through
the washer, so that one end will be attached to the sensor, the washer is in the
middle, and the other end will be attached to the Arduino.

Place the end of a wire through its designated hole, through the back of the
device, and solder the wire in place. Check your solder joint for proper flow.

On the Arduino:
```
Black -> Gnd 
Red -> Vcc
Green -> A5 
Yellow -> A4.
```

On the MCP9808: 
```
Black -> Gnd
Red -> Vdd,
Green -> SCL, 
Yellow -> SDA.
```
![washer](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/washer.jpg)

![solder](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/solder.jpg)

Cut 4 inch lengths of the black and white wire, and strip a half inch
of insulation off one end and a quarter inch off the other end of both.
Tin both sides of the wire and check that the tinning worked well.
On the half inch side of each wire, create a J-hook.
Retrieve your LED and trim the leads to be half an inch long.
Create a J-hook on both leads.

Cut the leads of the resistor so each is half an inch long,
and create a J-hook on each lead of the resistor.

Hook the end of the resistor to the hook on the end of a lead of
the LED (it doesn’t matter which one) and close the hooks so they’re secure.
Hook the end of the black wire to the negative end of the LED, and the white
wire to the positive end. Whichever end you put the resistor on,
the wire will be hooked to the resistor, not the actual LED. Close the hooks.
Solder over each joint, and check each for proper flow.
Cut proper lengths of thin heat-shrink to place over each joint.
Shrink the tubing over the wire with the heat gun.

Solder the quarter inch end of the wire to its respective hole in the Arduino, and check each joint.
The black wire (negative) goes to the other ground and the white wire (positive) goes to digital IO pin 10.
Cut all excess metal from each solder joint and check again that each joint is correct.
Take the large piece of heat shrink and cut it so it fits over the Arduino.
Arrange the wires so that the temperature sensor wires are pointing down,
and the LED wires and the header are going up.

![](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/ledSolder.jpg)

![Arduino](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/arduinoSolder.jpg)

Heat-shrink the tubing over the Arduino, making sure that the headers are
still exposed so that it can be connected.

![Arduino](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/wiring/enclosure.jpg)

### Enclosure Construction

##### Requires

```
1.5 inch diameter copper pipe
1.5 inch diameter copper cap for the copper pipe
Hot glue
Epoxy
4-wire bundle cable
Wire housings
Crimp connectors for the wire housings
RTV Sealant
PTFE Tape
Electrical tape
The tools you will need include:
Hot glue gun
Crimpers
Wire cutters & strippers
Pipe cutter
Drill with .199 inch drill bit
Much larger drill bit to clean holes
Vice
PVC pipe for proper washer height
```

Cut a 4 foot section of the bundle cable.

![wire](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/strip.jpg)

Remove a 1 inch section of the insulation from the outside of one end of the
cable, so that the 4 wires are exposed.

Grab 4 crimp connectors and examine them closely.

![crimp](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/crimp.jpg)

Strip a section of wire about the length of the wire-containing portion of the connector.
Twist those to contain them.

Crimp the end of the wire inside the connector using the crimpers.
Do that for each of the 4 wires.

![insert](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/insert.jpg)

Arrange the wires so they are in order from left to right: black, red, green, white.
With the tab on the connector pointing upwards, stick each connector end into the
housing so that the wires are in the middle.

It should have an empty hole, black, red, green, white, and another empty hole.
Mark a 4 inch section of the copper pipe and cut that using the pipe cutters. Deburr it.

![cut](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/cut.jpg)

Clean the pipe section with dish soap and water, and thoroughly dry. Set aside.
Drill two holes in the top of the copper cap, one in the direct center and one to the side of that.

![drill](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/drill.jpg)

Clean up the holes with the larger drill bit.

Test to make sure that the holes are the correct size for the LED (to the side) and the cable (in the center).
Feed the Arduino and its cables through the PVC sizing pipe, so the temp sensor is on top of the
washer, which is on top of the pipe.

![parts](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/parts.jpg)

Check that the washer is level and then put a ring of hot glue around the perimeter of the washer,
to secure it and also make it leak proof. You can now remove the PVC.

Use hot glue to secure the temperature sensor, level, on the top of the washer.

![glue](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/glue.jpg)

Use hot glue to push the temperature sensor wires to one side, and seal the hole
in the center. Now, that area should be leak proof. Check to make sure there would
be no holes between the top of the washer and inside the tube.

Secure the copper pipe inside a vice, level.
Pour pre-mixed epoxy in the space above the washer, fully covering the temperature sensor.
A thick layer should cover the surface of the washer.

![epoxy](https://github.com/MoteMarine/Ocean-Technology-Club/blob/master/docs/images/housing/epoxy.jpg)

This is important because this is what is water-proofing our sensor!
Allow to cure for 24 hours.
Once the epoxy is fully hardened, flip the tube over and feed the cable through the hole in the cap.

Attach the connector to the Arduino and put the LED in its designated hole.

Secure the items in place and leak-proof the holes with RTV sealant. Once you’re
sure it is leak-proof, secure the lid in a vice, and pour a thin layer of epoxy into the lid.
This helps water-proof the holes in the top.

Once that has dried, your housing is complete and should be ready to seal up and go for a swim!
To seal, place a layer of PTFE tape around the pipe, secure the cap, and put a ring of RTV
sealant around the outside perimeter of the cap. Allow to dry. Place a ring of electrical
tape around the deal for good measure.

#### Software

Once finished, head to [[BelowWater]] and we can start reading the temperature.