Any USB CD player can be used with Peppy Player for Audio CD playback. It's highly recommended to connect CD player to a **powered** USB hub rather than directly to Raspberry Pi. That's because as a rule CD Player needs more power than Raspberry Pi can provide through USB connector. If CD Player has its own power supply then it can be connected to Raspberry Pi directly. 

The following images show Asus Blu-ray player connected to Raspberry Pi 3 through USB hub.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/cd-001.jpg|alt=cd-001]]
</p>

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/cd-002.jpg|alt=cd-002]]
</p>

CD Player mode is disabled by default in configuration file **/home/pi/Peppy/config.txt**. To enable CD Player mode the parameter **cd-player** should be set to **True** in **home.menu** section:
```
[home.menu]
...
cd-player = True
```
After this change **CD Player** menu item should be available in Home menu:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/cd-1.png|alt=cd-1]]
</p>

If **CD Player** mode was enabled but CD player was not connected to Raspberry Pi then the menu option will be greyed-out:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/cd-5.png|alt=cd-5]]
</p>

After selecting CD track in **[CD Browser](https://github.com/project-owner/Peppy.doc/wiki/CD-Browser)** the **CD Player** screen will be displayed:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/cd-4.png|alt=cd-4]]
</p>

The functionality of all control elements on screen is the same as corresponding functionality for the **[File Player](https://github.com/project-owner/Peppy.doc/wiki/File-Player)**.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Stream) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/CD-Browser)