ESPPD works with the Arduino IDE out of the box; all you need to do is set up your environment so that your sketch uses the appropriate board configuration.

To start, create a new sketch by selecting `New Sketch` from the `File` menu.

Next, make sure that the ESP32 board definitions are installed by going into the Boards Manager and searching for `ESP32`. You should see the `ESP32 by Espressif Systems` board package. Install the latest version.

[[img/arduino/boards.png]]

## Connecting to the board

In order to use the board, you will need to select it as the target for your sketch. You can do this in the board selection dropdown. Note that, by default, the ESPPD will appear as `ESP32S3 CAM LCD` in the board selection dropdown. Don't worry about this—we will fix it in the next step.

[[img/arduino/board_selection.png]]

> [!WARNING]
> Please remember that the ESPPD requires *separate* power and data cables in order to work correctly. If you only connect the data cable, the board will not power on. If you only connect the power cable, the board will not be able to communicate with your computer.

> [!NOTE]
> If you cannot seem to upload your sketch or the board's power LED doesn't come on, double-check that you have connected both cables in the correct location. Accidentally inverting the two cables will not cause damage to the ESPPD, but it will prevent it from working correctly.

## Board definition setup

Before you can upload your sketch, you need to tell the Arduino IDE to use the correct board definition file. From the Tools menu, select Board and then `ESP32S3 Dev Module` from the `esp32` dropdown list. Verify that the following settings are as shown below; this will ensure that the compiler will build a binary of the correct size, and that Serial over USB is enabled:

[[img/arduino/board_setup.png]]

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

[[img/arduino/serial_monitor.png]]

Once your sketch is up and running, you can learn more about [interfacing with USB-PD devices](Interfacing-with-USB-PD-devices).

