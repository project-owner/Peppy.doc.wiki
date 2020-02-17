### Installation
For Linux platform (e.g. Raspbian) the following command installs **mplayer** in folder /usr/bin
```
sudo apt-get install mplayer
```
### Configuration
The following example shows parameters which should be defined in **audio** section of the **players.txt** file in order to use **mplayer**:
```
[audio]
player.name = mplayer
music.folder.linux = /music
music.folder.windows = C:\music
```
The property **music.folder** is not required for **mplayer** and can be left blank.

The following parameters defined in **players.txt** file will be used to run **mplayer** player on Linux platform:
```
[mplayer.linux]
server.folder = /usr/bin
server.command = mplayer -ao alsa:device=hifiberry -idle -slave -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
stream.client.parameters = -cache 8192 -cache-min 2 
```
The following parameters defined in **players.txt** file will be used to run **mplayer** player on Windows platform:
```
[mplayer.windows]
server.folder = C:\\mplayer-svn-37551-2
server.command = mplayer -af volnorm=2:0.75 -idle -slave -nofontconfig -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
stream.client.parameters = -cache 8192 -cache-min 2 
```

### Communication

The communication with **mplayer** includes commands which UI sends to the player and notifications which player sends back to UI. The following diagram shows how this communication was implemented:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/mplayer.png|alt=mplayer]]
</p>

### Functionality

The following table lists the functionality available from **mplayer** on different platforms. The lack of particular functionality doesn't mean that player doesn't provide it. That just means that it's currently not available in Peppy player and probably will be supported in the future.

| Features      | mplayer/Linux | mplayer/Windows |
|:--------------|:-------------:|:---------------:|
| Web Radio     | x             | x               |
| File Playback | x             | x               |
| m3u Playlist  | x             | x               |
| cue Playlist  |               |                 |
| Audiobooks    | x             | x               |
| Podcasts      |               |                 |
| Streaming Server  |       |           |  
| Streaming Client  | x         | x               |
| CD Player     | x             | x               |
| Support for UTF-8 filenames | x       | x       |
| VU Meter Screensaver | x     | *            |

*VU Meter screensaver will be displayed but it will show randomly generated values.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/mpd) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/vlc)