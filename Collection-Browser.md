The main Collection menu allows to select the particular collection topic:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-10.png|alt=collection-10]]
</p>

The topic menus are sorted in alphabetical ascending order:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-13.png|alt=collection-13]]
</p>

There are two ways to filter the topics:

1. **Alphabet UI**. Selection of the particular alphabet letter will filter out the topic items and show only items which start from the selected letter.
2. **Keyboard UI**. The keyboard menu allows to filter out topic items using user-defined strings.

Here is the example of using the **Alphabet UI**:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-14.png|alt=collection-14]]
</p>

The following image shows the example of using the **Keyboard UI**:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-15.png|alt=collection-15]]
</p>

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:----------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-down-icon.png) | Previous Page | ![](/project-owner/Peppy.doc/blob/master/images/software/previous-button.png) | Page Down | previous page | Switch to the previous page |
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home          | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home     | home, go home | Go to Home Screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/back-icon.png) | Back | ![](/project-owner/Peppy.doc/blob/master/images/software/back-button.png) | Esc      | back, go back | Go back to the previous screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/c-1.png) | Collection   | ![](/project-owner/Peppy.doc/blob/master/images/software/eject-button.png) | P        |  | Open Collection screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/c-2.png) | Topics   | ![](/project-owner/Peppy.doc/blob/master/images/software/options-button.png) | M        |  | Open Collection Topics screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/c-3.png) | Details   | ![](/project-owner/Peppy.doc/blob/master/images/software/setup-button.png) | S        |  | Open Topic Details screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/abc-icon.png) | Alphabet | ![](/project-owner/Peppy.doc/blob/master/images/software/setup-button.png) | S        | | Open Alphabet screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/book-genre-icon.png) | Search | ![](/project-owner/Peppy.doc/blob/master/images/software/search-button.png) | R        |  | Open Search screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | ![](/project-owner/Peppy.doc/blob/master/images/software/play-button.png) | Space        | player | Open current player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/page-up-icon.png) | Next Page     | ![](/project-owner/Peppy.doc/blob/master/images/software/next-button.png) | Page Up   | next page | Switch to the next page |
|  | Left | ![](/project-owner/Peppy.doc/blob/master/images/software/left-button.png) | Arrow key Left   | left, go left | Select item on the left |
|  | Right| ![](/project-owner/Peppy.doc/blob/master/images/software/right-button.png) | Arrow key Right | right, go right | Select item on the right |
|  | Up | ![](/project-owner/Peppy.doc/blob/master/images/software/up-button.png) | Arrow key Up   | up, go up | Select item above |
|  | Down | ![](/project-owner/Peppy.doc/blob/master/images/software/down-button.png) | Arrow key Down   | down, go down | Select item below |
|  | Select menu item | ![](/project-owner/Peppy.doc/blob/master/images/software/ok-button.png) | Enter   | okay, select | Select highlighted menu item |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

### Browsing through the Collection outside of the player

If there is the need to browse through the collection outside of the Peppy Player the command line tool for doing that can be installed this way:

```
sudo apt-get install sqlite3
```

It's available on all major platforms (Linux, Mac and Windows). This tool is also installed on all Peppy Player disk images. The following example shows how to use the command line tool on Windows machine to list all tables used for the Collection functionality by using **.tables** command (peppy.db is the database filename):

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-6.png|alt=collection-6]]
</p>

The output from this command shows that there are only two tables used to store the metadata information:
1. **metadata** table stores the main metadata info such as album, artist, date etc.
2. **summary** table stores the metadata summary like the total number of genres, artists etc.

The following image shows the example of summary table content for the collection created on Windows machine for c:\music folder.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-7.png|alt=collection-7]]
</p>

The next image shows the result of running SQL query for the album named 'The Album'. The query was executed against the **metadata** table:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/collection-8.png|alt=collection-8]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Collection-Player) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Collection-Updating)