The Screensaver screen allows to change the Screensaver Type.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/screensaver.png|alt=screensaver]]
</p>
The Screensaver type can be chosen from the following items:

1. [**Clock**](https://github.com/project-owner/Peppy.doc/wiki/Clock).
2. [**Logo**](https://github.com/project-owner/Peppy.doc/wiki/Logo).
3. [**Slideshow**](https://github.com/project-owner/Peppy.doc/wiki/Slideshow) (default).
4. [**VU Meter**](https://github.com/project-owner/Peppy.doc/wiki/VU-Meter).
5. [**Weather**](https://github.com/project-owner/Peppy.doc/wiki/Weather).
6. [**Spectrum Analyzer**](https://github.com/project-owner/Peppy.doc/wiki/Spectrum-Analyzer).
7. [**Lyrics**](https://github.com/project-owner/Peppy.doc/wiki/Lyrics).
8. [**Pexels**](https://github.com/project-owner/Peppy.doc/wiki/Pexels).
9. [**Monitor**](https://github.com/project-owner/Peppy.doc/wiki/Monitor).
10. [**Horoscope**](https://github.com/project-owner/Peppy.doc/wiki/Horoscope).
11. [**Stock**](https://github.com/project-owner/Peppy.doc/wiki/Stock).
12. [**Random**](https://github.com/project-owner/Peppy.doc/wiki/Random).

The Screensaver delay is the time of inactivity (no user actions) after which screensaver starts. The delay can be one of the following:

1. **1 minute** (default).
2. **3 minutes**.
3. **Off**.

The delay can be changed using the Web UI:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/screensaver-delay.png|alt=screensaver-delay]]
</p>

Each screensaver can be enabled/disabled in the configuration file [**config.txt**](https://github.com/project-owner/Peppy.doc/wiki/config.txt) in section [**screensaver.menu**](https://github.com/project-owner/Peppy.doc/wiki/config.txt#screensavermenu). When disabled the screensaver will not show up in the menu.

**WARNING** The following screensavers are not available in Web UI: VU Meter, Spectrum Analyzer and Random.

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:--------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home      | home, go home | Open Home screen |
| <img src="/project-owner/Peppy.doc/blob/master/images/software/start-screensaver-icon.png" width="26" height="26"/> | Start Screensaver | |       |  | Start Screensaver Immediately |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | | | player | Open current player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/clock-icon.png) | Clock |  |  | clock | Switch to Clock screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/logo-icon.png) | Logo |  |  | logo | Switch to Logo screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/slideshow-icon.png) | Slideshow |  |  | slide show | Switch to Slideshow screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/vumeter-icon.png) | VU Meter |  |  | indicator | Switch to VU Meter screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/peppyweather.png) | Weather |  |  | weather | Switch to Weather screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/spectrum-icon.png) | Spectrum Analyzer |  |  | spectrum | Switch to Spectrum Analyzer screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/lyrics-icon.png) | Song Lyrics |  |  | lyrics | Switch to Song Lyrics screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/random-icon.png) | Random |  |  | random | Switch to Random screensaver |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

### Screensaver Configuration parameters
Each screensaver has its own configuration file called **screensaver-config.txt**. This file is located in screensaver's folder. For example **Clock** screensaver has configuration file in folder **/home/pi/Peppy/screensaver/clock**. The configuration file contains parameters which can be used to adjust behavior of the particular screensaver.

The Weather screensaver has its own configuration file **weather-config.txt**. The file is located in the language specific folder.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Log-File) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Clock)