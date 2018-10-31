The Logo Screensaver displays the current radio station logo for the Radio mode and current album art for the File Playback and CD Player modes. It periodically changes image position on screen. The time interval for image updates can be defined in parameter **update.period**.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-2.jpg|alt=saver-2]]
</p>

### Configuration Parameters
Logo screensaver has the following configuration parameters in file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 5
vertical.size.percent = 30
```
* **update.period** - defines in seconds time interval for image position updates.
* **vertical.size.percent** - defines the image size in relation to the screen height.

The current album art will occupy the whole screen height when parameter **vertical.size.percent** is 100:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-5.jpg|alt=saver-5]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Clock) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Slideshow)