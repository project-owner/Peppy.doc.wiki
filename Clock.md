The Clock screensaver displays the current time using format HH:MM. If **animated** parameter was set to **True** then the clock will change its position after interval defined in parameter **update.period**. New time will be displayed only when clock changes position.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-3.jpg|alt=saver-3]]
</p>

### Configuration Parameters
Clock screensaver has the following configuration parameters in file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 5
military.time.format = False
animated = True
clock.size = 30
```
* **update.period** - defines in seconds time interval for clock position updates.
* **military.time.format** - this property can be used to specify military time format (e.g. 23:00).
* **animated** - this property defines if clock should be static or animated.
* **clock.size** - this property defines the clock width as a percentage to the screen width.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Screensavers) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Logo)
