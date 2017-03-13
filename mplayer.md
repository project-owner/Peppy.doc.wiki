###Installation###
For Linux platform (e.g. Raspbian) the following command installs 'mplayer' in folder /usr/bin
```
sudo apt-get install mplayer2
```
###Configuration###
The following example shows parameters which should be added to the **audio** section of the **config.txt** file in order to use **mplayer** on Linux platform:
```
[audio]
server.folder = /usr/bin
server.command = mplayer -af volnorm=2:0.75 -idle -slave -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
music.folder =
```
The property **music.folder** is not required for **mplayer** and can be left blank.

The following example shows parameters which should be added to the **audio** section of the **config.txt** file in order to use **mplayer** on Windows platform:
```
[audio]
server.folder = C:\mplayer-svn-37551-2
server.command = mplayer -af volnorm=2:0.75 -idle -slave -nofontconfig -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
music.folder = 
```
[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/mpd) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/LIRC)