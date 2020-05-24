The Lyrics screensaver displays the current song lyrics. The player fetches lyrics using the current artist name and current song name. Two web services are used to get lyrics: LyricWiki and Musixmatch.

If the player cannot find lyrics for the current song then 'Lyrics not found' message will be displayed.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/lyrics.png|alt=lyrics]]
</p>
<!--
It's possible to turn lyrics pages manually. To go to the next page click/touch the right half of the screen. To go to the previous page click/touch the left half of the screen. To exit a lyrics page click on the title area.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/lyrics-1.png|alt=lyrics-1]]
</p>
-->

### Configuration Parameters
Lyrics screensaver has the following configuration parameters in file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 12
```
* **update.period** - defines in seconds time interval for lyrics page updates.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Weather) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Random)
