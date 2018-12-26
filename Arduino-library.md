# Arduino library

The Arduino library is a thin wrapper on top of the [Serial][1] library on the Arduino language.

In the actual program, the [Adafruit_MAX31865][2] is used to obtain values from the sensor and this value is sent out every second.

[1]: https://www.arduino.cc/reference/en/language/functions/communication/serial/
[2]: https://learn.adafruit.com/adafruit-max31865-rtd-pt100-amplifier/arduino-code