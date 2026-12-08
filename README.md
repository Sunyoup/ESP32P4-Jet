# ESP32P4-Jet

This is an application of CubeCoders' Jet (https://github.com/CubeCoders/Jet) 3D renderring library.

## Hardware

This is desinged for Waveshare's ESP32-P4-WIFI6-POE-ETH board & 5-DSI-TOUCH-A, 8-DSI-TOUCH-A or 10.1-DSI-TOUCH-A LCD display:

- https://docs.waveshare.com/ESP32-P4-WIFI6-POE-ETH
- https://www.waveshare.com/wiki/5-DSI-TOUCH-A
- https://www.waveshare.com/wiki/8-DSI-TOUCH-A
- https://www.waveshare.com/wiki/10.1-DSI-TOUCH-A

But you can select other products from Waveshare.

## Features

- 3D objects(plane, cube, sphere) are rotating.
- The camera viewpoint can be moved using touch and drag.
- Object magnification can be changed using 2 finger touch.

## Instruction

This is tested with ESP-IDF v5.5.3 and v5.5.5 (ESP32-P4X with 8-DSI-TOUCH-A).

```
git clone --recursive https://github.com/Sunyoup/ESP32P4-Jet.git
cd ESP32P4-Jet
rm -rf components/Jet/src/JetConfig.example.hpp
cp JetConfig.hpp components/Jet/src/
```

## In case of ESP32-P4 (ESP32-P4 rev < 3.x, 360MHz)

```
idf.py menuconfig
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 5-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 8-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 10.1-DSI-TOUCH-A Display"
- Go to "Component config" -> "Hardware Settings" -> "Chip revision" -> "[*] Select ESP32-P4 revisions <3.0 (No >=3.x Support)" : Check.
- Go to "Component config" -> "ESP System Settings" -> "[ ] Force 400MHz on revision < 3.0 (EXPERIMENTAL)" : Uncheck.
- Go to "Component config" -> "ESP PSRAM" -> "PSRAM config" -> "Set PSRAM clock speed" -> "(X) 200MHz clock speed"
(Save sdkconfig)
idf.py flash monitor
```

or 

```
cp sdkconfig.ESP32P4 sdkconfig
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 5-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 8-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 10.1-DSI-TOUCH-A Display"
(Save sdkconfig)
idf.py flash monitor
```

## In case of ESP32-P4X (ESP32-P4 rev3.x, pure 400MHz)

Before the stage of "idf.py menuconfig":

- Chip revision should be 3.x.
- The bootloader size should be increased.
- sdkconfig.ESP32P4X contains those options.

```
idf.py menuconfig
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 5-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 8-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 10.1-DSI-TOUCH-A Display"
- Go to "Component config" -> "Hardware Settings" -> "Chip revision" -> "[ ] Select ESP32-P4 revisions <3.0 (No >=3.x Support)" : Uncheck.
- Go to "Component config" -> "ESP PSRAM" -> "PSRAM config" -> "Set PSRAM clock speed" -> "(X) 250MHz clock speed"
(Save sdkconfig)
idf.py flash monitor
```

or 

```
cp sdkconfig.ESP32P4X sdkconfig
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 5-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 8-DSI-TOUCH-A Display"
or
- Go to "Component config" -> "Board Support Package(ESP32-P4)" -> "Display" -> "Select LCD type" -> "Waveshare 10.1-DSI-TOUCH-A Display"
(Save sdkconfig)
idf.py flash monitor
```

## License

This project is open-source and released under the **GNU General Public License v3.0 (GPL-3.0)** for non-commercial and educational purposes.

### Component Licenses & Attributions

* **Jet 3D Engine**: Created by [CubeCoders](https://cubecoders.com/). 
  * The `components/Jet` directory is subject to the original licensing terms set by CubeCoders.
