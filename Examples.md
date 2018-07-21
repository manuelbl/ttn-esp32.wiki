# hello_world

`hello_world` is a simple example app that sends the message "Hello, world" every 30 seconds.

It can be found in GitHub at https://github.com/manuelbl/ttn-esp32/tree/master/examples/hello_world. The relevant code is in [`main.cpp`](https://github.com/manuelbl/ttn-esp32/blob/master/examples/hello_world/main/main.cpp).

## Notable code

The start of the code is standard and mainly about configuring the device. There are pin configurations:

```cpp
// Pins and other resources
#define TTN_SPI_HOST      HSPI_HOST
#define TTN_SPI_DMA_CHAN  1
#define TTN_PIN_SPI_SCLK  5
...
#define TTN_PIN_DIO1      33
```

`app_main()` starts with the initialization of all resources that are possibly shared between the TTN code and other parts of the app: GPIO ISR handler service, NVS and SPI bus:

```cpp
esp_err_t err;
// Initialize the GPIO ISR handler service
err = gpio_install_isr_service(ESP_INTR_FLAG_IRAM);
ESP_ERROR_CHECK(err);

// Initialize the NVS (non-volatile storage) for saving and restoring the keys
err = nvs_flash_init();
ESP_ERROR_CHECK(err);

// Initialize SPI bus
spi_bus_config_t spi_bus_config;
spi_bus_config.miso_io_num = TTN_PIN_SPI_MISO;
spi_bus_config.mosi_io_num = TTN_PIN_SPI_MOSI;
spi_bus_config.sclk_io_num = TTN_PIN_SPI_SCLK;
spi_bus_config.quadwp_io_num = -1;
spi_bus_config.quadhd_io_num = -1;
spi_bus_config.max_transfer_sz = 0;
err = spi_bus_initialize(TTN_SPI_HOST, &spi_bus_config, TTN_SPI_DMA_CHAN);
ESP_ERROR_CHECK(err);
```

Then the pins of the TTN device are configured (using the defines at the top of the file):

```cpp
// Configure the SX127x pins
ttn.configurePins(TTN_SPI_HOST, TTN_PIN_NSS, TTN_PIN_RXTX, TTN_PIN_RST, TTN_PIN_DIO0, TTN_PIN_DIO1);
```

After provisioning the keys and joining the network, a separate task is started to send messages:

```cpp
xTaskCreate(sendMessages, "send_messages", 1024 * 4, (void* )0, 3, NULL);
```

The task sends a messages, waits 30 seconds and repeats forever.



# send_recv

`send_recv` builds upon `hello_world` and additionally receives and prints messages. Messages are received in a short window after a message has been sent.

The example can be found in GitHub at https://github.com/manuelbl/ttn-esp32/tree/master/examples/send_recv. The relevant code is in [`main.cpp`](https://github.com/manuelbl/ttn-esp32/blob/master/examples/send_recv/main/main.cpp).

## Notable code

In addition to the `hello_world` code, a callback function for received messages is implemented:

```cpp
void messageReceived(const uint8_t* message, size_t length, port_t port)
{
    printf("Message of %d bytes received on port %d:", length, port);
    for (int i = 0; i < length; i++)
        printf(" %02x", message[i]);
    printf("\n");
}
```

The callback function is installed in `app_main()`:

```cpp
ttn.onMessage(messageReceived);
```
