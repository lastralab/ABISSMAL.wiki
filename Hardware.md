# Making a RFID loop antenna

## Literature and tutorials:

* Mason Youngblood (2019) A Raspberry Pi-based, RFID-equipped birdfeeder
for the remote monitoring of wild bird populations, Ringing & Migration, 34:1, 25-32, DOI:
10.1080/03078698.2019.1759908

   * This protocol uses the same EM4102 PIT tags from Eccel Technology recommended by Mason. These PIT tags require RFID antenna inductance of 770 ± 50 microhenries (uH)

* [MakeTronica video tutorial](https://www.youtube.com/watch?v=MrDXfCmt4-U)

## Materials

* 30 AWG enameled magnet wire. I used 8oz / 1606’ spools from Remington Industries (SKU 30SNSP.25)

* Cylinder around which wire will be wrapped. The outer diameter of this cylinder will be the inner diameter of the loop antenna. I used a cylinder designed and 3D-printed by Tania. The cylinder's diameter is the inner diameter of the nest tunnel entrance, and it has a lip to stop the wire from slipping off (see 3D printer designs in the Wiki)

* Inductance meter. I used a Proster LCR Meter LCR Multimeter (for measuring inductance, capacitance, resistance, Amazon AIN 5060492194040)

* Scotch tape

* Electrical tape

* Roller holder (toilet paper dispenser or roller holder on soldering station)

* EM4102 PIT tags (Eccel Technology, I used bands with an inner diameter of 2.3mm for the zebra finches, SKU 411)

* TKTK - add info for lead wires and connectors to RFID reader, also any materials used to cover RFID antenna

Side-mounted solder roller holder

## Protocol

1. Use the [circuits.dk calculator](http://www.circuits.dk/calculator_multi_layer_aircore.htm) to calculate how the number of turns will be needed to make the antenna

   * Inductance: 770 uH

   * Coil inner diameter: 40.3098 mm

   * Coil length: 4 (see MakeTronica tutorial, this was the estimated mm between each pair of turns)

   * Wire gauge: 30

The wire will need to be wrapped for at least 102 turns to make an antenna with the properties above. Update this number as needed after checking inductance with an inductance meter.

2. Use the Scotch tape to secure the free end of the wire to the cylinder

3. Place the spool of wire on the roller dispenser. Wind the free end of the wire around the cylinder 102 times

4. Tune the antenna by measuring inductance with the inductance meter. Don't take the antenna off the pipe yet. Add or remove turns as needed so that the inductance consistently falls within 770 ± 50 uH

5. When finished with tuning, slide the antenna off the pipe without letting it uncoil

6. Secure the coils with two strips of electrical tape

7. Burn insulation off the two ends of the magnet wire

8. Solder the magnet wire to two strips of 24 gauge wires. These will fit into the RFID reader

