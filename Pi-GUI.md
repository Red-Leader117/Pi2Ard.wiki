The GUI frontend of the Pi2Ard library is based on [Kivy][1]. Be warned, I had problems installing Kivy on Raspberry Pi using the [given instructions][2]. I _think_ I got it in the end by installing it via `pip` and then adding the missing dependencies via either `pip` or `apt-get`.

The GUI is split into two parts (found in [_Pi-lib/gui/main.py_][3]): the Widget (Pi2ArdWidget) and the App (Pi2ArdApp). The Widget mainly handles the visual elements, while the App handles the backend (including the serial connection). They do have links between each other because occasionally one needs the manipulate the other.

The data receive callback is designed to (with some slight modification) to handle multiple channels of data, which comes as comma-separated values, so sending extra channels of data is fairly trivial (simply add more values to the string sent by the Arduino).

The data is both displayed on the graph and is logged to a CSV file that can easily be opened in a spreadsheet program.

[1]: https://kivy.org/
[2]: https://kivy.org/doc/stable/installation/installation-rpi.html
[3]: https://github.com/Red-Leader117/Pi2Ard/blob/master/Pi-lib/gui/main.py