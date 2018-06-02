This file contains properties which define the current state of the Peppy Player. It will be updated by the Peppy player during system shutdown. Therefore user should not change these settings manually as they will be overwritten during shutdown process. By default all settings are blank 

#### current
```
[current]
mode = 
language = 
radio.playlist = 
station = 
stream = 
stream.server = 
```
#### player.settings
```
[player.settings]
volume = 
mute = 
pause = 
```
#### file.playback
```
[file.playback]
file.playback.mode = 
folder = 
file.playlist = 
file = 
track.time = 
```
#### cd.playback
```
cd.drive.id = 
cd.drive.name = 
cd.track = 
cd.track.time =
``` 
#### audiobooks
```
site = 
book.title = 
book.url = 
book.track.filename = 
book.time = 
```
#### screensaver
```
[screensaver]
name = 
delay = 
```
#### previous.stations
This section contains properties which define radio station numbers for each genre. It is updated upon system shutdown. If you switch to new genre the last played station from that genre will start playing.
```
[previous.stations]
news = 
culture = 
retro = 
children = 
classical = 
pop = 
jazz = 
rock = 
contemporary = 
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/players.txt) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Peppy-Player-UI)