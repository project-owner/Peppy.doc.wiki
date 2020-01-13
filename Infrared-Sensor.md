[Infrared Sensor model 1838](https://www.ebay.com/itm/10pcs-New-TL1838-VS1838B-Universal-Infrared-IR-Receiver-Arduino-Compatible/323402075720) was used for Peppy player. The sensor output signal can be connected to any spare GPIO pin. I connected sensor output to the GPIO pin #23 as it's not used neither by Amp+ nor by touchscreen. It was chosen because it's located close to the Ground pin. Therefore it's easier to make ribbon cable for this connection - those wires in the cable will be located next to each other.

The sensor's power pin can be connected either to +3.3V or +5V. Originally I connected it to +3.3V. That caused some issues. For example, remote control stopped working when USB WiFi dongle was connected to the Raspberry Pi. Also there were some glitches in the software even with Ethernet network cable connected instead of USB dongle. All issues gone when the sensor's power pin was connected to +5V instead of +3.3V. To be on the safe side 1KOhm resistor was connected in series to the pin which goes to GPIO.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/hardware/ir-1.png|alt=ir-1]]
</p>

The sensor was mounted above the [touchscreen](https://github.com/project-owner/Peppy.doc/wiki/Touchscreen) right in the middle of the front panel. The length of connecting cable/wires is not so critical just don't make it too long.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/hardware/ir-2.jpg|alt=ir-2]]
</p>

Any infrared remote could be used to control Peppy player. I had a spare remote from WD TV Live player so I configured the Peppy player to use that remote. The separate [chapter](https://github.com/project-owner/Peppy.doc/wiki/LIRC) will explain how to configure a remote control for Raspberry Pi.

All buttons required to control Peppy player were outlined in the following image:

<p align="center">
[[https://raw.githubusercontent.com/project-owner/Peppy.doc/master/images/hardware/remote-wd.jpg|alt=rc]]
</p>

The front panel of the Peppy player is made of the black opaque acrylic glass which blocks infrared signal. That's why the small hole was drilled in the front panel and round window created from a transparent acrylic glass was inserted into that hole and glued to the panel.
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/hardware/ir-3.jpg|alt=ir-3]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Power-Supply) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Rotary-Encoders)