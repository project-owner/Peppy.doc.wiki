The Spectrum Analyzer screensaver displays spectrum data.

<p align="center">
[[https://raw.githubusercontent.com/project-owner/peppyalsa.doc/master/images/spectrum.png|alt=spectrum]]
</p>

This screensaver depends on the [**peppyalsa**](https://github.com/project-owner/peppyalsa.doc/wiki) plugin which provides spectrum data in the named pipe. The screensaver reads that data from the other end of the pipe. The plugin should be installed in order to use Spectrum Analyzer screensaver functionality.

### Configuration Parameters
The screensaver has the following default parameters in file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 10
pipe.polling.interval = 0.014
max.value = 100
pipe.name = /home/pi/myfifosa
size = 30
amplifier = 1.5
update.ui.interval = 0.02
```
* **update.period** - time period (in seconds) when spectrum changes the vertical position and color.
* **pipe.polling.interval** - defines in seconds how often the screensaver reads data from the named pipe.
* **max.value** - maximum spectrum amplitude.
* **pipe.name** - the name of the named pipe from which the screensaver reads data.
* **size** - the number of frequency bands in spectrum.
* **amplifier** - this parameter defines amplitude amplifier. It can be used to increase spectrum amplitude.
* **update.ui.interval** - defines in seconds UI update interval.

<p align="center">
[[https://raw.githubusercontent.com/project-owner/peppyalsa.doc/master/images/sa.png|alt=sa]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/VU-Meter) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Weather)
