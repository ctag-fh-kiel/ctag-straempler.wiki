# Getting Started

## Installing ESP-IDF
The first step in getting started is to install the ESP-IDF Framework. To get the latest, bleeding edge features we work with the master branch. To get this up and running you should follow the steps described in the [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/) which also should be your first address to search for API-Functions of the FreeRtos-Operating System which is used.
### Setup Toolchain
For getting all benefits of the GCC compiler version 8.2 we use an alternative Toolchain, so when you reach the point where you are setting up the Toolchain follow the instructions on this [Forum](https://esp32.com/viewtopic.php?t=7400).
### Install ULP-Drivers
To gain even more power we also use the ULP (Ultra Low Power) coprocessor of the ESP32. To set up the needed driver configuration you can follow the steps from the [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/ulp.html).

## Setup for the Project
When you followed all the steps you are good to go and you can clone the repository using:
```
git clone --recursive https://gitlab.iue.fh-kiel.de/robert.manzke/esp32-sampler.git
```
The ```--recursive``` option is needed to get all used dependencies. When you used the standard ```git clone``` command you have to navigate to your repository, open a terminal and type:
```
git submodule update --init --recursive
```

After this you can move on.
## Make Menuconfig
Before you are able to flash your hardware board for the first time you have to make sure everything is set up correctly. To achieve this navigate to your project folder and start the terminal. Then type: ```make menuconfig```

After that you should see a screen in your terminal which looks like this: 

![Menuconfig Screen](img/menuconfig.png)

### Serial Flasher Config
As a first step we edit the Serial flasher config. So navigate there and hit select.
On the next page you first should set the default serial port for flashing your hardware. This setting is specific to your OS so you can follow this [Guide](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/establish-serial-connection.html) on how to find out which is your used serial port. After finding out your serial port you have to copy the absolute path into the according field.
Now you can try to increase the Default Buad rate to speed up the flashing process.
Next set the Flash SPI mode to QIO, the Flash SPI speed to 80 MHz and the Flash size to 4MB.

Hit the exit button and open the FREESOUND SAMPLER menu.

### Fressound Sampler Confguration
Here you can now setup the configuration of your WIFI-Network so your ESP can communicate to the Freesound API. For the communication to Freesound you need an api token, for that you need to create an user account and register for an API Key [here](https://freesound.org/home/login/?next=/apiv2/apply).
After you have done this you can go into the Periphery Pins menu. Here you have to set the pin configuration for your specific hardware layout following the table below:

#### Pin configurations

| PCB Rev. | SPI TFT CS  | SPI TFT DC  | SPI TFT MOSI  | SPI TFT SCK  | SPI TFT MISO | ENCODER A  | ENCODER B | PUSH BTN | TRG0 | TRG 1 |
|---|---|---|---|---|---|---|---|---|---|---|
| B (default) | 5  | 26  | 23  | 18 | 19 | 33 | 35 | 34 | 39 | 36 |
| A |  5 | 26  | 23  | 18  | 19 | 33 | 32 | 34 | 35 | 0 |

| PCB Rev. | MCP3208 CS | WM8731 CS  | MCP3208 MISO  | MCP+WM MOSI  | MCP+WM SCK | BCLK  | LRCLK | ADCDATA | DACDATA |
|---|---|---|---|---|---|---|---|---|---|
| B (default) | 32  | 4  | 0  | 13 | 12 | 21 | 25 | 27 | 22 |
| A |  27 | 4  | 21  | 13  | 12 | 17 | 25 | 16 | 22 |

Now you can go back to the home screen and navigate to Component config and then to ESP32-specific.

### ESP32-specific Configuration

Because we have the ESP32-WROOVER module attached to our hardware board we want to use it's ecxternal SPI RAM. To do this you have to activate "Support for external, SPI-connected RAM". Now navigate to the submenu SPI RAM config and set the SPI RAM access method to "Make RAM allocatable using heap_caps_malloc". The Type of SPI RAM in use should be set to Auto-detect and the RAM clock speed to 80 MHz. The last setting we have to make is to activate "Try to allocate memories for WIFI and LWIP in SPIRAM firstly".
Now save your sdkconfig and exit the menu.

## Flashing the Hardware

After finishing all the steps above you can flash your connected device with the command: ```make flash``` or ```make flash monitor``` for monitoring state, debug and error messages.