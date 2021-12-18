The Language screen provides menu for switching to the new language. By default Peppy player supports the following languages and has radio station playlists for each language/country:

1. **English/USA**
2. **German**
3. **French**
4. **Italian**
5. **Spanish**
6. **Russian**
7. **Dutch**
8. **Czech**
9. **Polish**

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/language.png|alt=language]]
</p>

After switching to new language all UI labels will be displayed using that new language and playlists for new language will be loaded. All labels are placed in the single resource bundle file in UTF-8 format (labels.properties). The Peppy player doesn't check the current locale. It will save current language to the configuration file. When it starts next time the language from the configuration file will define which resource bundle to load.

Each language can be switched on/off either directly in the configuration file **lamguages.txt** or using Configuration Web UI.
```
[languages.menu]
English-USA = True
German = True
French = True
Italian = True
Spanish = True
Russian = True
Dutch = True
Czech = True
Polish = True
```

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/language-config.png|alt=language-config]]
</p>

There is just one font in the player which is used to display text - [FiraSans.ttf](https://github.com/mozilla/Fira/tree/master/ttf). This font supports all default languages used in the player.

### Navigation

| Icon     | Name     | Remote Control (WD TV)   | Keyboard | Voice Command | Description |
|:---------|:---------|:------------------------:|:--------:|:--------------|:------------|
| ![](/project-owner/Peppy.doc/blob/master/images/software/home-icon.png) | Home | ![](/project-owner/Peppy.doc/blob/master/images/software/home-button.png) | Home      | home, go home | Open Home screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/player-icon.png) | Player | ![](/project-owner/Peppy.doc/blob/master/images/software/play-button.png) | Space      | player | Open current player screen |
| ![](/project-owner/Peppy.doc/blob/master/images/software/en_us-icon.png) | English/US | | | english | Switch to English language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/fr-icon.png) | French | | | french | Switch to French language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/de-icon.png) | German | | | german | Switch to German language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/it-icon.png) | Italian | | | italian | Switch to Italian language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/sp-icon.png) | Spanish | | | spanish | Switch to Spanish language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/ru-icon.png) | Russian | | | russian | Switch to Russian language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/nl-icon.png) | Dutch| | | dutch | Switch to Dutch language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/cz-icon.png) | Czech| | | czeck| Switch to Czech language |
| ![](/project-owner/Peppy.doc/blob/master/images/software/pl-icon.png) | Polish| | | polish| Switch to Polish language |
|  | Voice Assistant| ![](/project-owner/Peppy.doc/blob/master/images/software/audio-button.png) |     |  | Activate/Deactivate Voice Assistant |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Timer) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Network)