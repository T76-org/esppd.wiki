ESPPD is fully compatible with PlatformIO and works with it out of the box.

In order to get started, you will need to install the PlatformIO IDE extension for VSCode. You can find instructions for doing so [here](https://platformio.org/install/ide?install=vscode).

Once you have installed the extension, you can create a new project by selecting `PlatformIO: PlatformIO Home` from the command palette. This will open the PlatformIO Home screen, where you can select `New Project`.

[[img/platformio/new_project.png]]

You can now select the `Espressif ESP32-S3-DevKitC-1-N8` board from the list of boards. While ESPPD is compatible with both Arduino and Espidf, we're going to choose the former for our test.

Before uploading your program, you will probably also to add `-DARDUINO_USB_CDC_ON_BOOT=1` to your `platformio.ini` file in order to enable Serial over USB. This will allow you to use the `Serial` object in your code:

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
build_flags = 
  -DARDUINO_USB_CDC_ON_BOOT=1
```

## Connecting to the board

If the ESPPD is properly connected to your computer, it will appear as a TTY device; on UNIX and macOS, this will be something like `/dev/tty.usbmodem113301`, while on Windows it will be something like `COM3`. You do not need to worry about this detail, however, as PlatformIO will automatically detect the correct port as long as you don't have multiple serial devices attached to your computer. 

If you do, you can add `upload_port=XXXX` (where `XXXX` is the name of your device) to your `platformio.ini` file to force PlatformIO to use the correct port. In this case, you will probably also want to add `monitor_port=XXXX` to your `platformio.ini` file so that you can use the serial monitor.

{% note %}

**Note:** Please remember that the ESPPD requires *separate* power and data cables in order to work correctly. If you only connect the data cable, the board will not power on. If you only connect the power cable, the board will not be able to communicate with your computer.

If you cannot seem to upload your sketch or the board's power LED doesn't come on, double-check that you have connected both cables in the correct location. Accidentally inverting the two cables will not cause damage to the ESPPD, but it will prevent it from working correctly.

{% endnote %}

## Writing and uploading your sketch

You should now be able to upload your sketch. As a quick example, try this code, which flashes the onboard blue LED and prints a message to the serial console:

```cpp
#define PAUSE_TIME 250
#define LED_PIN 2

void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(115200);  
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(PAUSE_TIME);
  digitalWrite(LED_PIN, LOW);
  delay(PAUSE_TIME);

  Serial.println("Tick at " + String(millis()));
}
```

If you open the serial monitor, you should see the following output:

[[img/platformio/serial_monitor.png]]

Once your sketch is up and running, you can learn more about [interfacing with USB-PD devices](Interfacing-with-USB-PD-devices).

