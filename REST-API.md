The REST API enables creation of the alternative GUIs (rich and web) for the Peppy Player. That also enables the access to the player from a command line (e.g. using **curl**).

### Resources

| Resource | HTTP Method | Request Example | Response | Description |
|:---------|:------------|:---------|:--------|:------------|
| icon     | GET         | http://localhost:8000/icon/home.svg | SVG or PNG | GUI icon |
| flag     | GET         | http://localhost:8000/flag/Czech/flag.png | PNG | Flag image |
| backgrounds | GET      | http://localhost:8000/backgrounds/bgr-1.jpg | JPG | Background image |
| fonts     | GET        | http://localhost:8000/fonts | JSON | List of available fonts |
| font     | GET         | http://localhost:8000/font/FiraSans.ttf | TTF font | GUI font |
| parameters | GET       | http://localhost:8000/parameters | JSON | Configuration parameters |
| savers   | GET         | http://localhost:8000/savers | JSON | Screensavers configuration |
| labels   | GET         | http://localhost:8000/labels?language=English-USA | JSON | Localized labels |
| timezone | GET         | http://localhost:8000/timezone | Text | Current timezone |
| log      | GET         | http://localhost:8000/log | Text | Log file |

### Playlists

| Resource | HTTP Method | Request Example | Response | Description |
|:---------|:------------|:---------|:--------|:------------|
| podcasts | GET         | http://localhost:8000/podcasts | Text | Podcast playlist |
| streams  | GET         | http://localhost:8000/streams | Text | Streams playlist |

### Commands

| Resource | HTTP Method | Request Example | Response | Description |
|:---------|:------------|:---------|:--------|:------------|
| ping     | GET         | http://localhost:8000/command/ping | "success" | Ping command |
| reboot   | POST         | http://localhost:8000/command/reboot |  | Reboot command |
| shutdown | POST         | http://localhost:8000/command/shutdown | | Shutdown command |


