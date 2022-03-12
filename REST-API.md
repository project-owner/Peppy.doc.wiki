The REST API enables creation of the alternative GUIs (rich and web) for the Peppy Player. That also enables the access to the player from a command line (e.g. using **curl**).

## Resources

| Resource | HTTP Method | Path | Response | Example | Description |
|:---------|:------------|:-----|:---------|:--------|:------------|
| Icon     | GET         | /icon | SVG or PNG icon | http://localhost:8000/icon/home.svg | Get the icon stored in folder **icons** |
| Flag     | GET         | /flag | PNG image | http://localhost:8000/flag/Czech/flag.png | Get the flag image |
| Font     | GET         | /font | TTF font | http://localhost:8000/font/FiraSans.ttf | Get the font stored in folder **font** |