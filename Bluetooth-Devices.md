It's possible to connect Bluetooth devices to the Raspberry Pi models 3/3+ and Zero W. There are many different Bluetooth devices on the market. The following portable Bluetooth speakers have been tested with Peppy player:

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/hardware/bt.jpg|alt=bt]]
</p>

1. [RAVEtone 20W Wireless HD Stereo Speaker](https://www.amazon.com/Portable-Bluetooth-Speakers-RAVEtone-Hands-free/dp/B079HSWWNC)
2. [Bluetooth Speaker Pink Flower Print Ashley Mary](https://www.ebay.com/sch/i.html?_nkw=Bluetooth+Speaker+Pink+Flower+Print+Ashley+Mary)

You can use any other Bluetooth device which you have in your disposal. The connection/configuration procedure is the same for all types of Bluetooth devices.

Before starting Bluetooth configuration procedure **bluealsa** library should be installed on Raspberry Pi. This library will be included to the Peppy Player [Disk Images](https://github.com/project-owner/PeppyPlayers.doc/wiki/Disk-Images) starting from **Rubens Edition**. Therefore there is no need to install it if one of the Rubens Edition Disk Images was in use. Also **bluealsa** library is available on **Raspbian Stretch with Desktop**. Only **Stretch Lite** needs **bluealsa** installation.

Install **bluealsa** library using the following command:
```
sudo apt-get install bluealsa
```

Bluetooth device connection procedure includes the following steps:
1. **Find a [MAC Address](https://en.wikipedia.org/wiki/MAC_address)** of your Bluetooth device. This address serves as unique identifier for network devices.
2. **Use the MAC Address** found in the previous step for pairing and connecting your Bluetooth device to Peppy player.
3. **Configure automatic connection** of the Bluetooth device to the Peppy player during startup.

### Find a MAC Address

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Touchscreen) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Passive-Radiators)