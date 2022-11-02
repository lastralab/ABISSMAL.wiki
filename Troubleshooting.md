<h3>Git Credentials before cloning</h3>
1. Create a new <a href="https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token" target="_blank">github token</a> and store it safely. <br />
2. Store settings locally: <br />
`git config --global credential.helper store`
<br />
3. Clone repository:<br />
`git clone https://github.com/lastralab/ParentalCareTracking.git` <br />
4. Insert credentials using your new token as password: <br />
<br />

<h3>run_install executed more than once on the same Pi</h3>

If you run run_install.sh more than once, make sure there's only one line in /etc/crontab that specifies the PCT cron job, otherwise remove the duplicated lines with vim/nano editor as sudo. To see cron logging during or after the tracking system is running, open a terminal window and run `tail -f /home/pi/log/pct_cron.log`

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
