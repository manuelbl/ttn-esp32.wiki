The following guide assumes no particular IDE. It can be used with just a text editor and a terminal. If you are using [PlatformIO](https://platformio.org/) for IoT development, then see the separate guide [Using PlatformIO](https://github.com/manuelbl/ttn-esp32/wiki/Using-PlatformIO).

## Install the development environment

Install the ESP-IDF framework and toolchain if you haven't done so yet. See [ESP-IDF Programming Guide – Get Started](https://esp-idf.readthedocs.io/en/latest/get-started/)



## Create a new project

Download and unzip _ttn-esp32_ from https://github.com/manuelbl/ttn-esp32/archive/master.zip

Copy the folder _examples/hello_world_ to a new location. _hello_world_ will be your first TTN project.

Copy the entire _ttn-esp32_ folder into your _hello_world/components_ folder. (This might seem a bit strange as the _hello_world_ example is also part of the copied _ttn_esp32_ folder, and now there is an inner _hello_world_ somewhere within the outer _hello_world_. The inner one is just a template for new project and not directly used. See [Component Setup](Component-Setup) for alternative setups.)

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



## Configure the frequency plan (region)

The region and frequency plan must be configured according to your country and device. Currently, EU868, US915, AU921, AS923 and IN866 are supported.

From the _hello_world_ directory, run:

```
make menuconfig
```

In the menu, select `Component config --->` and then select `The Things Network --->`. Now select `TTN LoRa frequency / region (none) --->` and choose the correct frequency plan. Then select `Exit` several times and confirm that the new configuration should be saved.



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
make flash monitor
```

The app should be built, copied to your device and the app's output should be shown in your terminal window:

```
MacBook:hello_world user$ make flash monitor
cc  -DCURSES_LOC="<curses.h>" -DKBUILD_NO_NLS -Wno-format-security  -DLOCALE -MD   -c -o mconf.o mconf.c
flex -L -P zconf -o zconf.lex.c zconf.l
bison -t -l -p zconf -o zconf.tab.c zconf.y
sed -E "s/\\x0D$//" zconf.gperf | gperf -t --output-file zconf.hash.c -a -C -E -g -k '1,3,$' -p -t
cc  -DCURSES_LOC="<curses.h>" -DKBUILD_NO_NLS -Wno-format-security  -DLOCALE -MD   -c -o zconf.tab.o zconf.tab.c
lxdialog/check-lxdialog.sh -check cc  -DCURSES_LOC="<curses.h>" -DKBUILD_NO_NLS -Wno-format-security  -DLOCALE -MD -lncurses
cc  -DCURSES_LOC="<curses.h>" -DKBUILD_NO_NLS -Wno-format-security  -DLOCALE -MD   -c -o lxdialog/checklist.o lxdialog/checklist.c
cc  -DCURSES_LOC="<curses.h>" -DKBUILD_NO_NLS -Wno-format-security  -DLOCALE -MD   -c -o lxdialog/util.o lxdialog/util.c

...

AR build/wpa_supplicant/libwpa_supplicant.a
CC build/xtensa-debug-module/eri.o
CC build/xtensa-debug-module/trax.o
AR build/xtensa-debug-module/libxtensa-debug-module.a
LD build/hello_world.elf
esptool.py v2.1
Flashing binaries to serial port /dev/cu.SLAB_USBtoUART (app at offset 0x10000)...
esptool.py v2.1
Connecting........_
Chip is ESP32D0WDQ6 (revision (unknown 0xa))
Uploading stub...
Running stub...
Stub running...
Changing baud rate to 921600
Changed.
Configuring flash size...
Auto-detected Flash size: 4MB
Flash params set to 0x0220
Compressed 19472 bytes to 11458...
Wrote 19472 bytes (11458 compressed) at 0x00001000 in 0.1 seconds (effective 1124.0 kbit/s)...
Hash of data verified.
Compressed 206000 bytes to 108429...
Wrote 206000 bytes (108429 compressed) at 0x00010000 in 2.2 seconds (effective 755.2 kbit/s)...
Hash of data verified.
Compressed 3072 bytes to 82...
Wrote 3072 bytes (82 compressed) at 0x00008000 in 0.0 seconds (effective 3153.2 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting...
MONITOR
--- idf_monitor on /dev/cu.SLAB_USBtoUART 115200 ---
--- Quit: Ctrl+] | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H ---
eduler on�ets Jun  8 2016 00:22:57

rst:0x1 (POWERON_RESET),boot:0x17 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0018,len:4
load:0x3fff001c,len:5612
load:0x40078000,len:0

...

I (231) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (238) heap_init: At 400894A8 len 00016B58 (90 KiB): IRAM
I (244) cpu_start: Pro cpu start user code
I (262) cpu_start: Starting scheduler on PRO CPU.
I (0) cpu_start: Starting scheduler on APP CPU.
I (429) ttn_hal: IO initialized
I (429) ttn_hal: SPI initialized
I (429) ttn_hal: Timer initialized
I (479) ttn: Dev and app EUI and app key saved in NVS storage
Joining...
I (479) ttn: event EV_JOINING
I (13359) ttn: event EV_JOINED
Joined.
Sending message...
I (15449) ttn: event EV_TXCOMPLETE
Message sent.
Sending message...
I (47539) ttn: event EV_TXCOMPLETE
Message sent.
```

## Check the received message in the TTN console

Go to the [TTN console](https://console.thethingsnetwork.org/), click _Applications_, select your application, and finally select the _Data_ tab. After at most 30 seconds, the first message should appear and further messages should arrive about twice a minute:

![Received messages](images/recv_messages.png)

The payload should read: `48 65 6C 6C 6F 2C 20 77 6F 72 6C 64`, which are the hexadecimal ASCII codes for `Hello, world`.
