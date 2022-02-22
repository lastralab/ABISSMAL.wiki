![TM3_DataFlow_Diagram](https://user-images.githubusercontent.com/22894897/154729027-37bd6c01-7db3-4528-8d03-09023e38c728.png)

# 1. Set up Raspberry Pi

## Materials

* Raspberry Pi 4 (we used 2 or 4Gb)

* Power supply

* Raspberry Pi SD card (we used TKTK)

* SD card adapter (unless you have a laptop with a built-in port)

* Computer monitor or display 

* mini HDMI to HDMI cable

* USB mouse

* USB keyboard

## Methods

1. Format the SD card on another computer??

2. Connect the USB mouse and keyboard as well as the display (via the HDMI to mini HDMI cable). Connect the power supply to turn on the Pi



TKTK Need to include software setup, changes necessary to run RFID reader, cloning local version of this repo, updating arguments in specific files (time to pause camera or do backups, box ids, email?? etc), WiFi connection, ssh connection


# 2. Prepare external hard drives

## Materials

- One external hard drive per Raspberry Pi. We used Seagate 1Tb external hard drives

- Raspberry Pi computers 

## Methods

1. Turn on the Pi, then plug the external hard drive into one of the USB 3.0 ports

2. Remove the following folders and files inside the hard drive:

   - Start_Here_Mac.app
   - Start_Here_Win.exe
   - Autorun.inf

3. Get the volume label by running `sudo fdisk -l` in the terminal. The volume label should correspond to a hard drive with 900Gb - 1Tb of storage space, such as "/dev/sda1"

4. Check out the volume format. If the drive is in NFTS format (as are the Seagate hard drives), then make sure that the most recent version of NFTS support is installed on the Pi:

    `sudo apt-get update`
    `sudo apt-get upgrade`
    `sudo apt-get install ntfs-3g`

5. Install a disk utility to change the name of the external hard drive. Disk utilities can also be used to reformat hard drives, but make sure any data you have on them is backed up first. Install gparted:

   `sudo apt-get install gparted`
 
Reboot the Pi.

6. When the Pi restarts, open gparted by going to the home menu, then System Tools, and enter the pi user password when prompted

7. Select the correct volume label from the top right drop down menu. The volume label is from the fdisk -l command above (like "/dev/sda").

8. Relabel the external hard drive:

   * Right-click on the image of the nfts file system
   * Select "Unmount" in the pop-up menu
   * Right-click again and select "Label File System"
   * Type in the new name you'd like to assign to the hard drive. We named hard drives by recording boxes or chambers (e.g. "Box_01")
   * Click the green check that pops up to apply all operations
   * Reboot the Pi

9. Test the hard drive ownership and permissions by creating a test folder and copying a file into it. If you get error messages then check out Linux forums for how to reset hard drive permissions and ownership


# 3. Connect tracking devices to the Raspberry Pi

## Materials

TKTK

## Methods

TKTK breadboard and test connections with multimeter
Test code by running Main.sh and checking log
Solder wires to proto PCB board for more stable connections, place into robust housing


# 4. Build nest container

## Materials

* 3in diameter PVC pipe, TKTK in long 

* Rounded 3in diameter PVC cap

* 3D-printed roof

* 1.5in diameter PVC pipe, TKTK in long 

* Small hinges and screws (size range? TKTK)

* Tools? TKTK 


## Methods

* Nest chamber: 

   * 3in diameter PVC pipe, TKTK in long 

      * A 1.5in diameter hole should be drilled into one side. Tools used? TKTK

      * On the opposite end of this . Tools used? TKTK

   * Rounded 3in diameter PVC cap that slides over the bottom of the PVC pipe (where nest should be built) 

   * 3D-printed roof that fits into the top end of the PVC pipe (TO DO)

   * 1.5in diameter PVC pipe, TKTK in long (tunnel entrance)

*  


# 5. Assemble RPi, tracking devices, and nest container

## Materials

TKTK

## Methods

TKTK



# Additional protocols:

## Make a RFID loop antenna

### Literature and tutorials:

* RFID perch antenna: Mason Youngblood (2019) A Raspberry Pi-based, RFID-equipped birdfeeder
for the remote monitoring of wild bird populations, Ringing & Migration, 34:1, 25-32, DOI:
10.1080/03078698.2019.1759908

   * We used the same EM4102 PIT tags from Eccel Technology recommended by Mason. These PIT tags require RFID antenna inductance of 770 ± 50 microhenries (uH), as well as the CognioT RFID reader. Mason's paper describes RFID perch antennas, and most of these materials and similar methods can be used to make loop antennas

* [MakeTronica video tutorial](https://www.youtube.com/watch?v=MrDXfCmt4-U)

### Tools and equipment

* 125kHz CognIoT RFID reader with 36 pins (can be purchased on [Tindie](https://www.tindie.com/products/CognIoT/125khz-rfid-reader-for-raspberry-pi/) or directly from the [CognIoT online store](https://cogniot.eu/wp/shop/)). You can contact CognIoT directly to order readers in bulk. Future versions of this RFID reader may be updated to fit on all 40 Rapsberry Pi 4 pins

* Raspberry Pi 4 Model B (any size RAM will do). The CognIoT RFID reader should also be compatible with other Raspberry Pi models, including the Zero (see Youngblood 2019 above)

* 3D-printed bobbin around which the magnetic wire will be wrapped to make the antenna. The outer diameter of this cylinder will be the inner diameter of the loop antenna. I used a cylindrical bobbin designed and 3D-printed by @lastralab. The bobbin's diameter is the inner diameter of the nest tunnel entrance, and it has a lip on one end to stop the wire from slipping off ([3D Designs](https://github.com/lastralab/ParentalCareTracking/tree/staging/3D))

* 3D-printed RFID antenna cap and cover ([3D Designs](https://github.com/lastralab/ParentalCareTracking/tree/staging/3D))

* M4102 PIT tags. I used Eccel Technology bands with an inner diameter of 2.3mm for zebra finches (SKU 411). If you're working with another avian species then be careful to choose an appropriate band size

* Inductance meter. I used a Proster LCR Meter LCR Multimeter (for measuring inductance, capacitance, resistance, Amazon AIN 5060492194040)

* Hot glue gun

* Lighter

* Heat gun (optional)

* Wire cutters

* Roller holder. This may be included in some soldering stations, but you can also use a toilet paper dispenser

* Crimping tool that can handle 24 AWG crimp tins (company and part number TKTK)

* Soldering iron or station and a spool of solder 

### Materials

* Spool of 30 AWG enameled magnet wire. I used 8oz / 1606ft spools from Remington Industries (SKU 30SNSP.25)

* Strip of thin cardboard a little longer than the diameter of the bobbin and no wider than 3/8in. Tape the cardboard around the bobbin. This will make the antenna easier to slide off the bobbin and onto the RFID antenna cap that fits into the tunnel entrance 

* One length of 24 AWG green/white stranded twisted pair hook-up wire (Jameco Electronics, SKU BX13-68251-GW). The length of this wire will depend on your setup (e.g. how far the RFID reader will be from the entrance of the tunnel entrance).

* Two 24-26 AWG crimp tins (Digikey 0874210000)

* Heat-shrink plastic tubing (size TKTK)

* One 3-pin rectangular connector (1.50mm)(Digikey 0874390300)

### Methods

1. Use the [circuits.dk calculator](http://www.circuits.dk/calculator_multi_layer_aircore.htm) to calculate how the number of turns will be needed to make the antenna

   * Inductance: 770 uH

   * Coil inner diameter: 40.3098 mm

   * Coil length: 4 (see MakeTronica tutorial, this was the estimated mm between each pair of turns)

   * Wire gauge: 30

The wire will need to be wrapped for at least 102 turns to make an antenna with the properties above. Update this number as needed after checking inductance with an inductance meter.

2. Use the Scotch tape to secure the free end of the wire to the cylinder, hot glue is better. Leave a ~6in long end

3. Place the spool of wire on the roller dispenser. Wind the free end of the wire around the cylinder 102 times. I used the side-mounted solder roller holder on an X-Tronic soldering iron station. Upon reaching the total number of turns, unwind an extra length of wire from the spool that is long enough to add 5 - 10 more turns, and cut the wire with wire cutters

   * I used a counter on my phone to keep track of the number of turns

4. Check the inductance of the antenna by measuring inductance with the inductance meter. Set the Proster LCR inductance to 2mH, connect the positive and negative leads to the ends of the antennna, and check the reading in mH. Don't take the antenna off the pipe yet. Add or remove turns as needed so that the inductance consistently falls within 770 ± 50 uH

   * I made one antenna with about 102 tight turns and got inductance readings of 720 - 727 uH, the minimum end of the range. Later I did 120 looser turns around the inner cylinder of the cap that Tania printed, and got inductance of 782 uH. This antenna was wider than my previous tries, but I didn't have to slide it from the bobbin to this cap
   
   * If the wire comes loose from the cylinder or the antenna needs to be wrapped again, the wire can be wrapped around another cylindrical object (like a pencil) before rewrapping the antenna. Careful with tangles and knots in the wire, keep it as smooth as possible while rewrapping

   * Used hot glue to secure the end of the antenna, leaving a ~6 in end 



5. When finished with tuning, slide the antenna off the pipe without letting it uncoil

6. Secure the coils with two strips of electrical tape

7. Lightly strip off or burn off insulation on the two ends of the magnet wire

8. Solder the magnet wire to two strips of 24 gauge wires

   * Each strand (1 green, 1 white) will be used to hold the 3-pin connector that will fit into the RFID reader. The magnetic wire used to make the antenna is too thin to fit into this connector directly


9. Crimp leads into the 24–26-AWG terminals, then insert these terminals into the left and right slots of the 3-position 1.5mm connector (the middle slot will remain empty). This connector fits into the external antenna port on the RFID reader

10. Decide how to protect antenna. PlastiDip like Mason recommended? Or 3D-printed housing that slides into the tunnel entrance? Also decide how to protect the soldered connections between the antenna and lead wires. Electrical tape? Heat-shrink tubing?

11. Test the antenna by plugging the connector into the external antenna on the Raspberry Pi. Start the automated tracking software and pass a PIT tag over the antenna to see if the ID is printed to the log file or .csv. Also, the red light on the reader should turn to green when a tag is detected

## 3D designs (Print-ready)
[Nest entrance inverted model - Antenna](https://github.com/lastralab/ParentalCareTracking/blob/staging/3D/nest_entrance_inverted.stl): This is a cylinder used for wrapping wire to create loop antennas of the same diameter as the inner diameter of the nest tunnel entrance (approximately 40.31mm).

Designing the cylinder:

<img src="https://user-images.githubusercontent.com/13193023/149843928-590ab7e5-481f-4eb4-837e-6dc5926548be.JPG" alt="Designing the cylinder" style="max-width:500px !important;"> 

Printing the cylinder:
![IMG_3697](https://user-images.githubusercontent.com/13193023/149843925-d96119aa-ba11-47ac-b3cc-940b6eb61bc4.JPG)

The printed cylinder fits inside the PVC pipe used as the tunnel entrance:
![IMG_3698](https://user-images.githubusercontent.com/13193023/149843922-cdc792bb-baa6-4edb-96b6-f8ec938e2e34.JPG)

The magnet wire can be wrapped around the lower part of the cylinder. The outer lip of the cylinder will stop the wire from slipping off one end:
![IMG_3699](https://user-images.githubusercontent.com/13193023/149843917-96f34bb8-2f34-4657-baa8-00243cb985c6.JPG)


