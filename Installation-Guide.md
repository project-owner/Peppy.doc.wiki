### Hardware

This guide assumes that the following hardware is in use:
* Raspberry Pi 3 (the steps for Pi 2 should be the same but it was not tested)
* Adafruit 3.5" PiTFT Touchscreen with resolution 420x320
* HiFiBerry Amp+ amplifier. Speakers connected to amplifier.
* IR sensor attached to GPIO pin 23 (optional)
* Rotary encoders connected to GPIO (optional)

### Prepare Flash Card

I've used 8GB SD Card. Smaller cards can be used as well. Windows machine was used to prepare flash card. Download disk image with Raspbian (file 2016-11-08-pitft-35r.zip) from 
```
https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi/easy-install
```
by clicking on link **Download Jessie-based PiTFT 3.5" Resistive Image for Pi1 1, Pi 2 and Pi 3 (Sept 23, 2016 image, made Nov 10)'**

Extract image file **2016-11-08-pitft-35r.img**

Using Win32 Disk Imager write image to SD card. If any issue was faced then run program as administrator.
If card access issue was faced then format SD card by using SD Card Formatter before writing image. It can be downloaded from this site:
```
https://www.sdcard.org/downloads/formatter_4/
```

### Start player.
Insert SD card to Raspberry Pi. Switch on hardware. Graphical desktop should be displayed on the touchscreen.

### Configure Raspbian

Connect through SSH using Putty (login as: pi password: raspberry).
Run the following command:
```
sudo raspi-config 
```
Select the following items in menu:
1. Expand Filesystem
3. Boot Options - B2 Console Autologin 
5. Internatialization Options. I2 Change Timezone

Click 'Finish'. When asked - Would you like to reboot now? select - Yes. 

Putty terminates the session. After rebooting the console will be displayed in the touchscreen instead of Graphical desktop.

### Update Raspbian

Connect to Raspberry Pi through SSH using Putty (login as: pi password: raspberry). Run the following command:
```
sudo apt-get update
```
When finished reboot the system:
```
sudo reboot
```
Putty terminates the session.

### Update SDL for Pygame (to make touchscreen usable)

Connect through SSH using Putty (login as: pi password: raspberry).
Create file installsdl.sh in folder /home/pi:
```
nano installsdl.sh
```
add the content from this file:
```
https://github.com/project-owner/Peppy.doc/blob/master/files/installsdl.sh
```
Make file executable:
```
chmod +x installsdl.sh
```
Run file:
```
sudo ./installsdl.sh
```

### Configure Python

Relink Python from 2.7 to 3.4:
```
sudo ln -s -f /usr/bin/python3.4 /usr/bin/python
```

### Install VLC and VLC Python binding:

To install VLC run the following command:
```
sudo apt-get install vlc
```
When asked - Do you want to continue? [Y/n] type: Y

Install VLC Python Binding:
```
sudo git clone https://github.com/oaubert/python-vlc.git
cd python-vlc/generated/2.2
sudo python setup.py install
```

### Configure HiFiBerry Amp

Configure amplifier driver by adding the following line to the file /boot/config.txt:
```
sudo nano /boot/config.txt
```
Add the line to the end of file:
```
dtoverlay=hifiberry-amp
```
Comment out the following line to disable the default onboard audio system:
```
#dtparam=audio=on
```
Create file /etc/asound.conf:
```
sudo nano /etc/asound.conf
```
Add the following content to the file:
```
pcm.!default  {
 type hw card 0
}
ctl.!default {
 type hw card 0
}
```

### Configure LIRC and Pylirc (required only if you plan to use IR Remote Control)

Install LIRC:
```
sudo apt-get install lirc
```
When asked - Do you want to continue? [Y/n] type: Y
Modify lirc properties in /boot/config.txt:
```
sudo nano /boot/config.txt
```
More likely the lirc property was defined in the file. Either comment it out and add new one or modify it to the following (assuming that IR sensor connected to GPIO pin 23):
```
dtoverlay=lirc-rpi,gpio_in_pin=23
```

Prepare remote control specific files:
1. /etc/lirc/hardware.conf
2. /etc/lirc/lircd.conf
3. /etc/lirc/lircrc

Install pylirc:
```
sudo apt-get install python-dev
sudo apt-get install liblircclient-dev
```
Download file pylirc2-0.1.tar.gz and transfer it to raspberry pi using WinSCP to folder /home/pi/. Link to the file:
```
https://pypi.python.org/packages/a9/e1/a19ed9cac5353ec07294be7b1aefc8f89985987b356e916e2c39b5b03d9a/pylirc2-0.1.tar.gz
```
Extract file running the following command in folder /home/pi:
```
tar -xzf pylirc2-0.1.tar.gz
```
Files will be extracted to the folder /home/pi/pylirc2-0.1. Go to that folder:
```
cd pylirc2-0.1/
```
Create the backup copy of the existing file:
```
mv pylircmodule.c pylircmodule.c.bak
```
Create new file pylircmodule.c
```
nano pylircmodule.c
```
with content from this file:
```
https://github.com/project-owner/Peppy.doc/blob/master/files/pylircmodule.c
```
Rebuild Pylirc:
```
sudo python setup.py install
sudo mv /usr/local/lib/python3.4/dist-packages/pylircmodule.cpython-34m.so /usr/local/lib/python3.4/dist-packages/pylirc.cpython-34m.so
```
Reboot the system:
```
sudo reboot
```
Putty terminates session.

### Install Peppy Player

Connect through SSH using Putty (login as: pi password: raspberry).
Install Peppy Player by running the following command from folder /home/pi:
```
git clone https://github.com/project-owner/Peppy.git
```
That will install the latest version of Peppy Player (Bosch Edition as of 11/08/2017) in folder /home/pi/Peppy.
Change screen resolution according to the resolution of your screen by modifying the following properties in file /home/pi/Peppy/config.txt:
```
nano /home/pi/Peppy/config.txt
```
set width and height properties in screen.info section (assuming screen resolution is 480x320):
```
[screen.info]
width = 480
height = 320
```
If you use touchscreen then both properties use.touchscreen and use.mouse should be set to True in section 'usage':
```
use.touchscreen = True
use.mouse = True
```
If you use IR remote control and rotary encoders then relative properties should be set to True as well:
```
use.lirc = True
use.rotary.encoders = True
```
If you are planning to control Peppy Player using web browser running on any other device then set property use.web:
```
use.web = True
```
All other properties can be left untouched.

As this guide assumes that VLC player will be in use the property player.name should be set to vlc in file /home/pi/Peppy/players.txt:
```
player.name = vlc
```
Also the property server.command in section vlc.linux should be changed according to your audio device. To see which alsa audio devices are used by your system run the following command:
```
aplay -L
```
That will give the list of alsa device names. Here is example from my system:
```
pi@raspberrypi:~ $ aplay -L
null
    Discard all samples (playback) or generate zero samples (capture)
pulse
    PulseAudio Sound Server
sysdefault:CARD=sndrpihifiberry
    snd_rpi_hifiberry_amp,
    Default Audio Device
dmix:CARD=sndrpihifiberry,DEV=0
    snd_rpi_hifiberry_amp,
    Direct sample mixing device
dsnoop:CARD=sndrpihifiberry,DEV=0
    snd_rpi_hifiberry_amp,
    Direct sample snooping device
hw:CARD=sndrpihifiberry,DEV=0
    snd_rpi_hifiberry_amp,
    Direct hardware device without any conversions
plughw:CARD=sndrpihifiberry,DEV=0
    snd_rpi_hifiberry_amp,
    Hardware device with all software conversions
```
Use device name 'hw' in file /home/pi/Peppy/players.txt in section vlc.linux. Run:
```
nano /home/pi/Peppy/players.txt
```
Set:
```
[vlc.linux]
server.command = --aout=alsa --alsa-audio-device=hw --verbose=-1
```
Make sure that Peppy Player works fine by running the following command in folder /home/pi/Peppy:
```
sudo python peppy.py
```
You should see Peppy UI in the touchscreen. Test the main functionality by selecting the corresponding modes - Radio, Audio Files etc. Check that touchscreen works fine, remote control works fine etc.

Stop Peppy Player by typing Ctrl-C.

Setup automatic Peppy Player startup when system boots:
```
sudo nano /etc/rc.local
```
Add the following lines:
```
sleep 10
cd /home/pi/Peppy/
sudo python peppy.py
```
To disable all booting messages during startup remove properties fbcon=map:10 and fbcon=font:VGA8x8 from the corresponding line in file /boot/cmdline.txt:
```
sudo nano /boot/cmdline.txt
```
It should look like this:
```
dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles
```

### Reboot

The last step:
```
sudo reboot
```
Congratulations! You are done. Well... hopefully :)




