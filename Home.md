OpenHAB playground with ESP8266 based sensors and actors [here](https://github.com/jsitera/home-infrastructure/wiki/Home-infrastructure-based-on-OpenHAB).

OpenHAB info / links and notes about OpenHAB [here](https://github.com/jsitera/home-infrastructure/wiki/openHAB-info).

# Overall architecture
* TCP/IP based communication (Ethernet or Wifi), not [LPWAN](https://en.wikipedia.org/wiki/LPWAN). Typical actor/sensor needs to send/receive frequent messages.
* Heterogeneous environment - designed to make various components (actors/sensors/consumer electronics) to work together.

# Misc
## Interesting products as actors/sensors
* https://github.com/Protoneer/WifiPixels
* [LYT8266 LED bulb](https://authometion.com/shop/en/home/13-lyt8266.html)