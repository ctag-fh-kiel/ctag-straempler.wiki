# CTAG Strämpler Get Started Developing

## Hardware
Building your hardware will be explained in the [Wiki of the PCB repository]().

## Software

### Setup your software development environment
You can either follow the steps on [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html) to create your development environment or use this [Vagrant file](https://github.com/ctag-fh-kiel/esp32-idf-vagrant.git) to create a ready made virtual box vm which includes ESP-IDF, VS Code and some libs.

### Installing / replacing standard ESP-IDF
We use a modified version of ESP-IDF which enables fatfs fastseek to be able to fluently stream large audio files. This modified version is available [here](). We try to track ESP-IDF master branch to stay bleeding edge. Steps involved:
```
go to base dir with standard ESP-IDF and rename or remove 
git clone https://github.com/ctag-fh-kiel/esp-idf.git
cd esp-idf
git submodule update --init
```

### Setup Toolchain
For getting all benefits of the GCC compiler version 8.2 we use an alternative Toolchain, so when you reach the point where you are setting up the Toolchain follow the instructions on this [Forum](https://esp32.com/viewtopic.php?t=7400).

### Install ULP-Drivers
To gain even more power we also use the ULP (Ultra Low Power) coprocessor of the ESP32. To set up the needed driver configuration you can follow the steps from the [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/ulp.html). The ULP is used to continously sample ADC control inputs, without burdening the CPUs.

### Setup for the Project
When you followed all the steps you are good to go and you can clone the repository using:
```
git clone --recursive https://gitlab.iue.fh-kiel.de/robert.manzke/esp32-sampler.git
```
The ```--recursive``` option is needed to get all used dependencies. When you used the standard ```git clone``` command you have to navigate to your repository, open a terminal and type:
```
git submodule update --init --recursive
```

After this you can move on.

### Make Menuconfig
Before you are able to flash your hardware board for the first time you have to make sure everything is set up correctly. To achieve this navigate to your project folder and start the terminal. Then type: ```make menuconfig```

After that you should see a screen in your terminal which looks like this: 

![Menuconfig Screen](img/menuconfig.png)

### ESP-IDF configuration (this is needed to compile the code the right way):
- make menuconfig
    - Serial flasher config
        - 2Mbaud rate, compressed upload, QIO, 80MHz, 16MB
    - Straempler
        - Set time zone
        - Set correct pins for the encoder, swap if behaviour is inverted, depends on used rotary encoder
            - Encoder A pin 33 (default setting)
            - Encoder B pin 35 (default setting)
    - Partition table
        - Custom, set app size to 2M (custom partition.csv included in repo)
    - Compiler options
        - Release mode (-Os)
    - Component config
        - ESP32 specific
            - 240MHz CPU clock
            - Support for SPI RAM, make allocatable with heaps_caps_malloc, 80MHz clock speed, enable allocate WiFi and LWIP in SPIRAM
            - 4k event loop stack size
            - 4k main task stack size
            - 2k IPC stack size
            - 2k high res-timer stack size
            - Enable ULP, 2k RTC slow mem reserved
            - No task watchdog
            - Main XTAL freq 40MHz
        - HTTP server, set 2k max http header req length
        - FAT file system, 5 concurrent files

### Flashing the Hardware

After finishing all the steps above you can build and flash your connected device with the command: ```make flash``` or ```make flash monitor``` for monitoring state, debug and error messages. Plug in the USB cable with CTAG Strämpler and your host PC.