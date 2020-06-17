The Weather screensaver displays today's weather and 6 days weather forecast. This functionality is based on Yahoo!Weather web service. It allows to get weather conditions for any location in the world. **The timestamp in the upper-right corner indicates the time when Yahoo!Weather service collected/updated the weather info. This is not the current time.**

Here are the screenshots of the screensaver for all default languages/countries (resolution 320*240):

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-us-new.png|alt=weather-us]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-de-new.png|alt=weather-de]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-fr-new.png|alt=weather-fr]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-it-new.png|alt=weather-it]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-sp-new.png|alt=weather-sp]]
</p>
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/weather-ru-new.png|alt=weather-ru]]
</p>

Many thanks to Nadia (France), Klaus (Germany) and Francesco (Italy) for their help in localization of the weather labels.

### Configuration Parameters
The screensaver has its own configuration file **weather-config.txt**. This file is located in the folder specific for each language. For example for German it's located in folder **/home/pi/Peppy/languages/German**. Here is the description of the most important configuration parameters:

* **city** - specify here English name of your town/city e.g. Munich. This name is used to search for weather conditions.
* **city.label**  - here you can specify town/city name as it will appear in UI e.g. München
* **country** - define country in this parameter
* **region** - this parameter can be used to avoid ambiguity. For example almost all states in USA have city/town called Washington. Therefore D.C. should be defined in this parameter for USA capital.
* **update.period** - update period can be defined in this parameter in seconds (default - 10 seconds). This period defines how often the screen with today's weather will be replaced by the 6 days forecast screen.
* **unit** - this parameter can be used to define temperature unit. It can be either 'c' for Celsius or 'f' for Fahrenheit.
* **military.time.format** - this property can be used to specify military time format (e.g. 23:00).

Here is example of configuration parameters for Munich:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/w-0.png|alt=w-0]]
</p>

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Spectrum-Analyzer) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Lyrics)
