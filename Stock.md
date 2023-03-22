The **Stock** screensaver fetches the current information about specified stocks. To get this information the player leverages the [Python binding](https://github.com/ranaroussi/yfinance) for the [**Yahoo! Finance API**](https://finance.yahoo.com/).

### Disclaimer
The information in this screensaver **should not be used for making any financial decisions.**

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/stock-1.png|alt=stock-1]]
</p>

### Updating Process

While player is fetching the information from the **Yahoo! Finance API** it shows the ellipsis (dots) to indicate the ongoing process. During this process the information from the previous fetch will be displayed on screen.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/stock-3.png|alt=stock-3]]
</p>

### Configuration Parameters
The screensaver configuration parameters can be modified in the file **screensaver-config.txt**:
```
[Plugin Configuration]
update.period = 16
ticker = AAPL, AMZN, MSFT, NFLX
```
* **update.period** - defines in seconds time interval for screen updates.
* **ticker** - the comma separated list of stock tickers can be specified in this parameter.

These parameters can be specified in the **Configuration Web UI** as well:
<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/stock-2.png|alt=stock-2]]
</p>


[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Horoscope) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Random)