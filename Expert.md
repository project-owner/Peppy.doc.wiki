### Prepare Flash Card

The recommended Micro SD flash card size is 8GB. Smaller cards can be used as well. Minimum size is 4GB. Windows machine can be used to prepare flash card. Download Raspbian Lite OS from **[here](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit)**

**WARNING** The latest Raspberry Pi OS (Bullseye) includes Python 3.9 which has some issues with **pynanosvg** library. In order to avoid this issue the previos OS can be used: https://www.raspberrypi.com/software/operating-systems/#raspberry-pi-os-legacy 

Unzip the file to get the image file.

Using Win32 Disk Imager write image to SD card. If any issue was faced then run program as administrator.
If card access issue was faced then format SD card by using SD Card Formatter before writing image to a card. It can be downloaded from this **[web site](https://www.sdcard.org/downloads/formatter_4/)**.

**IMPORTANT** After writing image to SD card create empty file with name **ssh** and copy it to the root of the SD card. This will allow to login to Raspberry Pi using SSH.

### Start player.
Insert SD card to Raspberry Pi. Switch power on. Wait until green LED (indicating CPU activity) on Raspberry Pi stops blinking.

### Configure Raspbian
Connect through SSH using Putty (login as: **pi** password: **raspberry**).

Run the following command to update Raspbian OS:
```
sudo apt-get update
sudo apt-get upgrade
```
Run command:
```
sudo raspi-config 
```
Select the following items in menu:
* **Change User Password**. To improve the system security do change the default password. Use new password instead of the default one mentioned in this guide.
* **Boot Options**
    * **Desktop CLI/Console Autologin** To login to console with automatic login as **pi** user
    * **Wait for Network at Boot**. Wait until all required network libraries being loaded
* **Localization Options**
    * **Change Timezone**. Change timezone according to your timezone. This is required for Peppy Player to show correct time in **Clock** screensaver.
* **Advanced Options**
    * **Expand Filesystem** to utilize all available space on the flash card

Click **Finish**. If asked - **Would you like to reboot now?** select - **Yes** to reboot. Otherwise run command:
```
sudo reboot
``` 

Putty terminates the current session.

### pi User Configuration

In order to run Peppy Player under **pi** user instead of **sudo** add **pi** user to the **tty** group:
```
sudo usermod -a -G tty pi
```
Also change access rights to **tty** device by changing **udev** rules:
```
sudo nano /lib/udev/rules.d/50-udev-default.rules
```
change line:
```
SUBSYSTEM=="tty", KERNEL=="tty[0-9]*", GROUP="tty", MODE="0620"
```
to:
```
SUBSYSTEM=="tty", KERNEL=="tty[0-9]*", GROUP="tty", MODE="0660"
```
Without these changes Pygame will crash with exception **Unable to open console** when started under **pi** user.

### Pygame Configuration
Install Pygame library required for Peppy Player GUI:
```
sudo apt-get install python3-pygame
```
### Install patched libsdl1.2
Pygame leverages library libsdl1.2 which has some issues with touchscreens. Therefore the patched version of libsdl1.2 should be loaded and installed (many thanks to Gerhard for making the patch):
```
wget https://www.dropbox.com/s/0tkdym8ojhcmbu2/libsdl1.2debian_1.2.15+veloci1-1_armhf.deb
sudo dpkg -i libsdl1.2debian_1.2.15+veloci1-1_armhf.deb
sudo apt-get -f install
rm libsdl1.2debian_1.2.15+veloci1-1_armhf.deb
```

### Install pip3
This package management utility is required for installing different libraries for Python 3. To install **pip3** run the following command:
```
sudo apt-get install python3-pip
```

### VLC configuration
Install VLC media player:
```
sudo apt-get install vlc
```
Install VLC Python wrapper required for Peppy Player to communicate with VLC player:
```
pip3 install python-vlc
```

### shairport-sync installation and configuration (optional)
This step is required only if you are going to use audio streaming from Apple devices using the AirPlay protocol.

Turn Off Wi-Fi Power Management:
```
sudo iwconfig wlan0 power off
```

Install shairport-sync source files, its dependencies and build/install the executable.
```
sudo apt-get install build-essential git xmltoman autoconf automake libtool libpopt-dev libconfig-dev libasound2-dev avahi-daemon libavahi-client-dev libssl-dev libsoxr-dev libglib2.0-dev
git clone https://github.com/mikebrady/shairport-sync.git
cd shairport-sync
autoreconf -fi
./configure --sysconfdir=/etc --with-alsa --with-soxr --with-avahi --with-ssl=openssl --with-systemd --with-metadata --with-dbus-interface
make
sudo make install
cd ..
rm -rf shairport-sync
```

Edit the configuration file:
```
sudo nano /etc/shairport-sync.conf
```
Set the following values:
```
name = "Peppy Player"; // name of the client
enabled = "yes"; // set this to yes to get Shairport Sync to solicit metadata from the source and to pass it on via a pipe
include_cover_art = "yes";
cover_art_cache_directory="" // to disable image caching
output_device = "default"; // the name of the alsa output device. Use "alsamixer" or "aplay" to find out the names of devices, mixers, etc.
mixer_control_name = "PCM"; // the name of the mixer to use to adjust output volume. If not specified, volume in adjusted in software.
```

Peppy player will start and stop shairport-sync server itself. Hence the service should be disabled:
```
sudo systemctl stop shairport-sync
sudo systemctl disable shairport-sync
```

### raspotify installation and configuration (optional)

This step is required only if you are going to use audio streaming from Spotify player using the Spotify Connect protocol.

Install the raspotify software:
```
curl -sL https://dtcooper.github.io/raspotify/install.sh | sh
```

Change the configuration.
```
sudo nano /etc/default/raspotify
```

Set the following values:
```
DEVICE_NAME="Peppy Player"
BITRATE="320"
```

Peppy player will start and stop raspotify server itself. Hence the service should be disabled:
```
sudo systemctl stop raspotify
sudo systemctl disable raspotify
```
### Peppy Player Installation
Install all required libraries which Peppy Player depends on:
```
sudo apt-get install eject
sudo apt-get install bluealsa
sudo apt-get install sqlite3
sudo apt-get install udisks2
sudo apt install python3-smbus
sudo apt-get install python3-serial
pip3 install tornado
pip3 install RPi.GPIO
pip3 install discogs_client
pip3 install pynanosvg
pip3 install feedparser
pip3 install mutagen
pip3 install pexpect
pip3 install Pillow
pip3 install rpi-backlight
pip3 install pyudev
pip3 install pyowm
pip3 install youtube-dl==2020.12.2
pip3 install pafy
pip3 install numpy -U
pip3 install psutil
pip3 install yahooquery
pip3 install vosk sounddevice
pip3 install beautifulsoup4
pip3 install -U requests
pip3 install internetarchive
```
To avoid sudo/root user for rpi-backlight run the command:
```
echo 'SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"' | sudo tee -a /etc/udev/rules.d/backlight-permissions.rulesecho 'SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"' | sudo tee -a /etc/udev/rules.d/backlight-permissions.rules
```

Install Peppy Player by running the following command from folder **/home/pi**:
```
git clone https://github.com/project-owner/Peppy.git
```
To start Peppy Player as a service run commands:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/peppy.service
sudo mv peppy.service /etc/systemd/system
sudo systemctl daemon-reload
sudo systemctl enable peppy.service
```
### Configure HiFiBerry Amp2

Configure amplifier driver by adding new line to the file **/boot/config.txt**:
```
sudo nano /boot/config.txt
```
add the line to the end of file:
```
dtoverlay=hifiberry-dacplus
```
Comment out the following line to disable the default onboard audio system:
```
#dtparam=audio=on
```
In order to use amixer utility for the volume control the default property **Headphone** should be changed to the property **Digital** in the configuration file /home/pi/Peppy/configuration/config.txt:
```
nano /home/pi/Peppy/configuration/config.txt
```
The volume control section should look like this:
```
[volume.control]
type = amixer
amixer.scale = linear
amixer.control = Digital
```
**WARNING!!!** Don't start playback without this change. Without this change the volume level will be at 100%.

Reboot:
```
sudo reboot
```
### Equalizer Configuration
If you are not going to use Equalizer then it can be disabled in file **/home/pi/Peppy/configuration/config.txt**:
```
[home.menu]
...
equalizer = False
```
If equalizer was disabled this section can be skipped.

To use equalizer create **.asoundrc** file in folder **/home/pi** with the following content:
```
pcm.!default {
  type plug
  slave.pcm plugequal;
}
ctl.!default {
  type hw card 0
}
ctl.equal {
  type equal;
}
pcm.plugequal {
  type equal;
  slave.pcm "plughw:0,0";
}
pcm.equal {
  type plug;
  slave.pcm plugequal;
}
```
Define **equal** device in file **/home/pi/Peppy/configuration/players.txt**:
```
[vlc.linux] 
server.command = --aout=alsa --alsa-audio-device=equal --verbose=-1
```

### Peppyalsa Plugin Configuration
**peppyalsa** plugin should be installed in order to use VU Meter and Spectrum Analyzer screensavers. More detailed description about **peppyalsa** plugin can be found on its [wiki pages](https://github.com/project-owner/peppyalsa.doc/wiki).
Here are the commands which will build the plugin and copy it to the folder **/usr/local/lib**:
```
cd /home/pi
git clone https://github.com/project-owner/peppyalsa.git
cd peppyalsa
sudo apt-get install build-essential autoconf automake libtool libasound2-dev libfftw3-dev
aclocal && libtoolize
autoconf && automake --add-missing
./configure && make
sudo make install
```
Get the ALSA configuration file which supports **peppyalsa** plugin:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/alsa-config/.asoundrc-peppyalsa
mv .asoundrc-peppyalsa /home/pi/.asoundrc
```
If you use both plugins: **equalizer** and **peppyalsa** then get the file which supports two plugins:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/alsa-config/.asoundrc-equal-peppyalsa
mv .asoundrc-equal-peppyalsa /home/pi/.asoundrc
```
Finally define **default** as output device in the configuration file **/home/pi/Peppy/configuration/players.txt**:
```
vlc.linux] 
server.command = --aout=alsa --alsa-audio-device=default --verbose=-1
```

### Adafruit 3.5" LCD Configuration
Download and run Adafruit LCD driver installation script:
```
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/adafruit-pitft.sh
chmod +x adafruit-pitft.sh
sudo ./adafruit-pitft.sh
```
In displayed menu select the following options:
```
Select configuration:
PiTFT 3.5" resistive touch (320x480)
Select rotation:
270 degrees (landscape)
```
Reboot:
```
sudo reboot
```

### Splash Screen Configuration
Install program which will display splash image during booting:
```
sudo apt-get install fbi
```
Download service file for splash screen:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/splash.service
```
Move that file to the services folder:
```
sudo mv splash.service  /etc/systemd/system
```
Enable and start Splash Screen service:
```
sudo systemctl enable splash
sudo systemctl start splash
```

### Configure LIRC and Pylirc (required only if you will use IR Remote Control)

Install LIRC - the library which handles IR remote controls:
```
sudo apt-get install lirc
sudo mv /etc/lirc/lirc_options.conf.dist /etc/lirc/lirc_options.conf
sudo mv /etc/lirc/lircd.conf.dist /etc/lirc/lircd.conf
sudo apt-get install lirc
```
After LIRC installation new folder will be created with the following content:
```
pi@raspberrypi:~ $ ls /etc/lirc
irexec.lircrc       lircd.conf    lircd.conf.dist  lircmd.conf.dist   lirc_options.conf.dist
irexec.lircrc.dist  lircd.conf.d  lircmd.conf      lirc_options.conf
```
Three IR Remote Control configuration files should be created. You can use provided files for WD TV Live as an example.

First you need to create file with extension **conf**. This file is specific for each IR Remote Control type. The file should be placed in folder **/etc/lirc/lircd.conf.d**. [Here](https://github.com/project-owner/Peppy.doc/blob/master/files/lircd.conf) is the example content of that file for WD TV Live remote control.

[This web site](https://sourceforge.net/p/lirc-remotes/code/ci/master/tree/remotes/) can be used for downloading this file for specific remote control type.

The second file **lircrc** is required for Peppy Player to handle remote control events. You can download the file this way:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/lircrc
sudo mv lircrc /etc/lirc
```
The third file can be downloaded the same way:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/hardware.conf
sudo mv hardware.conf /etc/lirc
```
Modify file **/etc/lirc/lirc_options.conf** by setting the following values:
```
driver = default
device = /dev/lirc0
```
Find the following line in file **/boot/config.txt**:
```
#dtoverlay=lirc-rpi
```
And change it to the following line assuming that IR sensor connected to GPIO pin #23:
```
dtoverlay=gpio-ir,gpio_pin=23
```
Install Pylirc dependencies:
```
sudo apt-get install python3-dev
sudo apt-get install liblircclient-dev
```
Install Pylirc:
```
wget https://files.pythonhosted.org/packages/a9/e1/a19ed9cac5353ec07294be7b1aefc8f89985987b356e916e2c39b5b03d9a/pylirc2-0.1.tar.gz
tar xvf pylirc2-0.1.tar.gz
cd pylirc2-0.1
```
Replace file pylircmodule.c:
```
rm pylircmodule.c
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/pylircmodule.c
```
Install Pylirc (assuming Python 3.7 is in use):
```
sudo python3 setup.py install
sudo mv /usr/local/lib/python3.7/dist-packages/pylircmodule.cpython-37m-arm-linux-gnueabihf.so /usr/local/lib/python3.7/dist-packages/pylirc.cpython-37m-arm-linux-gnueabihf.so
```

### Rotary Encoders Configuration
To enable Rotary Encoders set parameter **use.rotary.encoders** in file **/home/pi/Peppy/configuration/config.txt** to **True**.

Congratulations! At this point you should have running Peppy player.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Express) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Updating-Guide)