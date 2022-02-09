<h2>Installing Parental Care Tracking in RaspberryPi</h2>

1. Run `sudo apt-get install git`
2. Clone this repository.
3. From root directory `/path/to/ParentalCareTracking/` run:

   1. `sudo bash run_install.sh`
   2. Enter your password (we recommend to set a password for your raspberry pi)
   3. Insert information accordingly

Remote Access Setup - SSH

</h2>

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
- From remote computer

  - > ssh pi@{hostname}
    

