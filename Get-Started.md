The following guide assumes no particular IDE. It can be used with just a text editor and a terminal. If you are using [PlatformIO](https://platformio.org/) for IoT development, then see the separate guide [Using PlatformIO](https://github.com/manuelbl/ttn-esp32/wiki/Using-PlatformIO).

## Install the development environment

Install the ESP-IDF framework and toolchain if you haven't done so yet. See [ESP-IDF Programming Guide – Get Started](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/index.html)



## Create a new project

Download and unzip _ttn-esp32_ from https://github.com/manuelbl/ttn-esp32/archive/master.zip

Copy the folder _examples/hello_world_ to a new location. _hello_world_ will be your first TTN project.

Create a folder _components_ within _hello_world_ and copy the entire _ttn-esp32_ folder into your _hello_world/components_ folder. (This might seem a bit strange as the _hello_world_ example is also part of the copied _ttn_esp32_ folder, and now there is an inner _hello_world_ somewhere within the outer _hello_world_. The inner one is just a template for new project and not directly used. See [Component Setup](Component-Setup) for alternative setups.)

Your directories should now look like this:

```
hello_world/
+- CMakeLists.txt
+- components/
|  +- ttn-esp32
|     +- ...
+- main/
|   - CMakeLists.txt
|   - component.mk
|   - main.cpp
+- Makefile     
```

In _CMakeLists.txt_ (in _hello_world_ folder, not sub folder), comment the following line:

```
#list(APPEND EXTRA_COMPONENT_DIRS "../..")
```

The line is not needed as the _ttn-esp32_ component is in the local _components_ folder.


## Configure the frequency plan (region)

The region and frequency plan must be configured according to your country and device. Currently, EU868, US915, AU915, AS923, AS923_JP, KR920 and IN866 are supported.

From the _hello_world_ directory, run:

```
idf.py menuconfig
```

In the menu, select `Component config --->` and then select `The Things Network --->` (at the very bottom). Now select `TTN LoRa frequency / region (LoRa disabled) --->` and choose the correct frequency plan. Then select `Exit` several times and confirm that the new configuration should be saved.



## Register your device with TTN

In the [TTN console](https://console.thethingsnetwork.org/) go to your application (or create one if needed), select the *Devices* tab and click *register device*:

![Register new device](images/register_device.png)

Enter a *device ID*. Then click on the *switch* icon next below *Device EUI*. It will turn into a pencil and the field will indicate that the EUI will be generated automatically. Now click *Register*.

The device will be registered and the overiew page will be displayed:

![Copy device EUI](images/copy_dev_eui.png)

Click on the *copy* icon at the end of the *Device EUI* line to copy the device EUI. Then paste it into `main.cpp` to replace the question marks in the below line:

```cpp
const char *devEui = "????????????????";
```

becomes

```cpp
const char *devEui = "0045B545895098C2";
```

*Please copy your own values and not the example values above.*

Go to the bottom of the page:

![Copy app EUI and key](images/copy_app_eui_key.png)

Copy the two lines of codes and paste them into the source code so it replaces the remaining two lines with question marks:

```cpp
const char *appEui = "????????????????";
const char *appKey = "????????????????????????????????";
```

becomes

```cpp
const char *appEui = "70B3D57ED0010D00";
const char *appKey = "497857FF653E51130E2B24397E0B3E6A";
```

*Please copy your own values and not the example values above.*



## Configure the pins

Go to `main.cpp` and change the pin numbers where needed:

```cpp
// Pins and other resources
#define TTN_SPI_HOST      HSPI_HOST
#define TTN_SPI_DMA_CHAN  1
#define TTN_PIN_SPI_SCLK  5
#define TTN_PIN_SPI_MOSI  27
#define TTN_PIN_SPI_MISO  19
#define TTN_PIN_NSS       18
#define TTN_PIN_RXTX      TTN_NOT_CONNECTED
#define TTN_PIN_RST       14
#define TTN_PIN_DIO0      26
#define TTN_PIN_DIO1      33
```

See [Boards and Pins](Boards-and-Pins) for the pin configuration of popular boards.



## Build and flash the app

Connect your device to the USB port and run:

```
idf.py -p /dev/cu.usbserial build flash monitor
```

Instead of _/dev/cu.usbserial_, insert your serial port (on Windows it will look like _COM3_).

The app should be built, uploaded to your device and the app's output should be shown in your terminal window:

```
me@MacBook hello_world % idf.py build                                   
Checking Python dependencies...
Python requirements from /Users/me/Documents/ESP32/esp-idf/requirements.txt are satisfied.
Executing action: all (aliases: build)
Running ninja in directory /Users/me/Documents/hello_world/build
Executing "ninja all"...
[231/848] Building C object esp-idf/mqtt/CMakeFiles/__idf_mqtt.dir/esp-mqtt/lib/mqtt_msg.c.obj
[848/848] Generating binary image from built executable
esptool.py v2.8
Generated /Users/me/Documents/hello_world/build/hello_world.bin
Executing action: flash
Running esptool.py in directory /Users/me/Documents/hello_world/build
Executing "/Users/me/.espressif/python_env/idf4.0_py2.7_env/bin/python /Users/me/Documents/ESP32/esp-idf/components/esptool_py/esptool/esptool.py -p /dev/cu.usbserial-14440 -b 460800 --before default_reset --after hard_reset write_flash @flash_project_args"...
esptool.py -p /dev/cu.usbserial-14440 -b 460800 --before default_reset --after hard_reset write_flash --flash_mode dio --flash_freq 40m --flash_size 4MB 0x8000 partition_table/partition-table.bin 0x1000 bootloader/bootloader.bin 0x10000 hello_world.bin
esptool.py v2.8
Serial port /dev/cu.usbserial-14440
Connecting........__
Detecting chip type... ESP32

...

Leaving...
Hard resetting via RTS pin...
Executing action: monitor
Running idf_monitor in directory /Users/me/Documents/hello_world
Executing "/Users/me/.espressif/python_env/idf4.0_py2.7_env/bin/python /Users/me/Documents/ESP32/esp-idf/tools/idf_monitor.py -p /dev/cu.usbserial-14440 -b 115200 /Users/me/Documents/hello_world/build/hello_world.elf -m '/Users/me/.espressif/python_env/idf4.0_py2.7_env/bin/python' '/Users/me/Documents/ESP32/esp-idf/tools/idf.py' '-p' '/dev/cu.usbserial-14440'"...
--- idf_monitor on /dev/cu.usbserial-14440 115200 ---
--- Quit: Ctrl+] | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
ets Jun  8 2016 00:22:57

rst:0x1 (POWERON_RESET),boot:0x13 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00

...

I (231) cpu_start: Starting app cpu, entry point is 0x400811ec
0x400811ec: call_start_cpu1 at /Users/me/Documents/ESP32/esp-idf/components/esp32/cpu_start.c:271

I (0) cpu_start: App cpu up.
I (242) heap_init: Initializing. RAM available for dynamic allocation:
I (249) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (255) heap_init: At 3FFB3770 len 0002C890 (178 KiB): DRAM
I (261) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (267) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (274) heap_init: At 4008B878 len 00014788 (81 KiB): IRAM
I (280) cpu_start: Pro cpu start user code
I (298) spi_flash: detected chip: generic
I (299) spi_flash: flash io: dio
I (299) cpu_start: Starting scheduler on PRO CPU.
I (0) cpu_start: Starting scheduler on APP CPU.
I (342) ttn_hal: IO initialized
I (342) ttn_hal: SPI initialized
I (342) ttn_hal: Timer initialized
Joining...
I (372) ttn: event EV_JOINING
I (3932) ttn: event EV_TXSTART
I (8962) ttn: event EV_RXSTART
I (9072) spi_master: Allocate RX buffer for DMA
I (9072) ttn: event EV_JOINED
Joined.
Sending message...
I (9072) ttn: event EV_TXSTART
I (10122) ttn: event EV_RXSTART
I (11112) ttn: event EV_RXSTART
I (11172) ttn: event EV_TXCOMPLETE
Message sent.
```

## Check the received message in the TTN console

Go to the [TTN console](https://console.thethingsnetwork.org/), click _Applications_, select your application, and finally select the _Data_ tab. After at most 30 seconds, the first message should appear and further messages should arrive about twice a minute:

![Received messages](images/recv_messages.png)

The payload should read: `48 65 6C 6C 6F 2C 20 77 6F 72 6C 64`, which are the hexadecimal ASCII codes for `Hello, world`.
