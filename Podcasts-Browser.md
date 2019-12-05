[The default podcasts playlist](https://github.com/project-owner/Peppy/blob/master/podcasts/podcasts.m3u) contains 12 links to the classical music podcasts. The playlist is located in the file **/home/pi/Peppy/podcasts/podcasts.m3u**. The default links to the podcasts can be removed from the playlist and new user-defined links can be added instead. The link should point to the podcast's RSS feed.

Peppy player can handle only audio podcasts. It doesn't handle video podcasts (files with extension 'mp4').

### Podcasts Browser
The Podcasts Browser allows to select the particular podcast from the playlist. The player loads and parses podcast's feed file for each podcast. From the feed file player fetches the link to the podcast's logo image, loads the image and displays that image in menu together with short podcast description fetched from the feed file as well.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/podcasts.png|alt=podcasts]]
</p>

### Podcast Episodes Browser
The Podcast Episodes Browser will be displayed upon clicking on the podcast in the Podcast Browser (see above). The episode browser will display three episodes per page. The episodes can be in one of the three states:
1. **Available**. This is the default state indicating that the episode is available online.
2. **Loading**. This state indicates that the episode is currently loading to the local disk. 
3. **Saved**. This state indicates that the episode was successfully downloaded to the disk. The saved episodes can be played back in the offline mode when there is no the Internet connection.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/episode-status.png|alt=episode-states]]
</p>

To download the episode it should be kept pressed for about 1 second. The episodes will be loaded to the folder specified in the property **podcasts.folder** in the config.txt file. Here is the default location:
```
podcasts.folder = /home/pi/podcasts
```
The player doesn't create the folder for download if it doesn't exist. The folder should be created in advance.

To delete the downloaded episode from the disk the corresponding menu item should be kept pressed for about one second.

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:----------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-down-icon.png) | Previous Page | ![](/project-owner/Peppy.doc/blob/master/images/software/previous-button.png) | Page Down | previous page | Switch to the previous page |
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home          | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home     | home, go home | Go to Home Screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/podcasts-icon.png) | Podcasts Menu | ![](/project-owner/Peppy.doc/blob/master/images/software/options-button.png) | M        | menu | Switch to the Podcasts Browser |
| ![](/project-owner/Peppy.doc/blob/master/images/software/back-icon.png) | Back to the previous screen | ![](/project-owner/Peppy.doc/blob/master/images/software/back-button.png) | Esc      | back, go back | Go back to the previous screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | ![](/project-owner/Peppy.doc/blob/master/images/software/play-button.png) | Space      | player, go player | Open Podcasts Player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-up-icon.png) | Next Page     | ![](/project-owner/Peppy.doc/blob/master/images/software/next-button.png) | Page Up   | next page | Switch to the next page |
|  | Up | ![](/project-owner/Peppy.doc/blob/master/images/software/up-button.png) | Arrow key Up   | up, go up | Select item above |
|  | Down | ![](/project-owner/Peppy.doc/blob/master/images/software/down-button.png) | Arrow key Down   | down, go down | Select item below |
|  | Select menu item | ![](/project-owner/Peppy.doc/blob/master/images/software/ok-button.png) | Enter   | okay, select | Select highlighted menu item |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Podcasts-Player) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Equalizer-UI)