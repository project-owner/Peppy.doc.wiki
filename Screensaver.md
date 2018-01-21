The Screensaver screen has two menus to change such screensaver settings as Screensaver Type and Screensaver delay. 
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/screensaver.png|alt=screensaver]]
</p>
The Screensaver type can be chosen from the following items:

1. **Clock**.
2. **Logo**.
3. **Slideshow** (default).
4. **VU Meter**.

The Screensaver delay is the time of inactivity (no user actions) after which screensaver starts. The delay can be one of the following:

1. **1 minute** (default).
2. **3 minutes**.
3. **Off**.

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:--------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home      | home, go home | Open Home screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | ![](/project-owner/Peppy.doc/blob/master/images/software/play-button.png) | Space      | player | Open current player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/clock-icon.png) | Clock |  |  | clock | Switch to Clock screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/logo-icon.png) | Logo |  |  | logo | Switch to Logo screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/slideshow-icon.png) | Slideshow |  |  | slide show | Switch to Slideshow screensaver |
| ![](/project-owner/Peppy.doc/blob/master/images/software/vumeter-icon.png) | VU Meter |  |  | indicator | Switch to VU Meter screensaver |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

### Clock Screensaver
The Clock screensaver displays the current time using format HH:MM. The clock changes its position every 4 seconds. New time will be displayed when it changes position.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-3.jpg|alt=saver-3]]
</p>

### Logo Screensaver
The Logo Screensaver displays the current radio station logo for the Radio mode and current album art for the File Playback mode. It changes image position on screen every 4 seconds.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-2.jpg|alt=saver-2]]
</p>

### Slideshow Screensaver
For the Radio mode this screensaver shows images from the folder ```Peppy/screensaver/slideshow/slides```. It shows images in the loop. The delay between images is 6 seconds. If image doesn't fit to the screen it will be scaled so that the whole image is visible on screen. 

For the File Playback mode this screensaver shows images from the album art folder if the folder exists. If the folder doesn't exist it shows images from the ```Peppy/screensaver/slideshow/slides``` folder.

Each release of the Peppy player will have new set of images for slideshow. Peppy releases will be dedicated to the famous artists. The release will be named after that artist. The paintings of that artist will be placed in the slides folder. For example the first release 'Leonardo' is dedicated to Leonardo Da Vinci and there are three his paintings in the slides folder.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-1.jpg|alt=saver-1]]
</p>
The file names of the images in the slides folder are not hard coded. The program reads all images from that folder. Therefore it's possible to place there your own images. The expected image resolution is 480*320 pixels. The images in this resolution will be displayed on screen without any border. Images in different resolution will be scaled to fit the screen therefore they will have some black borders on some of the sides. The images should be in PNG or JPG formats.

### VU Meter
This screensaver displays volume level in a form of traditional VU Meter. There are several configuration settings which should be done in order to use this screensaver. The details of these settings are described in the [PeppyMeter wiki](https://github.com/project-owner/PeppyMeter.doc/wiki/Configuration).

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-4.jpg|alt=saver-4]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Language) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Web-UI)
