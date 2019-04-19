[PlatformIO](https://platformio.org/) and [Visual Studio Code](https://code.visualstudio.com/) are a great combination for IoT development. This guide describes how to use this [The Things Network](https://www.thethingsnetwork.org/) library with PlatformIO:

# 1. Create a project

* Enter a project name.
* Select your board from the list (in the *Espressif 32* section). As far as I can tell, it doesn't really matter which one you choose. If you can't find your board, select *Espressif ESP32 Dev Module*.
* Select *ESP-IDF* from the framework list.
* Click *Finish*


# 2. Add the library

Open the file *platformio.ini* and add the library:

    lib_deps =
        https://github.com/manuelbl/ttn-esp32.git

# 3. Configure the library

Unfortunately, PlatformIO does not support the *Kconfig*/*menuconfig* mechanism, which both the [ESP-IDF framework](https://docs.espressif.com/projects/esp-idf/en/latest/) and this library use for configuration.

So this library must be configured by defining macros, e.g. defining `CONFIG_TTN_LORA_FREQ_EU_868=y` for operation with European frequency.

## Where to put the configuration

The defines can be put in one of two places:

### 1. platformio.ini

Add the defines as *build flags* to `platform.ini`, e.g.:

    build_flags =
        -D CONFIG_TTN_LORA_FREQ_EU_868=y
        -D CONFIG_TTN_RADIO_SX1276_77_78_79=y
        -D CONFIG_TTN_PROVISION_UART_DEFAULT=y
        -D CONFIG_TTN_PROVISION_UART_NUM=0
        -D CONFIG_TTN_TIMER_1_GROUP_0=y
        -D CONFIG_TTN_SPI_FREQ=10000000
        -D CONFIG_TTN_BG_TASK_PRIO=10

### 2. sdkconfig.h

The `sdkconfig.h` is the result of *Kconfig*/*menuconfig*. PlatformIO has already created it and put it into the *src* folder. You can put the defines there, e.g.:

    #define CONFIG_TTN_LORA_FREQ_EU_868 y
    #define CONFIG_TTN_RADIO_SX1276_77_78_79 y
    #define CONFIG_TTN_PROVISION_UART_DEFAULT y
    #define CONFIG_TTN_PROVISION_UART_NUM 0
    #define CONFIG_TTN_TIMER_1_GROUP_0 y
    #define CONFIG_TTN_SPI_FREQ 10000000
    #define CONFIG_TTN_BG_TASK_PRIO 10

## Configuration values

There are no default configuration values. You will have to configure each part below:

### Frequency / region

Define one of these frequencies:

* `TTN_LORA_FREQ_EU_868=y` – Europe (868 MHz)
* `TTN_LORA_FREQ_US_915=y` – North America (915 MHz)
* `TTN_LORA_FREQ_AU_921=y` – Australia (921 MHz)
* `TTN_LORA_FREQ_AS_923=y` – Asia (923 MHz)
* `TTN_LORA_FREQ_AS_923_JP=y` – Asia, region Japan (923 MHz)
* `TTN_LORA_FREQ_IN_866=y` – India (866 MHz)

### Radio chip

Define one of the radio chips (the *Semtech SX1276/7/8/9* choice is more likely):

* `TTN_RADIO_SX1272_73=y` – Semtech SX1272 / SX1273
* `TTN_RADIO_SX1276_77_78_79=y` – Semtech SX1276 / SX1277 / SX1278 / SX1279

### Timer

Define one of the timers (unless you use timers for other purpose as well, the first choice will do):

* `TTN_TIMER_0_GROUP_0=y` – Timer 0 of group 0"
* `TTN_TIMER_1_GROUP_0=y` – Timer 1 of group 0"
* `TTN_TIMER_0_GROUP_1=y` – Timer 0 of group 1"
* `TTN_TIMER_1_GROUP_1=y` – Timer 1 of group 1"

### SPI frequency

Define the SPI frequency. 10000000 (10 MHz) is a reasonable value.

`TTN_SPI_FREQ=10000000`


### Background task priority

Set the priority of the task running in the background and communicating with
the LoRaWAN radio chip. It needs a high priority as the timing is crucial.
Higher numbers indicate higher priority. Recommended value: 10.

`TTN_BG_TASK_PRIO=10`


### AT commands

It is possible to use [AT commands](https://github.com/manuelbl/ttn-esp32/wiki/AT-Commands) via a serial interface to provision the module, i.e. to set the TTN keys for the particular module. It has to be configured if this should be used and on which UART interface.

If the AT commands should be disable, configure:

* `CONFIG_TTN_PROVISION_UART_NONE=y`

If the AT commands should be enabled on the default UART, configure all of the below values. The UART will not be configure and therefore allow sharing with the console.

* `CONFIG_TTN_PROVISION_UART_DEFAULT=y`
* `CONFIG_TTN_PROVISION_UART_NUM=0`

If the AT commands should be enabled with custom settings, configure all of the below values:

* `CONFIG_TTN_PROVISION_UART_CUSTOM=y`
* `CONFIG_TTN_PROVISION_UART_CONFIG=y`
* `CONFIG_TTN_PROVISION_UART_NUM=0` (0 for UART0, 1 for UART1)
* `CONFIG_TTN_PROVISION_UART_BAUDRATE=115200` (UART baud rate, between 1200 and 4000000)
* `CONFIG_TTN_PROVISION_UART_TX_GPIO=1` (GPIO number for UART TX)
* `CONFIG_TTN_PROVISION_UART_RX_GPIO=3` (GPIO number for UART RX)


# 4. Create the main program

Create a file called `main.cpp` in the folder `src` and copy the code from an example, e.g. the [main.cpp](https://github.com/manuelbl/ttn-esp32/blob/master/examples/hello_world/main/main.cpp) of the *hello world* example.

In the code, check the pin configuration around line 30. Many pin configurations can be found on the [Boards and Pins](https://github.com/manuelbl/ttn-esp32/wiki/Boards-and-Pins) page.

Additionally, configure the device keys (around line 20). The comments mention where in the TTN console the values can be copied from.


# 5. Additional configuration

If your board has a crystal (XTAL) frequency of 26 MHz instead of the more typical 40 MHz, then you need to make the following changes. The crystal frequency is usually only relevant if the ESP32 chip is soldered directly onto the board (instead of as a module in a metallic cage). It is printed on top of the crystal. The crystal is one of the bigger electronic components, has a metallic surface and is close to the ESP32 chip.

In `src/sdkconfig.h`:

Change:

    #define CONFIG_ESP32_XTAL_FREQ_40 1
    #define CONFIG_ESP32_XTAL_FREQ 40

to:

    #define CONFIG_ESP32_XTAL_FREQ_26 1
    #define CONFIG_ESP32_XTAL_FREQ 26

The two affected lines are not necessarily close together in the file.


# 6. Compile and run

Compile and run you program by clicking on the *arrow* button in the status bar of PlatformIO.


# 7. Sample platform.ini file

As an example here's a working *platform.ini* file (for Europe / macOS):

    [env:esp32dev]
    platform = espressif32
    board = esp32dev
    framework = espidf
    lib_deps =
        https://github.com/manuelbl/ttn-esp32.git
    build_flags =
        -D CONFIG_TTN_LORA_FREQ_EU_868=y
        -D CONFIG_TTN_RADIO_SX1276_77_78_79=y
        -D CONFIG_TTN_PROVISION_UART_DEFAULT=y
        -D CONFIG_TTN_PROVISION_UART_NUM=0
        -D CONFIG_TTN_TIMER_1_GROUP_0=y
        -D CONFIG_TTN_SPI_FREQ=10000000
        -D CONFIG_TTN_BG_TASK_PRIO=10
    upload_port = /dev/cu.usb*
    monitor_speed = 115200
