The Arduino library is a thin wrapper on top of the [Serial][1] library on the Arduino language. The API is given below.

In the actual program, the [Adafruit_MAX31865][2] is used to obtain values from the sensor and this value is sent out every second.

## Pi2Ard
### connect()
* Arguments: `const int &baudRate`

Calls `Serial.begin(baudRate)`

### disconnect()
  Calls `Serial.end()`

### send()
* Arguments: `const char *data`

Calls `Serial.println(data)`

[1]: https://www.arduino.cc/reference/en/language/functions/communication/serial/
[2]: https://learn.adafruit.com/adafruit-max31865-rtd-pt100-amplifier/arduino-code