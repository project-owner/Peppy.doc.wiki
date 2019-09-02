Peppy player leverages Tornado web server for the Web UI functionality. The Web Server allows to control the player using Web Browser from any device in your home network.

### Installation

The latest Tornado version 5.0.2 has the changes which are not supported in Peppy player yet. Therefore not the tip but the specific version should be installed instead. Run the following command to install Tornado web server version 4.5.3 (the version which was tested with Peppy player):
```
pip install tornado==4.5.3
```
If this commands doesn't work run it using 'sudo':
```
sudo pip install tornado==4.5.3
```

### Configuration

To activate Web UI functionality the property **use.web** in the [config.txt](https://github.com/project-owner/Peppy.doc/wiki/config.txt) should be set to **True**. 

The IP Address of the Peppy player should be specified as URL in Web Browser. Here is the example URL (you should provide your own IP Address):
```
http://192.168.1.75:8000
```
The default port number is 8000. It's defined in the same configuration file in property **http.port**. It can be changed to any other spare port.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Recursive-Playback) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Player)