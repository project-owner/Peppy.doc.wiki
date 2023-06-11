The player currently provides two categories of icons:

* **Line** - the lightweight outline icons (default).
* **Original** - the original filled icons.

The player provides three types of icons:

* **Monochrome** (default) - the icons have one color for the regular state and one color for the selected state
* **Bi-Color** - the icons have two colors for the regular state and two colors for the selected state
* **Gradient** - the icons have two-color gradient for the regular state and two-color gradient for the selected state

The following image shows icons of different categories and types:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/icons-1.jpg|alt=icons-1]]
</p>

The icons' type and colors can be defined in the configuration file **/home/pi/Peppy/config.txt**:

```
[icons]
category = line
type = monochrome
color.1.main = 160,190,210
color.1.on = 255,190,120
color.2.main = 70,140,150
color.2.on = 155,90,20
```

The same parameters can be modified using the Configuration Web UI:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/icons-editor.png|alt=icons-editor]]
</p>

The following table shows the examples of using the properties and screenshots corresponding to the specific set of properties.

| Type | Properties | Screenshot |
|:-----|:-----------|:-----------|
| Monochrome | [icons]<br>type = monochrome<br>color.1.main = 160,190,210<br>color.1.on = 255,190,120<br>color.2.main = 70,140,150<br>color.2.on = 155,90,20 | ![](/project-owner/Peppy.doc/blob/master/images/software/icon-1.png) |
| Bi-Color | [icons]<br>type = bi-color<br>color.1.main = 255,190,120<br>color.1.on = 220,200,255<br>color.2.main = 242,107,106<br>color.2.on = 190,130,180 | ![](/project-owner/Peppy.doc/blob/master/images/software/icon-2.png) |
| Gradient | [icons]<br>type = gradient<br>color.1.main = 255,190,120<br>color.1.on = 220,200,255<br>color.2.main = 242,107,106<br>color.2.on = 190,130,180 | ![](/project-owner/Peppy.doc/blob/master/images/software/icon-3.png) |

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Background) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Fonts)