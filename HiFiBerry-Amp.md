[The HiFiBerry web site](https://www.hifiberry.com/guides/configuring-linux-3-18-x/) explains all steps required to install and configure the software for HiFiBerry Amp2 amplifier. Amplifier driver comes with Raspbian OS. There are also some steps required to complete the amplifier configuration.

Comment out the on-board audio system in file ```/boot/config.txt```:
```
#dtparam=audio=on
```

Add the following line to file ```/boot/config.txt```:
```
dtoverlay=hifiberry-dacplus
```

Reboot the system:
```
sudo reboot
```

By default the volume level will be set to 100% which is very loud level. Use ```alsamixer``` to reduce the volume level. Run in console:
```
alsamixer
```
Set Analogue level to 0 and Digital to 70. The volume range of the audio player (e.g. Mpd) will be restricted by this setting. Its maximum value (100%) will not be louder than the one defined by ```alsamixer``` (70%).

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/mpd.png|alt=mpd]]
</p>

To test amplifier and speakers run the following commands in console:
```
aplay /usr/share/sounds/alsa/Side_Left.wav
aplay /usr/share/sounds/alsa/Side_Right.wav
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Adafruit-PiTFT) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Python)
