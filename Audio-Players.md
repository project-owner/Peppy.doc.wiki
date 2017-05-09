Peppy player can currently leverage two popular media players: ['mpd'](https://github.com/project-owner/Peppy.doc/wiki/mpd) and ['mplayer'](https://github.com/project-owner/Peppy.doc/wiki/mplayer). It can handle these players on Linux and Windows platforms. Peppy player provides GUI for those players running in a headless (no GUI) mode. Though 'mplayer' and 'vlc' can also play video files Peppy player supports only audio functionality.

The following table lists the functionality available on different platforms for all supported audio players. The lack of particular functionality doesn't mean that player doesn't provide it. That just means that it's currently not available in Peppy player and probably will be supported in the future.

| Features      | mpd/Linux   | mpd/Windows | mplayer/Linux | mplayer/Windows | vlc/Linux | vlc/Windows |
|:--------------|:-----------:|:-----------:|:-------------:|:---------------:|:---------:|:-----------:|
| Web Radio     | x           | x           | x             | x               | x         | x           |
| File Playback | x           | x           | x             | x               | x         | x           |
| m3u Playlist  | x           | x           | x             | x               | x         | x           |
| cue Playlist  | x           | x           |               |                 |           |             |
| Streaming Server  | x       | x           |               |                 | x         | x           |
| Streaming Client  | x       | x           | x             | x               | x         | x           |
| Support for UTF-8 filenames | x           |               | x               | x         | x           | x   |
| VU Meter Screensaver | x    |             |               |                 |           |             |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Pygame) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/mpd)