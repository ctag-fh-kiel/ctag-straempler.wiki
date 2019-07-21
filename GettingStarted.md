# CTAG Strämpler Build Instructions

## Hardware
Building your hardware will be explained in the [Wiki of the PCB repository](https://github.com/ctag-fh-kiel/esp32-eurorack-audio).

## Software

### Setup your software development environment
You can either follow the steps on [ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/get-started/index.html) to create your development environment or use this [Vagrant file](https://github.com/ctag-fh-kiel/esp32-idf-vagrant.git) to create a ready made virtual box vm which includes ESP-IDF, VS Code and some libs.

### Flashing pre-built binaries
If you do not want to compile your own binaries (steps below) you can alternatively flash the binary files included in the [bin directory](https://github.com/ctag-fh-kiel/ctag-straempler/tree/master/bin) of the source repository. You will need esptool.py up and running (see step above). The shell script flash.sh illustrates the commands needed for flashing, on Linux you may simply execute it by ``` ./flash.sh ``` .

### Installing / replacing standard ESP-IDF
We use a modified version of ESP-IDF which enables fatfs fastseek to be able to fluently stream large audio files. This modified version is available [here](https://github.com/ctag-fh-kiel/esp-idf). We try to track ESP-IDF master branch to stay bleeding edge. Steps involved:

Go to base dir with standard ESP-IDF and rename or remove (e.g. mv esp-idf esp-idf-espressif), then pull our modified version as below:
``` 
git clone https://github.com/ctag-fh-kiel/esp-idf.git
cd esp-idf
git submodule update --init
```

### Setup Toolchain
We use the latest GCC compiler version 8.2 to get maximum performance. To set up the GCC 8.2 toolchain follow the instructions on this [forum](https://esp32.com/viewtopic.php?t=7400).

### Setup ULP Toolchain
We use the ULP (Ultra Low Power) coprocessor of the ESP32 for polling the control voltage ADC and config the codec. This reduces load from the CPUs. To set up the ULP toolchain you can follow the steps from the [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/api-guides/ulp.html).

### Setup the Project
When you followed all the steps you are good to go and you can clone the repository using:
```
git clone --recursive https://github.com/ctag-fh-kiel/ctag-straempler.git
```
The ```--recursive``` option is needed to get all used dependencies. When you used the standard ```git clone``` command you have to navigate to your repository, open a terminal and type:
```
git submodule update --init --recursive
```

After this you can move on.

### ESP-IDF configuration (this is needed to compile the code the right way):
The repository contains the file *sdkconfig* which contains the correct IDF project configuration. Still, you may want to check that everything is set correctly with the following steps. It is also required to do a *"make menuconfig"* once you compile for the first time or change the ESP-IDF.
- make menuconfig
    - Serial flasher config
        - 2Mbaud rate, compressed upload, QIO, 80MHz, 16MB
    - Straempler
        - Set correct pins for the encoder, swap if rotation behaviour is inverted, depends on used rotary encoder.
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
        - FAT file system, 5 concurrent files, use external ram for descriptors

### Flashing the Hardware

After finishing all the steps above you can build and flash your connected device with the command: ```make flash``` or ```make flash monitor``` for monitoring state, debug and error messages. Plug in the USB cable with CTAG Strämpler and your host PC.