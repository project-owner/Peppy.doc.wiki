The Peppy player configuration file is located in the root folder ```Peppy/config.txt```. This file contains properties which can control different areas of the player functionality. Some properties in this file are updated by the player during the shutdown operation. Therefore any manual settings for these properties can be overwritten by the player. The following paragraphs explain the meaning of the properties and their default values.

####screen.info####
The properties in this section allow to define screen information.
```
[screen.info]
width = 320
height = 240
depth = 32
frame.rate = 30
```
The property ```frame.rate``` defines the screen frame rate. 30 frames per second is the default value. This property affects the animation speed of the scrolling title.

####usage####
This section contains properties which can switch on/off different functionality in Peppy player.
```
[usage]
use.touchscreen = True
use.mouse = False
use.lirc = True
use.rotary.encoders = False
use.web = True
use.logging = False
```
During debugging using VNC server/client the property **use.touchscreen** should be set to False.

####audio####
Peppy software supports two audio players **mpd** and **mplayer**. The following settings should be defined in ```audio``` section for **mpd** player:
```
[audio]
server.folder = FOLDER_NAME_WHERE_YOUR_AUDIO_PLAYER_LOCATED  e.g. C:\mpd-0.17.4-win32\bin
server.command = mpd mpd.conf
client.name = mpdsocket
music.folder = MUSIC_FOLDER. This property is required for 'mpd' player. It should be the same as defined in mpd.conf e.g. C:\music
```
This section defines the folder name where audio player is located. It also defines the command used to start the player.
The **client.name** for **mpd** player:
* **mpdsocket** - this client sends commands directly to the TCP/IP socket of the **mpd** server.

The **client.name** for **mplayer** player:
* **mplayer** - this client sends commands to **mpplayer** using OS pipe.

The examples of settings in this section of the configuration file can be found in the corresponding wiki section for each player.

####file.browser####
This section defines the properties for the [**File Browser**](https://github.com/project-owner/Peppy.doc/wiki/File Browser) and [**File Player**](https://github.com/project-owner/Peppy.doc/wiki/File Player). Here are the default properties:
```
[file.browser]
audio.file.extensions = mp3, flac, wav, ape
folder.images = folder.jpg, folder.png, cover.jpg, cover.png, front.jpg, front.png
cover.art.folders = covers, artwork, scans, art
auto.play.next.track = True
cyclic.playback = True
```
* **audio.file.extensions** - only files with extensions listed in this property will be displayed in the [**File Browser**](https://github.com/project-owner/Peppy.doc/wiki/File Browser).
* **folder.images** - file names listed in this property define album art images which will be displayed in the [**File Player**](https://github.com/project-owner/Peppy.doc/wiki/File Player)
* **cover.art.folders** - this property lists folder names which will be used by Slideshow screensaver. The screensaver will display all images from these folders in the loop.
* **auto.play.next.track** - starts playing next track automatically if **True**.
* **cyclic.playback** - starts playing the first track automatically if **True**.

####current####
This is dynamic section. It will be updated by the Peppy player during system shutdown. Therefore user should not change these settings manually as they will be overwritten during shutdown process. By default all settings are blank 
```
[current]
mode = 
language = 
playlist = 
station = 
screensaver = 
screensaver.delay = 
volume = 
folder = 
file = 
track.time = 
```

####web.server####
The only property necessary to configure web server is the port number. The host IP address will be detected by the Peppy player automatically.
```
[web.server]
http.port = 8000
```

####colors####
The colors in this section define the color scheme of the whole UI.
```
[colors]
color.web.bgr = 0,38,40
color.dark = 0,70,75
color.dark.light = 20,90,100
color.medium = 70,140,150
color.bright = 160,190,210
color.contrast = 255,190,120
color.logo = 20,190,160
```

####font####
The font for Peppy player is located in folder ```Peppy/font/```. It can be changed for any other font and its name should be defined here. This allows to switch between fonts placed in that folder.
```
[font]
font.name = FiraSans.ttf
```

####previous####
This section contains properties which define radio station numbers for each genre. It is updated upon system shutdown. If you switch to new genre the last played station from that genre will start playing.
```
[previous]
news = 0
culture = 0
retro = 0
children = 0
classical = 0
pop = 0
jazz = 0
rock = 0
contemporary = 0
```

####order sections####
The properties in these sections define the order of menu items in different screens.
```
[order.home.menu]
radio = 1
audio-files = 2
screensaver = 3
language = 4
about = 5
stream = 6
```
```
[order.language.menu]
en_us = 1
de = 2
fr = 3
ru = 4
```
```
[order.genre.menu]
news = 1
culture = 2
retro = 3
children = 4
classical = 5
pop = 6
jazz = 7
rock = 8
contemporary = 9
```
```
[order.screensaver.menu]
clock = 1
logo = 2
slideshow = 3
vumeter = 4
```
```
[order.screensaver.delay.menu]
delay.1 = 1
delay.3 = 2
delay.off = 3
```

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Peppy) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Radio Playlists)