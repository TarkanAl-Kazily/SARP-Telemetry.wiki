Here is the schematic for the MicroModem device for communication between the Arduino and the radio:
[Schematic](https://github.com/markqvist/MicroModem/blob/master/Design/Schematic.pdf)  

[PTT Schematic](http://www.qsl.net/g4hbt/ptt.htm)  

[Baofeng Input/Output Pinout](http://i.stack.imgur.com/XZddX.jpg)  

Important: The Line_Level_Out is the raw peak to peak voltage of the input. This can be pretty high, since we don't have any resistance limiting it. Since we are effectively trying to send a microphone signal into the radio, we want to use Mic_Level_Out which has the resistors to reduce the voltage level - which is important since microphones produce a much lower voltage during normal use, since it's taking input from sound waves.  

To use the modem, we need to have a serial connection with the sending Arduino, to send and receive data. If we send data on the common APRS frequencies, the data will appear on numerous tracking websites, such as [aprs.fi](http://aprs.fi).  

For use on the rocket, we can have one Arduino collect data, and form a string of numbers that it sends over a serial connection to the second Arduino. The second Arduino has the custom firmware to send the data over the radio to the ground station. Project showing this here: [ArduinoTracker-MicroAPRS](https://github.com/stanleyseow/ArduinoTracker-MicroAPRS).

Ground Station: [Signal link](http://www.tigertronics.com/slusbmain.htm) - uses soundcard on the computer [Store Page](http://shop.tigertronics.com/SignaLink-Accessories_c3.htm)  
Signalink USB - Soundcard
APRS Software
- Xaster (Linux)
- AGW Packet Engine (Win)
- UZ7HO Soundmodem (Win)
- Direwolf (Linux)
- [APRS IS32](http://aprsisce.wikidot.com) (Tracker - Win)  

Maybe get software from one of these links? [http://www.aprs2.net/links.htm](http://www.aprs2.net/links.htm)