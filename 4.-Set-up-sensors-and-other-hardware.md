# Step 1. Solder a customized printed circuit board (PCB)

The customized PCB allows for connecting more sensors to the Raspberry Py by extending the general purpose input and output pins (GPIO).

## Materials

* Adafruit Perma Porto 1/2 sized breadboard and 40 pin Raspberry Pi GPIO kit with the ribbon cable (using the breadboard as the PCB)

* Strips of pin headers compatible with soldering

* 330 ohm resistor

* Red LED

* Solid core 22 AWG PVC coated wire in red and black

* Soldering iron station. Digital irons provide better temperature control for safety

* Helping hands and magnetic cones, or a tabletop vice

* 1/2 sized breadboard (plastic)

* Diagram of the PCB with the holes to be soldered filled in as a guide

* Diagonal wire cutters

* Wire strippers

* Hot glue gun

* Small vice grips or pliers

* Desoldering tool or pump to clean up mistakes

* A tabletop workspace protected with silicone or plastic mats

## Methods

1.1. Break apart the strips of pin headers by hand or with the wire cutters to the following sizes:

   * 16-strip x 2 (for the RFID reader)

   * 8-strip x 2 (for the positive and negative connections of other sensors)

   * 2-strip x 1 (for the data connections of the beam breakers)

   * 1-strip x 2 (for positive and 1-wire data connections of the temperature probe)

1.2. Cut the red and black jumper cables to size:

   * Cut one 6 cm length of the black wire, one 6 cm length of the red wire, and one 4 cm length of the black wire

   * Strip about 1 cm of insulation off either end of each wire

1.3. Prepare the resistor and LED for soldering:

   * Bend the long (positive for Adafruit LEDs) leg so it looks like it’s taking a short step forward

   * Bend both legs of the resistor downwards, right next to the body of the resistor

1.4. Prep the 1/2-sized breadboard (plastic, not the PCB) by disconnecting the leftmost side. The middle and rightmost chunks should remain. This breadboard will be used to secure pin headers while soldering

1.5. Turn the soldering iron on. If it’s digital, turn it up to at least 610 degrees F

1.6. Push each of the 2 16-strip pin headers into row 1, columns d and g (respectively) of the breadboard, with the long pin side down. Then place the PCB on top of the pin headers, face down so the gold circles on the back are face up. The pin headers should sit immediately adjacent to either side of the GPIO adapter chunk outlined in the middle

1.7. Check that the short sides of the pin headers stick out evenly above the back side of the PCB. If not, take off the PCB and either use a flat hard edge to push the pins down, or a small vice grips to pull them up if they’re too short. Then replace the PCB

1.8. Solder all 32 pins. Let the solder dry briefly, then remove the PCB and pins from the breadboard

1.9. Repeat steps 1.6 to 1.8 for the 8-step, 2-strip, and 1-strip pins (all together):

   * Push one 8-strip into rows 6-13, column E
   * Push the next 8-strip into rows 14-21, column D
   * Push the 2-strip into rows 19-20, column B
   * Push the 2 1-strips into rows 3 and 6, respectively, in column B

Carefully place the PCB so that the single pin headers fall into the holes for the 3V power and the #4 1-wire data hole. All others should fall into place. Use the helping hands to evenly secure the PCB before soldering

1.10. Place the 40 pin GPIO socket header in its location at the center of the PCB. Make sure to line up the groove of the header with the groove marked on the board. Flip the socket header and PCB upside down, then solder all 40 pins. Use the helping hands or magnetic cones to keep the PCB in place

1.11. Place the 3 jumper cables, the resistor, and the LED on the PCB. As these are each placed, bend the ends that stick out behind the PCB to hold each piece in place:

   * Place the 6 cm long red wire in the top 5v0 hole (column J) on the top right of the PCB, and the top hole of the positive strip marked on the left side of the PCB

   * Place the 6 cm long black wire in the top GND hole (column J, 3rd hole from the top) on the top right of the PCB, and the top hole of the negative strip marked on the left side of the PCB

   * Place the 4 cm long black wire in row 24, column F on the right side of the PCB, and the leftmost hole in the last GND row above

   * Secure the resistor on row 24 as well, with the legs in columns G and I, respectively

   * Put the negative (short and straight) leg of the LED in row 24, column J, and the positive (long, bent) leg in row #16 of the GPIO area and column J

1.12. Solder each of these pieces after flipping the PCB to be upside down, and holding it in place with either helping hands, magnetic cones, or the vice

1.13. Use the diagonal cutters to clip off the extra long ends of each piece on the back of the PCB

1.14. Double-check the quality of the soldering:

   * All soldered connections should look stable (see examples in video tutorials)

   * There should not be solder connecting rows or columns that aren’t already meant to be connected

1.15. If all soldered connections look good, then use a hot glue gun to dab hot glue over all the ends of the jumper cables, the entire resistor, and the legs of the LED. This is to cover up exposed metal that will be live connections once the Pi is turned on, which reduces the likelihood of short circuiting by accidentally touching a live connection



# Step 2. Make a RFID loop antenna

## Literature and tutorials:

* RFID perch antenna: Mason Youngblood (2019) A Raspberry Pi-based, RFID-equipped birdfeeder
for the remote monitoring of wild bird populations, Ringing & Migration, 34:1, 25-32, DOI:
10.1080/03078698.2019.1759908

   * We used the same EM4102 PIT tags from Eccel Technology recommended by Mason. These PIT tags require RFID antenna inductance of 770 ± 50 microhenries (uH), as well as the CognioT RFID reader. Mason's paper describes RFID perch antennas, and most of these materials and similar methods can be used to make loop antennas

* [MakeTronica video tutorial](https://www.youtube.com/watch?v=MrDXfCmt4-U)

## Materials:

* 125kHz CognIoT RFID reader with 36 pins (can be purchased on [Tindie](https://www.tindie.com/products/CognIoT/125khz-rfid-reader-for-raspberry-pi/) or directly from the [CognIoT online store](https://cogniot.eu/wp/shop/)). You can contact CognIoT directly to order readers in bulk. Future versions of this RFID reader may be updated to fit on all 40 Rapsberry Pi 4 pins

* Raspberry Pi 4 Model B (any size RAM will do). The CognIoT RFID reader should also be compatible with other Raspberry Pi models, including the Zero (see Youngblood 2019 above)

* 3D-printed bobbin around which the magnetic wire will be wrapped to make the antenna. The outer diameter of this cylinder will be the inner diameter of the loop antenna. I used a cylindrical bobbin designed and 3D-printed by @lastralab. The bobbin's diameter is the inner diameter of the nest tunnel entrance, and it has a lip on one end to stop the wire from slipping off ([3D Designs](https://github.com/lastralab/ParentalCareTracking/tree/staging/3D))

* 3D-printed RFID antenna cap and cover ([3D Designs](https://github.com/lastralab/ParentalCareTracking/tree/staging/3D))

* M4102 PIT tags. I used Eccel Technology bands with an inner diameter of 2.3mm for zebra finches (SKU 411). If you're working with another avian species then be careful to choose an appropriate band size

* Inductance meter. I used a Proster LCR Meter LCR Multimeter (for measuring inductance, capacitance, resistance, Amazon ASIN 5060492194040)

* Hot glue gun

* Lighter

* Heat gun (optional)

* Wire strippers that can strip 24 AWG wires

* Wire cutters

* Roller holder. This may be included in some soldering stations, but you can also use a toilet paper dispenser

* Crimping tool that can handle 24 AWG crimp tins (IWISS SN-28B Dupont Crimping Tool AWG 18 to 28, Amazon ASIN: B00OMM4YUY)

* Soldering iron or station and a spool of solder (I used the side-mounted solder roller holder on an X-Tronic soldering iron station. Amazon ASIN B079VVHPPS)

* Spool of 30 AWG enameled magnet wire. I used 8oz / 1606ft spools from Remington Industries (SKU 30SNSP.25)

* Strip of thin cardboard a little longer than the diameter of the bobbin and no wider than 3/8in

* One length of 24 AWG green/white stranded twisted pair hook-up wire (Jameco Electronics, SKU BX13-68251-GW). The length of this wire will depend on your setup (e.g. how far the RFID reader will be from the entrance of the tunnel entrance)

* Two 24-26 AWG crimp tins (Digikey 0874210000)

* Heat-shrink plastic tubing

* One 3-pin rectangular connector (1.50mm)(Digikey 0874390300)

## Methods

2.1. Tape the strip of cardboard around the bobbin. This will make the antenna easier to slide off the bobbin and onto the RFID antenna cap that fits into the tunnel entrance 

2.2. Use the [circuits.dk calculator](http://www.circuits.dk/calculator_multi_layer_aircore.htm) to calculate how the number of turns will be needed to make the antenna

   * Inductance: 770 uH

   * Coil inner diameter: 40.3098 mm

   * Coil length: 4 (see MakeTronica tutorial, this was the estimated mm between each pair of turns)

   * Wire gauge: 30

   * The wire will need to be wrapped for at least 102 turns to make an antenna with the properties above. I recommend planning on 115 - 120 turns, which will allow for some extra length for tuning as needed

2.3. Secure the free end of the magnet wire to the innermost edge of the RFID cap with a dab of hot glue. Leave a ~6in long end free to connect to a lead wire

2.4. Place the spool of magnet wire on the roller dispenser. Wind the free end of the wire around the cylindrical bobbin about 115 - 120 times, and make sure to keep each turn on top of the cardboard strip. The loop antenna needs to be narrow enough so that the 3D-printed cover can fit over it

   * I used a counter on my phone to keep track of the number of turns

   * Upon reaching the total number of turns, unwind an extra length of wire from the spool that is ~6in long, and cut the wire with wire cutters

2.5. Check the inductance of the antenna with the inductance meter. Set the Proster LCR inductance to 2mH, connect the positive and negative leads to the ends of the antenna, and check the reading in mH. You can remove turns as needed 

   * The inductance should fall within 770 ± 50 uH, but I found that an antenna with 115 - 120 turns and inductance of up to 890 uH detected PIT tags reliably at a distance of ~5 - 10mm. A previous antenna I made with 102 tight turns (no cardboard on the bobbin) yielded inductance readings of 720 - 727 uH and also detected tags well (but was very difficult to slip off the bobbin)
   
   * If the wire comes loose from the cylinder or the antenna needs to be wrapped again, the wire can be wrapped around another cylindrical object (like a pencil) and held in place with tape before rewrapping the antenna. Careful with tangles and knots in the wire, keep it as smooth as possible while rewrapping

2.6. Slide the antenna off the bobbin and onto the inner cylinder of the 3D-printed RFID cap without letting it uncoil. Pull out the cardboard (it's ok if this tears), then secure the outer end of the antenna to the RFID cap with a dab of hot glue. Make sure to leave a ~6 in end for attaching a lead wire 

2.7. Burn about 1/4in or 1/2in of each loose end of the antenna with the lighter

2.8. Solder the magnet wire to two strips of 24 gauge wires

   * Each insulated strand (1 green, 1 white) will be used to hold the 3-pin connector that will fit into the RFID reader. The magnet wire used to make the antenna is too thin to fit into this connector directly

   * Use the wire strippers to strip off about 1/4in or 1/2in of insulation from each insulated strand of the 24 gauge wires

   * Wind each burned end of the magnet wire around one of the stripped 24 gauge wires before soldering

2.9. Use the crimping tool to crimp leads into the 24–26-AWG terminals or crimp tins, then insert these terminals into the left and right slots of the 3-position 1.5mm connector (the middle slot will remain empty). This connector fits into the external antenna port on the RFID reader

   * Use the wire strippers to strip a few millimeters of insulation of the loose ends of the 24 AWG leads

   * Hold each crimp tin in a crimping cavity of the right size, then insert the stripped end of the wire and crimp the terminal without cutting through the wire

   * The crimped terminals have a bump on one end. When inserting the terminals into the connector, hold these terminals upside down so that bump touches the bottom of the connector slot

2.10. Protect the weaker and/or exposed joints of this setup (soldered joints, also the terminal ends of the lead wires) with heat shrink tubing. Select 3 lengths of heat shrink tubing. These can be cut down the middle and wrapped around the 2 soldered joints between the magnet and lead wires, and secured by applying heat with the heat gun or lighter. The same can be done for the ends of the lead wire that are inserted into the connector, as long as the heat shrink tubing catches the lip of the connector (to provide more stability).

2.11. Test the antenna by plugging the connector into the external antenna port on the RFID reader. Make sure the Raspberry Pi is off when connecting or disconnecting antennas

   * Turn the Pi back on. The LED onboard the RFID reader should be red if it detects the connected antenna. If not, this LED will blink

   * Start the automated tracking software in a terminal window

   * Open another terminal window and run `tail -f /home/pi/log/nameoflogfile` to track activity

   * Pass a PIT tag over the antenna to see if the ID is printed to the log file. Keep an eye on the LED onboard the RFID reader. This should turn from red to green when a tag is detected

   * Test detection performance by passing the PIT tag over the antenna at different distances, orientations, and velocities 




# Step TKTK. Connect tracking devices to the Raspberry Pi

## Materials

TKTK

## Methods

TKTK breadboard and test connections with multimeter
Test code by running Main.sh and checking log
Solder wires to proto PCB board for more stable connections, place into robust housing



# Step 3. Assemble RPi, tracking devices, and nest container

![PCT_wiring_diagram](https://user-images.githubusercontent.com/22894897/158252273-c0f29409-758e-42ab-a7f9-9ffec5db2a84.png)

## Materials

TKTK

## Methods

TKTK
