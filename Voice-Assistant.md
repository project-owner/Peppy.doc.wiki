Voice Assistant (VA) allows to control Peppy player using voice commands. The initial implementation of the VA has only menu navigation functionality. Current VA implementation is based on Google Assistant (GA). Peppy player doesn't provide credentials and device information for GA service. Therefore users should handle GA service account themselves. The Installation section will describe how to do that.

The following image shows how Peppy player sends voice commands to GA and receives recognized text back.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/ga.png|alt=ga]]
</p>

Peppy player leverages GA service only for voice recognition functionality. It doesn't output to speakers audio which comes from GA service.

Currently (01/21/2018) GA supports the following languages used in Peppy player: English, German and French. Voice commands in these languages can be used to control Peppy player. Russian language is not currently supported. Voice commands in English will be expected for Russian. Each Peppy UI screen has its own set of commands. The list of voice commands specific for each screen can be found on corresponding wiki page in the Navigation tables in Voice Command column. The voice commands are language specific and can be found in the corresponding folder. For example English commands can be found [here](https://github.com/project-owner/Peppy/blob/master/languages/English-USA/voice-commands.properties). 

Peppy player currently supports about 100 voice commands. Some commands have alternative version. For example navigation command **home** has alternative variant - **go home**.

A microphone should be connected to Raspberry Pi in order to use VA. The installation and configuration of VA is mostly oriented for DIY types of users as it involves pretty low level technical steps.

### Installation

In order to use VA based on GA you need to have Google account. If you have Gmail address you have Google account and you can use it to configure GA project. The following page explains how to do that - [Configure GA project](https://developers.google.com/assistant/sdk/guides/service/python/embed/config-dev-project-and-account). As a result of the configuration you should have **credentials.json** file (you will have your own values for client_id, refresh_token and client_secret):
```
{
  "scopes": ["https://www.googleapis.com/auth/assistant-sdk-prototype"], 
  "client_id": "XXXXXXXXXXXXXXXXXXXXXXXXXX", 
  "refresh_token": "XXXXXXXXXXXXXXXXXXXXXXXXXX", 
  "client_secret": "XXXXXXXXXXXXXXXXXXXXXXXX", 
  "token_uri": "https://accounts.google.com/o/oauth2/token"
}
```
Place this file in folder **/home/pi**. The path to this file will be required during configuration stage.
Also you will have **device_config.json** file the content of which should look similar to this example:
```
{
    "id": "my_peppy",
    "model_id": "Peppy",
    "nickname": "Peppy player",
    "clientType": "SDK_LIBRARY"
}
```
The values from this file will be required during configuration stage.

Next step is the installation of all required libraries on Raspberry Pi:
```
sudo apt-get install portaudio19-dev libffi-dev libssl-dev
sudo python -m pip install google-assistant-sdk[samples]
pip install --upgrade google-auth-oauthlib[tool] 
python -m pip install pyopenssl
```
The process takes about 10 minutes to complete.

### Configuration

The following properties should be defined in the configuration file /home/pi/Peppy/config.txt for VA:
```
use.voice.assistant = True

[voice.assistant]
type = Google Assistant
credentials = /home/pi/credentials.json
device.model.id = Peppy
device.id = my_peppy
```
The last two properties should be taken from the file **device_config.json** created during installation stage.

### Usage

Before using VA it's highly recommended either to reduce volume or pause playback or mute. Otherwise the sound from playback can interfere with your voice commands.

Peppy player doesn't use any hotword to activate VA. There are two ways to start VA:
1. If you are using touchscreen or mouse just tap/click on the title bar of any screen.
2. Press button on remote control. I'm using **Audio** button (on remote for WD TV Live player).

If VA was successfully activated it will show the prompt message in the title bar:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/va.jpg|alt=va]]
</p>

You can start saying voice commands specific for the current screen. The list of all commands available for the particular screen can be found on the screen's wiki page.

When Peppy player recognizes the voice command it will print it in the title bar and execute that command. If that doesn't happen try to repeat command or use alternative command.

To stop VA just say **stop** or tap/click on the title bar.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Radio-Playlists) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Equalizer)
