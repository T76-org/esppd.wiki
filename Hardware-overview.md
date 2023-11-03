The ESPPD is powered by an [ESP32-S3-WROOM-1](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) N8 computer-on-chip module. The module features a dual-core 240 MHz Tensilica LX7 CPU, 8MB of SPI flash, and 384 KB of SRAM. The module also features 2.4 GHz Wi-Fi (802.11n) and Bluetooth 5.0.

If you purchased your ESPPD from our Tindie store, it comes with genuine Espressif parts sourced from a reputable distributor.

The ESP32 can be programmed using your tooling of choice, including the [Arduino IDE](Arduino-IDE-Quickstart) and [PlatformIO](PlatformIO-Quickstart) plugin for VSCode. It's fully compatible with Arduino or esp-idf and behaves just like a normal ESP32.

The vast majority of the ESP32's pins are exposed on the board, with these exceptions:

- GPIO 0 is connected directly to the PROGRAM button on the board
- GPIO 19 and 20 are used for the USB interface and are connected directly to the DATA USB-C connector

## USB-PD controller

The USB-PD negotiations are handled through a dedicated [CH224K](https://www.laskakit.cz/user/related_files/ch224ds1.pdf) controller. This chip takes care of communicating with USB-PD-compatible power supplies and detecting whether the voltage provided by the power supply matches the requested voltage.

## Power

The ESP32 is powered by a buck converter that takes the voltage provided by the USB-PD supply and converts it to 3.3V. The buck converter is rated for about 1A, which gives you plenty of headroom for any other peripherals you may want to add to your project. The buck converter is designed to withstand any voltage from 5V to 20V without overheating or sustaining damage.

