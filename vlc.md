### Installation

Before installing 'vlc' player make sure that you updated your system. Otherwise you can face issues during player installation.
```
sudo apt-get update
```
To install 'vlc' player on Linux platform (e.g. Raspbian) run the following command:
```
sudo apt-get install vlc
```
That will install the player in folder /usr/bin.

In addition to the 'vlc' player itself the Python binding library should be installed as well. It will alow Peppy Player to talk to the 'vlc' player using Python. To install vlc Python binding run the following commands:
```
sudo git clone https://github.com/oaubert/python-vlc.git
cd python-vlc/generated/2.2
sudo python setup.py install
```
In case of successful installation the following command executed from the Python's prompt should not cause any exception:
```
>> import vlc
```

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
| Audiobooks    | x           | x           |
| Streaming Server  | x       | x           |
| Streaming Client  | x       | x           |
| Support for UTF-8 filenames | x           | x   |
| VU Meter Screensaver * |      |             |  

*VU Meter screensaver will be displayed but it will show randomly generated values.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/mplayer) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/LIRC)