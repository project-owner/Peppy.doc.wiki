Spotify Connect allows to send audio stream from Spotify player running on any platform to the Peppy Player. The support for **Spotify Connect** in the Peppy Player is based on the [**raspotify**](https://github.com/dtcooper/raspotify) software.

To activate Spotify Connect the corresponding property **spotify-connect** (False by default) should be set to **True** in the configuration file **config.txt**. After that the **Spotify Connect** option will appear in the Home Menu. Clicking on it starts the raspotify server and opens the Spotify Connect screen.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/spotify-connect.png|alt=spotify-connect]]
</p>

After these steps the playback can be started on the Spotify player. The following image shows how that can be done using Spotify player on iPhone. This works only for premium Spotify accounts.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/spotify-connect-flow.jpg|alt=spotify-connect-flow]]
</p>

The playback (volume/next/previous) in this case can be controlled only on the **source** device (e.g. iPhone). The playlists can be selected only on the **source** player as well.

If you use a Bluetooth device then you need to specify the ALSA device name in the **raspotify** configuration file **/etc/default/raspotify**:
```
OPTIONS="--username USERNAME --password PASSWORD --device my-bluealsa-device"
```
Here **my-bluealsa-device** is the device name specified in the ALSA configuration file **/etc/asound.conf** or **/home/pi/.asoundrc**. The example of the ALSA configuration file can be found [here](https://github.com/project-owner/Peppy.doc/wiki/Bluetooth-Devices#configuration-for-bluetooth-and-equalizer).

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/AirPlay) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Bluetooth-Sink)