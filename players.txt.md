This configuration file should be updated whenever audio player (mpd, mplayer or vlc) has been installed. The proper folder should be defined in the corresponding section of the **players.txt** file.

#### audio
This section defines which audio player will be used by Peppy Player. Three different players are currently supported and can be defined in property **player.name**: **mpd**, **mplayer** and **vlc**. Only one player name can be defined at a time.
```
[audio]
player.name = vlc
music.folder.linux = /music
music.folder.windows = C:\music
```
The property **music.folder** is required for 'mpd' player. It should be the same as defined in **mpd.conf** file e.g. C:\music. It's not required for **mplayer** and **vlc** and can be left blank.

This following sections define the information specific for each player. It includes folder name where audio player is located, command used to start the player and Peppy Player client name used for communication with audio player.

#### mpd.linux
```
[mpd.linux]
server.folder = /usr/bin
server.command = mpd
client.name = mpdsocket
``` 
#### mpd.windows
```
[mpd.windows]
server.folder = C:\mpd-0.17.4-win32\bin
server.command = mpd mpd.conf
client.name = mpdsocket
```
#### mplayer.linux
```
[mplayer.linux]
server.folder = /usr/bin
server.command = mplayer -ao alsa:device=hifiberry -idle -slave -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
stream.client.parameters = -cache 8192 -cache-min 2 
```
#### mplayer.windows
```
[mplayer.windows]
server.folder = C:\\mplayer-svn-37551-2
server.command = mplayer -af volnorm=2:0.75 -idle -slave -nofontconfig -quiet -msglevel statusline=6 -msglevel global=6
client.name = mplayer
stream.client.parameters = -cache 8192 -cache-min 2 
```
#### vlc.linux
``` 
[vlc.linux] 
server.command = --aout=alsa --alsa-audio-device=hifiberry --verbose=-1
client.name = vlcclient
stream.server.parameters = --sout=#transcode{acodec=flac}:std{access=http,mux=flac,dst=10.0.0.6:8080}
```
#### vlc.windows
```
[vlc.windows]
server.command = --verbose=-1
client.name = vlcclient
stream.server.parameters = --sout=#transcode{acodec=flac}:std{access=http,mux=flac,dst=10.0.0.6:8080}
```
#### shairport-sync.linux
```
[shairport-sync.linux]
server.start.command = sudo systemctl start shairport-sync
server.stop.command = sudo systemctl stop shairport-sync
client.name = shairport
```
#### raspotify.linux
```
[raspotify.linux]
server.start.command = sudo systemctl start raspotify
server.stop.command = sudo systemctl stop raspotify
client.name = raspotify
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/config.txt) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/current.txt)