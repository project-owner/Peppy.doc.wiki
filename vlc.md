### Communication

The communication with 'vlc' player includes commands which UI sends to the player and notifications which player sends back to UI. The following diagram shows how this communication was implemented:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/vlc.png|alt=vlc]]
</p>

### Functionality

The following table lists the functionality available from 'vlc' on different platforms. The lack of particular functionality doesn't mean that player doesn't provide it. That just means that it's currently not available in Peppy player and probably will be supported in the future.

| Features      | vlc/Linux | vlc/Windows |
|:--------------|:-----------:|:-----------:|
| Web Radio     | x           | x           |
| File Playback | x           | x           |
| m3u Playlist  | x           | x           |
| cue Playlist  |             |             | 
| Streaming Server  | x       | x           |
| Streaming Client  | x       | x           |
| Support for UTF-8 filenames | x           | x   |
| VU Meter Screensaver |      |             |  

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/mplayer) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/LIRC)