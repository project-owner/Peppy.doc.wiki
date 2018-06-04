Pygame comes with some versions of [Raspbian OS](https://github.com/project-owner/Peppy.doc/wiki/Raspbian). To make sure that it's available in your OS version start [Python](https://github.com/project-owner/Peppy.doc/wiki/Python) interpreter and type the following line at prompt:
```
import pygame
```
You shouldn't see any exceptions. If you see import exception that means there is no Pygame and it should be installed by using the following command:
```
sudo apt-get install python3-pygame
```

The [Raspbian OS](https://github.com/project-owner/Peppy.doc/wiki/Raspbian) has some incompatibility issues with SDL 2.x used by Pygame. That makes the [touchscreen](https://github.com/project-owner/Peppy.doc/wiki/Touchscreen) unusable. The workaround is to get SDL 1.2 from the older Raspbian version. How to do that was explained [here](https://learn.adafruit.com/adafruit-2-4-pitft-hat-with-resistive-touchscreen-mini-kit/pitft-pygame-tips).

The workaround is to create and run the script file. Here is the file [installsdl.sh](https://github.com/project-owner/Peppy.doc/blob/master/files/installsdl.sh). Download file (e.g. in /home/pi folder), make it executable and run it:
```
wget https://raw.githubusercontent.com/project-owner/Peppy.doc/master/files/installsdl.sh
chmod +x installsdl.sh
sudo ./installsdl.sh
```
After this step the [touchscreen](https://github.com/project-owner/Peppy.doc/wiki/Python) should work properly with Pygame library.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Python) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Audio-Players)