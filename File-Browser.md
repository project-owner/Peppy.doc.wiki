**File Browser** screen allows to navigate through the file system and select audio files for playback. The screen can be opened from the [**File Player**](https://github.com/project-owner/Peppy.doc/wiki/File-Player) screen and consists of the following components:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/fb.png|alt=fb]]
</p>

If folder contains one of the image files listed in the property **folder.images** then that image will be scaled down and displayed as folder icon in the Folder/File menu. If folder doesn't have such images then the default **folder** icon will be displayed instead.

If audio file in MP3 or FLAC format has an embedded image then that image will be displayed in the file browser instead of the default file icon. Only the first image will be displayed if the file has multiple embedded images. The same image will be displayed in the file player. The following screenshots show embedded images for each FLAC file in the file browser and in the file player.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/file-image.png|alt=file-image]]
</p>

### File Types

The file browser will display only items of four types:
| Icon     | Type | Description |
|:---------|:----------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/file-icon.png) | Audio File | Files with extensions aac, ac3, aiff, ape, flac, m4a, mp3, mp4, ogg, opus, wav, wma, wv |
| ![](/project-owner/Peppy.doc/blob/master/images/software/playlist-icon.png) | Playlist | Files with extensions m3u and cue  |
| ![](/project-owner/Peppy.doc/blob/master/images/software/image-icon.png) | Image File | Files with extensions jpg, png, gif, tga, tif  |
| ![](/project-owner/Peppy.doc/blob/master/images/software/folder-icon.png) | Folder | Folder which contains any files. It can be empty.  |

### Performance

To improve the performance of the File Browser the functionality which is reading and processing images is disabled by default. That includes the functionality which reads and shows the folder image (e.g. folder.jpg), reads and shows the images embedded into the audio files and functionality which reads and shows the icons for the image files (e.g. jpg, png). The following properties control this functionality:
```
[file.browser]
...
enable.folder.images = False
enable.embedded.images = False
enable.image.file.icon = False

```

| Property     | False (default) | True |
|:---------|:----------|:------------|
| enable.embedded.images | ![](/project-owner/Peppy.doc/blob/master/images/software/images-track-default.png) | ![](/project-owner/Peppy.doc/blob/master/images/software/images-track-image-enabled.png) |
| enable.folder.images | ![](/project-owner/Peppy.doc/blob/master/images/software/images-default.png) | ![](/project-owner/Peppy.doc/blob/master/images/software/images-folder-images-enabled.png) |
| enable.image.file.icon | ![](/project-owner/Peppy.doc/blob/master/images/software/images-image-default.png) | ![](/project-owner/Peppy.doc/blob/master/images/software/images-image-enabled.png) |

Each enabled functionality will slow down the File Browser as it will need to read potentially large images and scale them down to the icon size. That will increase time required to show the folder content especially when folder contains many files.

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:----------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-down-icon.png) | Previous Page | ![](/project-owner/Peppy.doc/blob/master/images/software/previous-button.png) | Page Down | previous page | Switch to the previous page |
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home          | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home     | home, go home | Go to Home Screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/user-home-icon.png) | Music Folder/User Home | ![](/project-owner/Peppy.doc/blob/master/images/software/options-button.png) | M        | music | Switch to the Music Folder (if present) or User Home |
| ![](/project-owner/Peppy.doc/blob/master/images/software/root-icon.png) | Root Folder   | ![](/project-owner/Peppy.doc/blob/master/images/software/search-button.png) | R        | root | Switch to OS Root Folder |
| ![](/project-owner/Peppy.doc/blob/master/images/software/parent-icon.png) | Parent Folder | ![](/project-owner/Peppy.doc/blob/master/images/software/eject-button.png) | P        | parent | Go to the Parent Folder |
| ![](/project-owner/Peppy.doc/blob/master/images/software/back-icon.png) | Back to File Player | ![](/project-owner/Peppy.doc/blob/master/images/software/back-button.png) | Esc      | back, go back | Go back to the File Player |
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-up-icon.png) | Next Page     | ![](/project-owner/Peppy.doc/blob/master/images/software/next-button.png) | Page Up   | next page | Switch to the next page |
|  | Left | ![](/project-owner/Peppy.doc/blob/master/images/software/left-button.png) | Arrow key Left   | left, go left | Select item on the left |
|  | Right| ![](/project-owner/Peppy.doc/blob/master/images/software/right-button.png) | Arrow key Right | right, go right | Select item on the right |
|  | Up | ![](/project-owner/Peppy.doc/blob/master/images/software/up-button.png) | Arrow key Up   | up, go up | Select item above |
|  | Down | ![](/project-owner/Peppy.doc/blob/master/images/software/down-button.png) | Arrow key Down   | down, go down | Select item below |
|  | Select menu item | ![](/project-owner/Peppy.doc/blob/master/images/software/ok-button.png) | Enter   | okay, select | Select highlighted menu item |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Radio-Favorites) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/File-Menu)