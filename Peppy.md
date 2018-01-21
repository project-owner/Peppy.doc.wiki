Download Peppy software component from [github](https://github.com/project-owner/Peppy) by running in /home/pi:
```
git clone https://github.com/project-owner/Peppy.git
```
Make sure that Peppy player is working (assuming you are in /home/pi/Peppy folder):
```
python peppy.py
```
You can run this command using VNC connection.

When Peppy player starts it launches audio player which in turn starts playing the current radio station defined in Peppy's configuration file.

To start Peppy player automatically during the system startup add the following commands to the file ```/etc/rc.local```:
```
cd /home/pi/Peppy/
sudo python peppy.py
```
After all these changes reboot the system:
```
sudo reboot
```
The Peppy player will start playing current radio stream automatically.

To disable all booting messages during startup remove properties ```fbcon=map:10 fbcon=font:VGA8x8``` from the end of line in file ```/boot/cmdline.txt```. The edited line should look like this one:
```
dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Pylirc) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Radio-Playlists)