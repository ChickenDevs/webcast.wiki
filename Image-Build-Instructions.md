If you want to be able to control everything that goes into the Pi, here is the instructions to build it from scratch.

We recommend choosing the smallest SD card possible. This will help to speed up image creation.


1. Download the [Raspberry Pi Imager](https://www.raspberrypi.org/software/).
2. Click `Choose OS`, `Ubuntu`, then `Ubuntu Server 20.10 (RPi 3/4/400)`(Make sure you get the 64-bit).
3. Plug in and choose the SD card. Click `WRITE`.
4. Transfer the SD Card to the Raspberry Pi and power it on. Get the IP address for the pi. Then ssh to the pi using `ssh ubuntu@ip-address` with the password `ubuntu`.
5. Create the user
    * Run `sudo useradd webcast -m -g sudo`
    * Run `sudo passwd webcast` and enter the password. We will be using `alma3738`.
6. Run `sudo visudo` and change
	- `%sudo	ALL=(ALL:ALL) ALL` to `%sudo	ALL=(ALL) NOPASSWD: ALL`

7. Run `sudo apt install cockpit ffmpeg`
8. Edit `/etc/systemd/system/cockpit.socket.d/listen.conf` to have the following code:
```
    [Socket]
    ListenStream=
    ListenStream=443
```
9. Restart the cockpit service
    * `sudo systemctl daemon-reload`
    * `sudo systemctl restart cockpit.socket`
10. Remove the ubuntu user and home directory
	- Close the ssh session, and login with the webcast username and password as set earlier. `ssh webcast@ip-address` with password `alma3738`.
    - Run `sudo userdel ubuntu`
    - Run `sudo rm -r /home/ubuntu`
11. Pull the code and copy it to the right places
	- Run `git clone https://github.com/ChickenDevs/webcast.git`
    - Run `cd webcast`
    - Run `sh setup.sh`
12. Clean up the image as needed, for example:
    * `sudo apt autoremove -y`
    * `sudo apt autoclean -y`
    * `sudo rm -rf /tmp/*`
13. Fill the empty space with zeros to maximize compression
    * Run `dd if=/dev/zero of=/tmp/zero` and wait for it to finish (might be a long time for large SD cards) 
    * Run `rm -f /tmp/zero`
14. Run` history -c`
15. Shutdown the Pi and move the microSD card to another system for imaging.
    * We use a USB adapter to another Linux system
16. Run `sudo dd bs=4M if=/path/to/microSD of=/path/to/output.img`
    * Replace the `if=` entry with the correct reference to the microSD card
    * Replace the `of=` entry with the desired destination
    * i.e. `sudo dd bs=4M if=/dev/sde of=/data/pi/webcast-ffmpeg-pi4.img`
17. Shrink the resulting image and prepare it to for distribution
    * Install [PiShrink]([https://github.com/Drewsif/PiShrink](https://github.com/Drewsif/PiShrink)) on the Linux system being used to prepare the image and use it to shrink and prepare the image
    * i.e. `sudo pishrink.sh -zap /data/pi/webcast-ffmpeg-pi4.img`
    * The resulting in the above example would be `/data/pi/webcast-ffmpeg-pi4.img.gz` which is ready for distribution