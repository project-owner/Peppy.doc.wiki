**YA Streams** mode (YouTube Audio Streams) allows to listen to YouTube audio streams.

**WARNING!!!** This mode is not working at the moment because of the issue in the [youtube-dl library](https://github.com/ytdl-org/youtube-dl/issues/31585). The issue will be fixed in the next release.

To enable the mode the corresponding property **ya-streams** (False by default) should be set to True in the configuration file **config.txt**. After that the **YA Streams** option will appear in the Home Menu. The mode can be also enabled in the Configuration Web UI.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/ya-streams.png|alt=ya-streams]]
</p>

[The default playlist](https://github.com/project-owner/Peppy/blob/master/playlists/yastreams.m3u) is available for this mode. It contains 10 example links to YouTube Audio streams. Users can add their own links. To add new link visit the web site **www.youtube.com**, select a video and copy either its URL or just ID:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/yas.1.jpg|alt=yas.1]]
</p>

Then paste selected ID (or URL) to the playlist and add the title which will be used in the player's UI for the stream:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/yas.2.png|alt=yas.2]]
</p>

Save the playlist and reboot the player. After these steps the new link to the stream will appear in the player's browser:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/yas.3.png|alt=yas.3]]
</p>

and can be selected for the playback:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/yas.4.png|alt=yas.4]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Bluetooth-Sink) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Jukebox)