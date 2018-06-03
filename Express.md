Here is the sequence of steps for Express installation:
1. Download compressed Peppy Player disk image for Adafruit 3.5" LCD - [vermeer-adafruit.3.5.zip](https://github.com/project-owner/Peppy/releases/download/2018.06.02/vermeer-adafruit.3.5.zip). The details of this disk image can be found [here](https://github.com/project-owner/PeppyPlayers.doc/wiki/Disk-Images).
2. Extract disk image from zip file ```vermeer-adafruit.3.5.zip -> vermeer-adafruit.3.5.img```
3. Write disk image to Micro SD flash card. The minimum size of card should be 4GB.
4. Insert flash card with image into Raspberry Pi and switch power on. Wait about 1 minute until initial booting process finishes and Peppy Player UI shows up on Adafruit LCD.
5. Login to Raspberry Pi through SSH using **```putty```**. Specify user **```pi```** and password (e.g. **```Vermeer```** for Vermeer Edition). Change password running **```raspi-config```** from command line. Set timezone.
6. All Peppy Player disk images have configuration for on-board Raspberry Pi audio system. To configure HiFiBerry Amp2 amplifier follow the steps described [here](https://github.com/project-owner/Peppy.doc/wiki/HiFiBerry-Amp).
7. In order to use IR remote control [IR sensor](https://github.com/project-owner/Peppy.doc/wiki/Infrared-Sensor) should be connected to GPIO pin #23. To enable IR remote control functionality remove comment from the following line in file **/boot/config.txt**: ```dtoverlay=lirc-rpi,gpio_in_pin=23```. If you have IR remote control for WD TV LIVE player you can start using it right away. Otherwise you need to provide your own LIRC configuration files. The parameter **```use.lirc```** in Peppy configuration file **```config.txt```** should be set to **True**.
8. To enable Rotary Encoders parameter **```use.rotary.encoders```** in Peppy configuration file **```config.txt```** should be set to **True**.
9. Reboot.

After completing all these steps Peppy Player should be ready to use.


[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Installation-Guide) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Expert)