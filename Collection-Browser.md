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

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Collection-Player) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Web-UI)