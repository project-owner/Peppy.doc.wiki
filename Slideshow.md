For the Radio mode this screensaver shows images from the folder ```Peppy/screensaver/slideshow/slides``` (or folder defined in parameter **slides.folder**). It shows images in the loop. The delay between images is 6 seconds. If image doesn't fit to the screen it will be scaled so that the whole image is visible on screen. 

For the File Playback mode this screensaver shows images from the album art folder if the folder exists. If the folder doesn't exist it shows images from the ```Peppy/screensaver/slideshow/slides``` folder (or folder defined in parameter **slides.folder**).

Each release of the Peppy player will have new set of images for slideshow. Peppy releases will be dedicated to the famous artists. The release will be named after that artist. The paintings of that artist will be placed in the slides folder. For example the first release 'Leonardo' is dedicated to Leonardo Da Vinci and there are three his paintings in the slides folder.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/saver-1.jpg|alt=saver-1]]
</p>

The expected image resolution is 480*320 pixels. The images in this resolution will be displayed on screen with resolution 480*320 without any border. Images in different resolution will be scaled to fit the screen therefore they will have some black borders on some of the sides. The images should be in PNG or JPG formats.

### Configuration Parameters
Slideshow screensaver has the following configuration parameters in file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 6
slides.folder = 
```
* **update.period** - defines in seconds time interval for image position updates.
* **slides.folder** - if specified defines the folder from which screensaver will load images.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Logo) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/VU-Meter)