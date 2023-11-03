ESPPD provides two distinct mechanisms for interfacing with a USB-PD power supply: You can either hardcode a voltage request by shorting a set of on-board jumpers, or you can dynamically request a voltage at runtime from software. The former is simpler and leaves four additional pins available for I/O, but the latter is more flexible, since you can request different voltages based on specific conditions.

> [!WARNING]
> The PD voltage is available on the board at the `VBUS` pins. Please be careful when connecting anything to these pins, as they are directly connected to the power supply and can supply up to 20V at 3A!

> [!NOTE]
> The USBPD powers its internal circuitry using a step-down buck converter designed to withstand any voltage from 5V to 20V without overheating or damage. However, make sure you do not connect any of the ESP32 pins to VBUS, as this *will* damage the board!

## Hardcoded voltage requests

The bottom (unpopulated) side of the board contains a set of jumpers that can be used to hardcode a voltage request without the need to write any specialized code. This is the simplest way to request a voltage, but it does not allow you to change the voltage at runtime—your selection is fixed (at least unless you physically rewire the jumpers in a different configuration).

[[img/jumpers.png]]

There are four jumpers available: CFG1, CFG2, CFG3, and PG. The first three jumpers are used to select the voltage:

| CFG1             | CFG2             | CFG3             | Requested voltage|
| --- | --- | --- | --- |
| High             | Low              | Low              | 5V               |
| Low              | Low              | Low              | 9V               |
| Low              | Low              | High             | 12V              |
| Low              | High             | High             | 15V              |
| Low              | High             | Low              | 20V              |

> [!NOTE]
> This table is also printed on the bottom of the board for your convenience.

If you leave all the jumpers unconnected, the board will request 5V by default (that is, CFG1 will be pulled high, whiel CFG2 and CFG3 will be pulled low). If you wish to request a different voltage, you can short the appropriate jumpers as shown in the table above. For example, if you wish to request 9V, you can short CFG1 to low and leave CFG2 and CFG3 unconnected (which will automatically pull them low), and so forth.

## Dynamic voltage requests

If you wish to be able to request different voltages at runtime, you can connect the CFGx lines to three GPIO pins of the ESP32 by shorting the jumpers accordingly. The following table shows the GPIO pins that correspond to each jumper:

| Jumper | GPIO |
| --- | --- |
| CFG1 | GPIO 36 |
| CFG2 | GPIO 35 |
| CFG3 | GPIO 45 |

Writing code to manipulate these pins is fairly simple, but you can also take advantage of a custom library provided in this Github repo, which provides an easy-to-use interface to the CH224K PD controller, and can be used to request a voltage dynamically, in addition to sampling the Power Good pin. The library can be found in the `/software/Platformio/lib/CH224K` directory of this repository. You can copy this directory to the `lib` directory of your PlatformIO project, and then use the library in your code as follows:

```cpp
#include <ch224k.h>

CH224KController CH224K; // Create a CH224KController object
CH224K.begin(); // Initialize the object
CH224K.setVoltageSetPoint(V12); // Request 12V
delay(300); // Allow some time for the voltage to settle
Serial.println(CH224K.powerGood() ? "power good!" : "power bad!");
```

For more information, refer to the full example in the `/software/platformio/example` directory of this repository.

## Using the Power Good signal

You should not assume that the power supply will always be able to satisfy a request for a specific voltage. For example, if you request 20V, but the power supply is only capable of providing 15V, it may provide 15V instead, and so forth.

Luckily, the CH224K PD controller used by the ESPPD board provides a Power Good signal that can be used to determine whether the requested voltage has actually been supplied. This signal is available on the PG jumper, which is unconnected by default. If you wish to use this signal, you can short the jumper to GPIO 37 and sample it from your code.

Note that this signal is open-collector, and that means that it can only pull down an existing high signal. In other words, if you short the PG jumper to GPIO 37, you must configure the pin as an input, and you must enable the internal pull-up resistor. You can then read the pin to determine whether the power supply is providing the requested voltage:

```cpp
pinMode(37, INPUT_PULLUP); // Configure GPIO 37 as an input with a pull-up resistor
Serial.println(digitalRead(37) == HIGH ? "power bad!" : "power good!"); // Note that the power is good when the signal is low!
```

If you use the CH224K library, you can use the `powerGood()` method to read the power-good signal, and all the configuration is handled automatically for you.

