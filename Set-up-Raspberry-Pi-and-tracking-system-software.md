# Parental Care Tracking - Installation for Raspberry Pi

![TM3_DataFlow_Diagram](https://user-images.githubusercontent.com/22894897/154729027-37bd6c01-7db3-4528-8d03-09023e38c728.png)
Before proceeding with the installation, you should configure your email and the raspberry pi for external access.

### SSH Enable - Raspberry Pi 

Raspberry Pi OS has the SSH server disabled by default. It can be enabled manually from the desktop: (extracted from https://www.raspberrypi.com/documentation/computers/remote-access.html)

1. Launch `Raspberry Pi Configuration` from the `Preferences` menu
2. Navigate to the `Interfaces` tab
3. Select `Enabled` next to `SSH`
4. Click `OK`
5. Follow instructions from https://www.raspberrypi.com/documentation/computers/remote-access.html to find the IP address.

Remote Access Setup - SSH

- Change Raspberry Pi default password to avoid unwanted users
- Write all passwords in a safe place
- Follow steps from <a href="https://www.raspberrypi.com/documentation/computers/remote-access.html">Raspberry Pi Documentation - Remote Access</a>:

  - Find IP address
  - Enable SSH
- > hostname -I
  >
- > nmap -sn {hostname}/24
  >

  - > Nmap scan report for {machine} (hostname)
    >
- > ping {machine}
  >
- Connection from computer using the same network

  - > ssh pi@{hostname}
- Download files using scp
  - > scp pi@{hostname}:/pi/path/to/files/single_file.csv /any/local/dir
  - > scp -r pi@{hostname}:/pi/path/to/folder /any/local/dir


### SSMTP configuration

Authorize access to your Google account

1. Sign in to your Google Account.<br>
2. Go to **Security** >  **Less secure app access** . Click  **Turn on access** .<br>
<img width="778" alt="allow access" src="https://user-images.githubusercontent.com/22894897/155022065-514ede27-ad2c-45dc-8197-f112b013e61f.png"><br>
<img width="778" alt="gmail account settings" src="https://user-images.githubusercontent.com/22894897/155022067-a634a449-b1cf-4ac4-a92f-c7e35e146d30.png"><br>
3. Open email settings<br>
<img width="778" alt="imap settings" src="https://user-images.githubusercontent.com/22894897/155022063-a3b20b5f-52c9-4b19-be70-763dc68199b0.png"><br>
4. Enable POP/IMAP<br>
<img width="778" alt="imap pop enabled" src="https://user-images.githubusercontent.com/22894897/155022062-5361bc21-1b74-405f-baa5-7a90b06e6b31.png"><br>



   Notes:

      1. Less secure app access is not available for accounts with 2-step verification
         enabled. Such accounts need an application-specific password to grant
         access.

<h2>Installation Overview</h2>

1. Run `sudo apt-get install git` in your RaspberryPi.
2. Go to desired directory to download this project.
3. Clone this repository `git clone https://github.com/lastralab/ParentalCareTracking.git`
4. From root directory `/path/to/ParentalCareTracking/` run:

   1. `sudo bash run_install.sh`
   2. Enter your password (we recommend to set a password for your raspberry pi)
   3. Insert information accordingly

### Installation Details

The file run_install.sh will install all the packages you need to run our modules and will ask you for some information to setup the email service and ssh access:

1. ntfs-3g
2. python3
3. gparted
4. screen
5. ssmtp
6. nmap

*"Press 'Enter' to skip configuration."*

This means that if you already set up what it's asking, you can press Enter to skip.

SSMTP Configuration

1. Enter the email address to send emails from (gmail)

   * The email you will use to send email alerts to the same and/or other email addresses.
   * Example: miemail@gmail.com
2. Enter the email password

* It won't be shown in the screen, this will provide the RaspberryPi access to your email for the only purpose to use it to send email alerts.

3. Enter email(s) to send error alerts.

* You can add as many emails as you want, but they have to be sorrounded by single quotes and separated by a comma.
* Example: 'email1@email.com', 'email2@email.com'
* The provider doesn't matter, could be any valid email address.

4. Enter the new hostname

* For security reasons, we recommend to change the hostname to add a unique identity and be able to connect to it via SSH.
* Example: rasbperrypi01
* If you want to keep the default one, you should enter it, instead of skipping it.

After entering these items, the RaspberryPi will auto-restart in 5 seconds.

---

<h2>Cron Configuration</h2>

* As far as the logging functionality goes, for now it's necessary to restart the screens (except video) every day, in order for them to start logging in a file for each day's date. Cron solves this problem by restarting them chronologically at midnight.<br>
* To verify Cron was configured correctly after running run_install.sh, run `cat /etc/crontab` and the last line should look something like: <br>
`0 0     * * *   pi /usr/bin/bash /path/to/ParentalCareTracking/cron.sh >> /home/pi/log/pct_cron.log` <br>
* To see PCT cron logging use `tail -f /home/pi/log/pct_cron.log`
* If you run run_install.sh more than once, make sure there's only one line in /etc/crontab that specifies the PCT cron job, other wise remove the duplicated lines with vim/nano editor as sudo.

<h2>Troubleshooting</h2>

<h3>No sockets found after executing Main.sh</h3>

This error usually indicates that one of the devices to the Pi wasn't set up correctly, which caused one or more screens to fail. Check that you set up all devices correctly. For instance, for the temperature sensor to work, it needs to be connected to 3.3V power and GPIO pin #4 for 1-wirre data transfer, and the Pi needs to be set up to communicate with this device before running Main.sh.

### External Drive not found
When using ssh connection to the raspberry pi, the external drive might not be found in /media/pi/. A few extra steps are required in order for it to be used by the Backups.py script. <br />
1. Mount the external drive (ED) using sudo ```sudo mount /dev/sda1 /media/pi/YourEDName``` <br />
2. Give it permissions so that username 'pi' can write in it: <br />
```$ sudo -s``` <br />
```# chmod -R 777 /media/pi/YourEDName/Data``` <br />
```# exit``` <br />
Note: Exit root mode so you won't run anything else under the root user
<br />
<h3>LED still ON after detaching all screens</h3>

- Open terminal in root folder, run:
  - > screen -r irbb
    >
  - Ctrl + C

<h2>Searching logs</h2>

* Run `$ grep -nir "ERROR" /home/pi/log/` to find errors
* Use specific strings to search in "" (examples: "Video recording", "Temperature", etc) <br>
<img width="500" alt="grep" src="https://user-images.githubusercontent.com/22894897/154987819-703610fe-1a7d-4407-a85c-dc9c7d6a0e96.png"><br>
* Use tail to see logs in real time `tail -f /home/pi/log/pct_Box_01.log`<br>
<img width="333" alt="tail log" src="https://user-images.githubusercontent.com/22894897/155578541-698f634b-d603-499c-9d6e-5c86c8a87d0a.png"><br>
* Use specific strings to tail `tail -f /home/pi/log/pct_Box_01.log |grep "Videos recorded"`<br>
<img width="500" alt="tail string" src="https://user-images.githubusercontent.com/22894897/155577863-3889c349-5b2f-4091-aaf6-8afb96942358.png">

<h2>Monitoring external drive space</h2>

* `du -s -h /media/pi/<YourDriveName>/<DataPath>/*` <br>
```bash
950K    /media/pi/Box_00/Data/IRBB
4.4M    /media/pi/Box_00/Data/Logs
88K     /media/pi/Box_00/Data/RFID
996K    /media/pi/Box_00/Data/Temp
35G     /media/pi/Box_00/Data/Video
```
* `df -h /media/pi/Box_00/` <br>
```bash
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       932G   35G  897G   4% /media/pi/Box_00
```
<br>

***



