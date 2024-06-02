The Home screen serves the dispatching purposes. From this screen you can start using a particular functionality of the Peppy player.

Here is the default Home Screen:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/home-1.png|alt=home-1]]
</p>

The following image shows the Home Screen with almost all modes enabled:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/home.png|alt=home]]
</p>

Arrow keys (on a IR remote control or keyboard) should be used to navigate through the mode menu. To select playback mode press **OK** on a remote control, **Enter** on a keyboard or touch the menu item on a touchscreen.

Peppy player currently supports the following modes:

* [Radio](https://github.com/project-owner/Peppy.doc/wiki/Radio-Station). Switch to the Radio Station screen.
* [Radio-Browser](https://github.com/project-owner/Peppy.doc/wiki/Radio-Browser). Switch to the Radio Browser screen.
* [Audio Files](https://github.com/project-owner/Peppy.doc/wiki/File-Player). Switch to the File Playback Screen.
* [Audiobooks Player](https://github.com/project-owner/Peppy.doc/wiki/Audiobooks-Player). Switch to the Audiobooks Player.
* [Stream](https://github.com/project-owner/Peppy.doc/wiki/Stream). Switch to the Stream Screen (disabled by default).
* [CD Player](https://github.com/project-owner/Peppy.doc/wiki/CD-Player). Switch to the CD Player (disabled by default).
* [Podcasts Player](https://github.com/project-owner/Peppy.doc/wiki/Podcasts-Player). Switch to the Podcasts Player.
* [AirPlay](https://github.com/project-owner/Peppy.doc/wiki/AirPlay). Switch to the AirPlay Player (disabled by default).
* [Spotify Connect](https://github.com/project-owner/Peppy.doc/wiki/Spotify-Connect). Switch to the Spotify Connect Player (disabled by default).
* [Collection](https://github.com/project-owner/Peppy.doc/wiki/Collection). Switch to the Collection Screen (disabled by default).
* [Bluetooth Sink](https://github.com/project-owner/Peppy.doc/wiki/Bluetooth-Sink). Switch to the Bluetooth Sink mode.
* [YA Streams](https://github.com/project-owner/Peppy.doc/wiki/YA-Streams). Switch to the YA Streams mode.
* [Jukebox](https://github.com/project-owner/Peppy.doc/wiki/Jukebox). Switch to the Jukebox mode.
* [Archive](https://github.com/project-owner/Peppy.doc/wiki/Archive). Switch to the Archive mode.
* [Catalog](https://github.com/project-owner/Peppy.doc/wiki/Catalog). Switch to the Catalog mode.

Each mode can be enabled/disabled in the configuration file **/home/pi/Peppy/config.txt** in section **home.menu**. Here are the default settings:
```
[home.menu]
radio = True
radio-browser = False
audio-files = True
audiobooks = True
stream = False
cd-player = False
podcasts = True
airplay = False
spotify-connect = False
collection = False
bluetooth-sink = False
ya-streams = False
jukebox = False
archive = False
```
When the particular mode was disabled it will not show up in the Home menu. If there is no Internet connection then modes which depend on the Internet (Radio, Audiobooks and Stream) will be greyed-out:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/no-connection.png|alt=no-connection]]
</p>

The navigation menu is completely configurable. All items can be shown/hidden by changing configuration parameters in config.txt (section home.navigator). The following example shows the navigator with all items enabled in one case and only four items enabled in the other case.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/home-navigator.png|alt=home-navigator]]
</p>

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:--------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/back-icon.png) | Back | | | back, go back | Go back to the previous screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/screensaver-icon.png) | Screensaver |  |  | screensaver, saver | Open Screensaver Settings screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/language-icon.png) | Language | | | language, go language, change language | Open Language screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/equalizer-icon.png) | Equalizer | | | equalizer | Open Equalizer screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/alarm-icon.png) | Timer |  |  | timer | Open Timer screen |
| <img src="/project-owner/Peppy.doc/blob/master/images/software/network-icon.png" width="26" height="26"/> | Network |  |   | network | Open Network screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | |   | player, go player | Open current player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/about-icon.png) | About |  |   | about, go about | Open About screen with application info |
| ![](/project-owner/Peppy.doc/blob/master/images/software/radio-icon.png) | Radio |  |  | radio, go radio | Open Radio screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-files-icon.png) | Audio Files |  |  | files, go files, audio files | Open File playback screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/audiobooks-icon.png) | Audiobooks |  |  | audiobooks, books, go books | Open Audiobook player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/stream-icon.png) | Stream |  |  | stream, go stream | Open Stream player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/cd-player.png) | CD Player |  |  | cd player | Open CD Player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/podcasts-home-icon.png) | Podcasts Player |  |  | podcasts | Open Podcasts Player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/airplay-icon.png) | AirPlay |  |  | airplay | Open AirPlay Player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/spotify-connect-icon.png) | Spotify Connect |  |  | spotify connect | Open Spotify Connect Player screen |
| <img src="/project-owner/Peppy.doc/blob/master/images/software/c-1.png" width="34" height="34"/> | Collection |  |  |  | Open Collection screen |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/About) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Radio-Player)