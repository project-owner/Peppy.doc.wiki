It's possible to adjust the file menu appearance and behavior by adjusting different properties in the **file.browser** section of the **config/txt** file:
```
[file.browser]
audio.file.extensions = aac,ac3,aiff,ape,flac,m4a,mp3,mp4,ogg,opus,wav,wma,wv
playlist.file.extensions = m3u,cue
folder.images = folder.jpg,folder.png,cover.jpg,cover.png,front.jpg,front.png
cover.art.folders = covers,artwork,scans,art
show.embedded.images = mp3,flac,mp4,m4a
hide.folder.name = False
image.area = 18
image.size = 90
image.size.without.label = 96
icon.size = 60
padding = 2
rows = 5
columns = 2
alignment = left
sort.by.type = False
wrap.lines = False
horizontal.layout = True
font.height = 38
```
The following images show the meaning of the dimension properties.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/fb-icon-size.png|alt=icon]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/fb-size.png|alt=icon]]
</p>

The rest properties will be explained in the following sections.

### Default / Hidden Folder Name / Original

The following table shows how the file menu looks like with default parameters, with hidden folder names and the look & feel of the original file menu.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| Default | hide.folder.name = False<br>image.area = 18<br>image.size = 90<br>image.size.without.label = 96<br>icon.size = 60<br>padding = 2<br>rows = 5<br>columns = 2<br>alignment = left<br>sort.by.type = False<br>wrap.lines = False<br>horizontal.layout = True<br>font.height = 38 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-default.png) |
| Hide folder name | hide.folder.name = True<br>rows = 2<br>columns = 5<br>font.height = 14 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-hide-folder-name.png) |
| Original | image.area = 74<br>rows = 3<br>columns = 3<br>alignment = center<br>font.height = 50 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-original.png) |

### Alignment

The label and icon alignments can be changed by means of the **alignment** parameter.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| Left (default) | image.area = 18<br>rows = 5<br>columns = 2<br>alignment = left<br>font.height = 38 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-default.png) |
| Center | image.area = 74<br>rows = 3<br>columns = 3<br>alignment = center<br>font.height = 50 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-original.png) |
| Right | image.area = 18<br>rows = 5<br>columns = 2<br>alignment = right<br>font.height = 38 | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-alignment-right.png) |

### Sorting

The file menu items can be sorted either alphabetically or by item type. There are such types as **files**, **playlists** and **folders**. If menu was sorted by type then the folders will be displayed first, then playlists and then files.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| Alphabetical (default) | sort.by.type = False | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-sort-by-abc.png) |
| Sort by type | sort.by.type = True | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-sort-by-type.png) |

### Wrapping

The default setting is **No Wrapping**. It makes long strings appear as truncated and with the ellipsis at the end.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| No Wrapping (default) | wrap.lines = False | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-sort-by-abc.png) |
| Wrapping | wrap.lines = True | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-wrap-lines.png) |

### Layout

The horizontal layout is the default one.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| Horizontal (default) | horizontal.layout = True | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-default.png) |
| Vertical | horizontal.layout = False | ![](/project-owner/Peppy.doc/blob/master/images/software/fb-vertical-layout.png) |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/File-Browser) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/File-Player)