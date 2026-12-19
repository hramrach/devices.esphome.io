---
title: "LaskaKit ESP32-C6-DEVKit"
date-published: 2026-12-19
type: misc
standard: global
board: esp32
---

Development board with ESP32-C6-WROOM-1 module, intended for low-power battery-powered devices.

![Board front](https://github.com/LaskaKit/ESP32-C6-DEVKit/blob/main/img/LaskaKit-esp32-c6-devkit-wifi-6--bluetooth-5--zigbee-2.jpg?raw=true)
![Board back](https://github.com/LaskaKit/ESP32-C6-DEVKit/blob/main/img/LaskaKit-esp32-c6-devkit-wifi-6--bluetooth-5--zigbee-3.jpg?raw=true)

USB direct connection to the C6

USB serial adapter connected to the C6 serial (additional USB port)

Battery power and charging circuit, JST connector for battery

GPIO3 battery voltage sensing (ADC)

GPIO23 user button (active low)

GPIO11 for turning on/off peripheral power

GPIO9 SK6812 RGB LED (powered from peripheral power - GPIO11)

GPIO4 SDA, GPIO5 SCL - I2C JST connector compatible with STEMMA QT, Qwiic, .. (powered from peripheral power - GPIO11)

GPIO2 MISO, GIOP6 CLK, GPIO7 MOSI, GPIO18 CS - Similar connector for SPI (powered from peripheral power - GPIO11)

Related github resources https://github.com/LaskaKit/ESP32-C6-DEVKit

## Basic Configuration

``` yaml file=config.yaml
```
