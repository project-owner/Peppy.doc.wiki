Download Peppy software component from [github](https://github.com/project-owner/Peppy):
```
cd /home/pi
mkdir Peppy
cd Peppy
git init
git pull https://github.com/project-owner/Peppy.git
```
Make sure that Peppy player is working:
```
sudo python peppy.py
```
When Peppy player starts in invokes Mpc client which in turn launches Mpd player. It should start playing the current radio station defined in Peppy's [configuration file](https://github.com/project-owner/Peppy.doc/wiki/Peppy#configuration-file) ```config.txt```.

To start Peppy player automatically during the system startup add the following commands to the file ```/etc/rc.local```:
```
sleep 10
cd /home/pi/Peppy/
sudo python peppy.py
```
The line ```sleep 10``` is required to let the system load network libraries before starting Peppy player. Without this delay Peppy player will not be able to start Web Server. If you don't use Web UI to control Peppy player you can delete or comment out this line. That will reduce the player startup time.

After all these changes reboot the system:
```
sudo reboot
```
The Peppy player will start playing current radio stream automatically.

To disable all booting messages during startup remove properties ```fbcon=map:10 fbcon=font:VGA8x8``` from the end of line in file ```/boot/cmdline.txt```. The edited line should look like this one:
```
dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Pylirc) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Peppy Configuration)