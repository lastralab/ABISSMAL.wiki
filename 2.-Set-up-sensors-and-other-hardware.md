![PCT_wiring_diagram](https://user-images.githubusercontent.com/22894897/158252273-c0f29409-758e-42ab-a7f9-9ffec5db2a84.png)

# 1. Set up Raspberry Pi

## Materials

* Raspberry Pi 4 (we used 2 or 4Gb)

* Power supply

* Raspberry Pi SD card (we used 32Gb or 64 Gb with rasbian pre-installed)

* SD card adapter (unless you have a laptop with a built-in port)

* Computer monitor or display 

* mini HDMI to HDMI cable

* USB mouse

* USB keyboard

## Methods

1. Insert the SD card with Rasbian pre-installed, and connect a USB keyboard, USB mouse, mini-HDMI to HDMI cable connected to a display, and power cord

2. Turn the power supply on

3. Follow the automated prompts to set up the language, keyboard, Pi password, WiFi connection, and default package installations

4. Install the parental care tracking system (see instructions in the main README of the repository)

5. Set up ssh on the Pi for remote connections (see Installation on Wiki)

6. Enable the camera by selecting the Raspberry Pi Configuration from the Preferences menu, then navigate to the Interfaces tab and selected "Enabled" next to Camera, click OK

7. While in the Raspberry Pi Configuration window, make sure the Pi is set up for interfacing with the RFID reader by checking out Interface options, then P6 Serial , and select the options to disable the login shell over serial, and enable serial hardware. Changes to the Pi configuration can also be done by accessing the configuration setup from a Terminal window (`sudo raspi-config`)

8. Save these changes and reboot the Pi

9. To continue setting up the Pi for the RFID reader, open the file /boot/config.txt and make the following changes:

    * Add `enable_uart=1` to the bottom of the file (section `[all]`), unless it's already there
    * Add `dtoverlay=disable-bt` to the bottom of the file (section `[all]`)
    * Uncomment or add the line `dtparam=i2c_arm=off` under `Uncomment some or all of these to enable the optional hardware interfaces`
    * Uncomment the line `dtparam=spi=on` in the same section as immediately above

10. Also make sure the default Python version is set to Python 3 for compatibility with the RFID reader code:

    * Check which Python versions are on the Pi: `python --version` and ``python3 --version``
    * Then list the available alternatives: `sudo update-alternatives --list python`. You'll probably get an error about an empty list
    * Update the Python alternatives to list Python3 as the default (the last version specified take priority), using the output from the commands above with python 2 and 3 versions, for instance:
       * sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1
       * sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.7 2
    * Check this update by typing `python --version``


11. Set up the Pi to communicate with the temperature sensor:

    * Open the config.txt file by running `sudo vim /boot/config.txt` or `sudo nano /boot/config.txt`
    * Add the following text to the bottom of the file: `dtoverlay=w1-gpio`, then save and close the file
    * Reboot the Pi with `sudo reboot`
    * Once the Pi has rebooted, run `modprobe` to load the right modules for communication with the sensor:
      `sudo modprobe w1-gpio`
      `sudo modprobe w1-therm`
    * Check the directory for this device to ensure setup was performed correctly. if so, the results of `ls` should include a subfolder that starts with "28", and the results of `ls 28-*` should include "w1_slave"
      `cd /sys/bus/w1/devices`
      `ls`
      `ls 28-*"
    * Check the contents of the "w1_slave file", this should contain a first line with YES or NO. If YES, then second line should have a temperature value, such as t=12000
      `cd 28-*`
      `cat w1_slave`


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

9. To ensure that the external hard drive will be accessible throughout a headless (ssh) connection to the Pi, do the following:

    * Unmount the hard drive: `umount /media/pi/Box_01`
    * Create a mount folder with the name of the external hard drive: `sudo mkdir /media/pi/Box_01`
    * Mount the external drive to the mount folder: `sudo mount /dev/sda1 /media/pi/Box_01`, make sure to use the correct volume label and drive name
    * Make the 'Data' folder inside the drive where data from the behavioral tracking system will be saved: `sudo mkdir /media/pi/Box_01/Data`
    * Change the drive permissions so that the 'pi' user can read/write to the drive: `sudo chmod -R 777 /media/pi/Box_01/Data`

10. Test the hard drive ownership and permissions by creating a test folder and copying a file into it. If you get error messages then check out Linux forums for how to reset hard drive permissions and ownership


# 5. Set up parental care tracking software on the Raspberry Pi

## Materials

## Methods

1. Run sudo apt-get install git in your RaspberryPi.

2. Go to desired directory to download this project, e.g. `cd ./Desktop/`

3. Clone this repository `git clone https://github.com/lastralab/ParentalCareTracking.git`

4. Ensure you're on the main branch `git checkout main`

5. Run `git fetch` to get all remote changes

6. Run `git pull origin main` to make all remote changes

7. Check you're on the main branch with `git branch`, then create a local version of the main branch with `git checkout -b local-main`. This is to ensure that any pushes made to the remote repository don't accidentally overwrite the main branch

8. From root directory /path/to/ParentalCareTracking/ run:
    * sudo bash run_install.sh
    * Enter your password (we recommend to set a password for your raspberry pi)
    * Insert setup information accordingly
    * Raspberry pi will be restarted automatically to apply changes
    * If you are using ssh connection, you might need to mount the external drive
    * Run bash Main.sh without sudo to start collecting data

9. You will need to rerun the run_install script any time you pull changes from GitHub. If you execute run_install more than once on the same Pi, you'll also need to remove extra lines in the crontab file (see the Troubleshooting section in this Wiki)

# 4. Connect tracking devices to the Raspberry Pi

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

* Inductance meter. I used a Proster LCR Meter LCR Multimeter (for measuring inductance, capacitance, resistance, Amazon ASIN 5060492194040)

* Hot glue gun

* Lighter

* Heat gun (optional)

* Wire strippers that can strip 24 AWG wires

* Wire cutters

* Roller holder. This may be included in some soldering stations, but you can also use a toilet paper dispenser

* Crimping tool that can handle 24 AWG crimp tins (IWISS SN-28B Dupont Crimping Tool AWG 18 to 28, Amazon ASIN: B00OMM4YUY)

* Soldering iron or station and a spool of solder (I used the side-mounted solder roller holder on an X-Tronic soldering iron station. Amazon ASIN B079VVHPPS)

### Materials

* Spool of 30 AWG enameled magnet wire. I used 8oz / 1606ft spools from Remington Industries (SKU 30SNSP.25)

* Strip of thin cardboard a little longer than the diameter of the bobbin and no wider than 3/8in

* One length of 24 AWG green/white stranded twisted pair hook-up wire (Jameco Electronics, SKU BX13-68251-GW). The length of this wire will depend on your setup (e.g. how far the RFID reader will be from the entrance of the tunnel entrance)

* Two 24-26 AWG crimp tins (Digikey 0874210000)

* Heat-shrink plastic tubing

* One 3-pin rectangular connector (1.50mm)(Digikey 0874390300)

### Methods

1. Tape the strip of cardboard around the bobbin. This will make the antenna easier to slide off the bobbin and onto the RFID antenna cap that fits into the tunnel entrance 

2. Use the [circuits.dk calculator](http://www.circuits.dk/calculator_multi_layer_aircore.htm) to calculate how the number of turns will be needed to make the antenna

   * Inductance: 770 uH

   * Coil inner diameter: 40.3098 mm

   * Coil length: 4 (see MakeTronica tutorial, this was the estimated mm between each pair of turns)

   * Wire gauge: 30

   * The wire will need to be wrapped for at least 102 turns to make an antenna with the properties above. I recommend planning on 115 - 120 turns, which will allow for some extra length for tuning as needed

3. Secure the free end of the magnet wire to the innermost edge of the RFID cap with a dab of hot glue. Leave a ~6in long end free to connect to a lead wire

4. Place the spool of magnet wire on the roller dispenser. Wind the free end of the wire around the cylindrical bobbin about 115 - 120 times, and make sure to keep each turn on top of the cardboard strip. The loop antenna needs to be narrow enough so that the 3D-printed cover can fit over it

   * I used a counter on my phone to keep track of the number of turns

   * Upon reaching the total number of turns, unwind an extra length of wire from the spool that is ~6in long, and cut the wire with wire cutters

5. Check the inductance of the antenna with the inductance meter. Set the Proster LCR inductance to 2mH, connect the positive and negative leads to the ends of the antenna, and check the reading in mH. You can remove turns as needed 

   * The inductance should fall within 770 ± 50 uH, but I found that an antenna with 115 - 120 turns and inductance of up to 890 uH detected PIT tags reliably at a distance of ~5 - 10mm. A previous antenna I made with 102 tight turns (no cardboard on the bobbin) yielded inductance readings of 720 - 727 uH and also detected tags well (but was very difficult to slip off the bobbin)
   
   * If the wire comes loose from the cylinder or the antenna needs to be wrapped again, the wire can be wrapped around another cylindrical object (like a pencil) and held in place with tape before rewrapping the antenna. Careful with tangles and knots in the wire, keep it as smooth as possible while rewrapping

6. Slide the antenna off the bobbin and onto the inner cylinder of the 3D-printed RFID cap without letting it uncoil. Pull out the cardboard (it's ok if this tears), then secure the outer end of the antenna to the RFID cap with a dab of hot glue. Make sure to leave a ~6 in end for attaching a lead wire 

7. Burn about 1/4in or 1/2in of each loose end of the antenna with the lighter

8. Solder the magnet wire to two strips of 24 gauge wires

   * Each insulated strand (1 green, 1 white) will be used to hold the 3-pin connector that will fit into the RFID reader. The magnet wire used to make the antenna is too thin to fit into this connector directly

   * Use the wire strippers to strip off about 1/4in or 1/2in of insulation from each insulated strand of the 24 gauge wires

   * Wind each burned end of the magnet wire around one of the stripped 24 gauge wires before soldering

9. Use the crimping tool to crimp leads into the 24–26-AWG terminals or crimp tins, then insert these terminals into the left and right slots of the 3-position 1.5mm connector (the middle slot will remain empty). This connector fits into the external antenna port on the RFID reader

   * Use the wire strippers to strip a few millimeters of insulation of the loose ends of the 24 AWG leads

   * Hold each crimp tin in a crimping cavity of the right size, then insert the stripped end of the wire and crimp the terminal without cutting through the wire

   * The crimped terminals have a bump on one end. When inserting the terminals into the connector, hold these terminals upside down so that bump touches the bottom of the connector slot

10. Protect the weaker and/or exposed joints of this setup (soldered joints, also the terminal ends of the lead wires) with heat shrink tubing. Select 3 lengths of heat shrink tubing. These can be cut down the middle and wrapped around the 2 soldered joints between the magnet and lead wires, and secured by applying heat with the heat gun or lighter. The same can be done for the ends of the lead wire that are inserted into the connector, as long as the heat shrink tubing catches the lip of the connector (to provide more stability).

11. Test the antenna by plugging the connector into the external antenna port on the RFID reader. Make sure the Raspberry Pi is off when connecting or disconnecting antennas

   * Turn the Pi back on. The LED onboard the RFID reader should be red if it detects the connected antenna. If not, this LED will blink

   * Start the automated tracking software in a terminal window

   * Open another terminal window and run `tail -f /home/pi/log/nameoflogfile` to track activity

   * Pass a PIT tag over the antenna to see if the ID is printed to the log file. Keep an eye on the LED onboard the RFID reader. This should turn from red to green when a tag is detected

   * Test detection performance by passing the PIT tag over the antenna at different distances, orientations, and velocities 