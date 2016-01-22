Here is the schematic for the MicroModem device for communication between the Arduino and the radio:
[Schematic](https://github.com/markqvist/MicroModem/blob/master/Design/Schematic.pdf)  

To use the modem, we need to have a serial connection with the sending Arduino, to send and receive data. If we send data on the common APRS frequencies, the data will appear on numerous tracking websites, such as [aprs.fi](http://aprs.fi).  

For use on the rocket, we can have one Arduino collect data, and form a string of numbers that it sends over a serial connection to the second Arduino. The second Arduino has the custom firmware to send the data over the radio to the ground station. Project showing this here: [ArduinoTracker-MicroAPRS](https://github.com/stanleyseow/ArduinoTracker-MicroAPRS).