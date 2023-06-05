The **Archive** mode allows to search throught the **Internet Archive** (IA) web site and play selected items. The IA is probably the largiest online collection of audio/video/text content. The player deals only with audio files. All search queries define the **audio** value for the query parameter **mediatype**. The player is using the official IA Python developer's API.

To enable the **Archive** mode the corresponding property should be set to **True** in the section **home.menu** of the configuration file **config.txt**. The same property can be specified using the Web Configuration UI.
```
[home.menu]
...
archive = True
...
```
After that the **Archive** mode will be enabled in the Home menu.

The following image shows the whole screen flow for searching items and playing the selected item.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/archive-screen-flow.jpg|alt=archive-screen-flow]]
</p>

If player was switched off while playing and Archive file, the playback of the same file will be resumed after startup at the position where it was stopped.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Jukebox) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Equalizer-UI)