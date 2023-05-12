The **Horoscope** screensaver shows daily horoscopes for 12 zodiac signs. In order to do that the player leverages the [Python binding](https://github.com/sameerkumar18/pyaztro) for the [**aztro**](https://github.com/sameerkumar18/aztro) astrology API.

**WARNING!!!** The **aztro** API doesn't work anymore. As a result the Horoscope screensaver is not available. It will be fixed in the next release.

The player uses the **Google Translate API** to translate texts from English to other languages.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/horoscope-1.jpg|alt=horoscope-1]]
</p>

### Configuration Parameters
The following screensaver configuration parameters can be found in the file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 16

[Zodiac]
aries = True
taurus = True
gemini = True
cancer = True
leo = True
virgo = True
libra = True
scorpio = True
sagittarius = True
capricorn = True
aquarius = True
pisces = True

```
* **update.period** - defines in seconds time interval for screen updates.
* **Zodiac** - each zodiac sign can be enables/disabled in this section.

The same parameters can be also specified in the **Configuration Web UI**:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/horoscope-2.png|alt=horoscope-2]]
</p>


[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Monitor) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Stock)