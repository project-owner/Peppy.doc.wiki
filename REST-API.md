The REST API enables creation of the alternative GUIs (rich and web) for the Peppy Player. That also enables the access to the player from a command line (e.g. using **curl**).

## Resources

| Resource | HTTP Method | Request| Response | Description |
|:---------|:------------|:---------|:--------|:------------|
| icon     | GET         | http://localhost:8000/icon/home.svg | SVG or PNG | GUI icon |
| flag     | GET         | http://localhost:8000/flag/Czech/flag.png | PNG | Flag image |
| backgrounds | GET      | http://localhost:8000/backgrounds/bgr-1.jpg | JPG | Background image |
| font     | GET         | http://localhost:8000/font/FiraSans.ttf | TTF font | GUI font |
| parameters | GET       | http://localhost:8000/parameters | JSON | Configuration parameters |
| savers   | GET         | http://localhost:8000/savers | JSON | Screensavers configuration |
| labels   | GET         | http://localhost:8000/labels?language=English-USA | JSON | Localized labels |