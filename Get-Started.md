## Install the development environment

Install the ESP-IDF framework and toolchain if you haven't done so yet. See [ESP-IDF Programming Guide – Get Started](https://esp-idf.readthedocs.io/en/latest/get-started/)

## Create a new project

Download and unzip _ttn-esp32_ from https://github.com/manuelbl/ttn-esp32/archive/master.zip

Copy the folder _examples/hello_world_ to a new location. _hello_world_ will be your first TTN project.

Copy the entire _ttn-esp32_ folder into your _hello_world/components_ folder. (This might seem a bit strange as the _hello_world_ example is also part of the copied _ttn_esp32_ folder, and now there is an inner _hello_world_ somewhere within the outer _hello_world_. The inner one is just a template for new project and not directly used. See below for alternative setups.)

Your directories should now look like this:

```
hello_world/
+- components/
|  +- ttn-esp32
|     +- ...
+- main/
|   - component.mk
|   - main.cpp
+- Makefile     
```

## Configure the frequency plan

The frequency plan must be configured according to your country and device. Currently, EU868 and US915 are supported.

From the _hello_world_ directory, run:

```
make menuconfig
```

In the menu, select `Component config --->` and then select `The Things Network --->`. Now select `TTN LoRa frequency (none) --->` and choose the correct frequency plan. Then select `Exit` several times and confirm that the new configuration should be saved.


## Register your device with TTN

...