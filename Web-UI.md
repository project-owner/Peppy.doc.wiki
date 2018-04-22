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

### Usage

Web UI which appears in Web Browser is absolutely the same as UI in the [touchscreen](https://github.com/project-owner/Peppy.doc/wiki/Touchscreen). All UI actions which you are making on the touchscreen will be automatically repeated in Web UI and vice verse. For example if you are moving the volume control knob on the touchscreen it will be also moving in the Web UI.

The Web UI was written using technologies (HTML5, Json, SVG, WebSocket) which should be supported by all modern Web Browsers. Here are the screenshots taken from the Windows machine running Peppy Web UI in Firefox 44.0.2 and Internet Explorer 11.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/browsers.png|alt=browsers]]
</p>
The following pictures where taken from the Samsung smartphone running Chrome browser and from iPhone running Safari browser.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/web-ui.jpg|alt=web-ui]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Screensaver) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Headless-Mode)