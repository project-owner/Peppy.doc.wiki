This screensaver displays volume level in a form of traditional VU Meter. There are several configuration settings which should be done in order to use this screensaver. The details of these settings are described in the [PeppyMeter wiki](https://github.com/project-owner/PeppyMeter.doc/wiki/Configuration).

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-4.jpg|alt=saver-4]]
</p>

This screensaver depends on the [**peppyalsa**](https://github.com/project-owner/peppyalsa.doc/wiki) plugin which provides volume data in the named pipe. The screensaver reads that data from the other end of the pipe. The plugin should be installed in order to use VU Meter screensaver functionality.

The following property should be set to **True** in the file **/home/pi/Peppy/screensaver/peppymeter/config.txt** to enable VU Meter screensaver in the Web UI:
```
[current]
...
output.websocket = True
```
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/web-meter.png|alt=web-meter]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Slideshow) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Spectrum-Analyzer)
