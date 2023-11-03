If you have any questions, comments, or suggestions, please [open an issue](https://github.com/T76-org/esppd/issues?q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc) on GitHub.

> [!NOTE]
> For privacy reasons, please do not use Github for customer support issues (e.g.: shipping, returns, and so forth). Instead, please [contact us](hello@t76.org) directly and we will be happy to help.

Here are some common problems and potential solutions:

## The board does not power on

- **When in doubt, remember the first commandment of troubleshooting: *Thou shalt check thy voltages.* Use a multimeter to check that the voltage at VBUS is what you expect it to be, and that the 3V3 pin is at 3.3V.**
- Make sure that you have connected the ESPPD to a device that is capable of supplying power. The board can work with both PD-compatible and traditional USB power supplies (although you will only be able to request voltages other than 5V from a PD-compliant supply).
- Ensure that your power supply is connected to the board's `POWER` connector—that's the connector on the right side of the board. The ESPPD will not work without a dedicated power connector, even if the data cable is connected to a USB port that can supply power.
- Ensure that your power supply is capable of providing the amount of power your circuit needs to run, and that you have selected a voltage that is compatible with your circuit. See [Interfacing with USB-PD devices](Interfacing-with-USB-PD-devices) for more information.
- If you have chosen a voltage other than 5V, make sure that the power supply is capable of supplying it, and that it does not fall back to turning itself off as a safety mechanism (this would be against the USB protocol, but you never know!).

## Unable to upload code

- Make sure that your data cable is connected to the DATA USB-C connector—that's the connector on the left side of the board. 
- Ensure that your data cable is capable of transferring data. Some USB-C cables are power-only and do not have the necessary wires to transfer data.
- Ensure that your ESPPD shows up as a serial communication port in your operating system's device manager. We have tested the board on Windows 11 and macOS Ventura, but it should work on any operating system that supports USB-C PD and USB 2.0, although older operating systems may require a driver.
- Make sure that you have selected the correct board in the Arduino IDE's settings, or, if you are using PlatformIO, make sure that you have selected the correct `upload_port` in your `platformio.ini` file.
- The ESP32 may have crashed and become unresponsive. Try pressing and letting go the RESET button, or disonnect the board from power and reconnect it.
- **You can force the board in bootloader mode by pressing and letting go of RESET while holding the PRGM button.** This will help if you have somehow disabled the USB DFU bootloader.

## Unable to use USB serial

- Ensure that your data cable is connected to the DATA USB-C connector—that's the connector on the left side of the board. Once again, as a reminder, you need *both* a power cable and a data connection to use the ESPPD.
- Make sure that you have enabled the USB CDC interface. See [Serial communications over USB](Serial-communications-over-USB) for more information.
- Ensure that you have initialized the Serial interface with `Serial.begin(baudrate)`
- Make sure that the baud rate you're using in your code is the same as the one you're using in your serial monitor.

## Unable to request a specific voltage

- Make sure that the USB-C power supply you have connected to the board is compatible with USB-PD. Some USB-C power supplies are not compatible with USB-PD and will not work.
- Make sure that you have configured the jumpers on the board correctly. See [Interfacing with USB-PD devices](Interfacing-with-USB-PD-devices) for more information.
- It usually takes a little time for the power supply to negotiate the requested voltage and for the new voltage to settle. If you have configured the board to request a specific voltage, wait a few milliseconds (300 or so is a good starting point) before checking the power-good signal.
- Not all USB-C power supplies are capable of supplying all voltages. Make sure that the power supply you are using is capable of supplying the voltage you are requesting. As a general rule of thumb, if a power supply works with some voltages but not others and you have checked your jumpers and code, you're probably experiencing this kind of problem. Check the power supply's datasheet to see which voltages it supports, or try a different power supply to rule out any other kind of problem.

