While most ESP32 boards use a dedicated UART-USB interface to connect to a computer for programming and debugging, the ESP32-S3 module used in the ESPPD features a built-in USB interface that [can be used for the same purpose](https://docs.espressif.com/projects/esp-idf/en/v4.4.1/esp32s3/api-guides/dfu.html).

This means that you can program the ESPPD directly from the Arduino IDE or PlatformIO like with any other board, but it also means that you can use the USB interface to communicate with your code running on the ESP32-S3, as well as simulate both USB hosts and client devices like keyboard, flash disks, and mice.

## Serial I/O

In order to use the USB interface for serial communications, you need to configure the ESP32-S3 to use the USB interface as a serial port. This is done by enabling the [USB CDC interface](https://espressif-docs.readthedocs-hosted.com/projects/arduino-esp32/en/latest/api/usb_cdc.html) in your code.

While you can do this dynamically at runtime, it's much easier to use the `ARDUINO_USB_CDC_ON_BOOT` build flag to enable the USB CDC interface automatically when the ESP32-S3 boots. You can find out how to do this in the [PlatformIO Quickstart](PlatformIO-Quickstart) and [Arduino IDE Quickstart](Arduino-IDE-Quickstart) guides.

When CDC is automatically enabled, the ESP32-S3 will automatically enumerate as a serial port on your computer when it boots. You can then use the serial port to communicate with your code running on the ESP32-S3 just like you would with any other board:

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  Serial.println("Hello, world!");
  delay(1000);
}
```

> [!NOTE]
> Make sure that you select the same port speed on both the ESP32-S3 and your computer, or you will not be able to communicate with the ESPPD.

## More USB functionality

The USB interface on the ESP32-S3 is not limited to serial communications. You can also use it to implement a USB host or client, or even to implement a custom USB device. You can leard more in [Espressif's USB documentation](https://espressif-docs.readthedocs-hosted.com/projects/arduino-esp32/en/latest/api/usb.html).

