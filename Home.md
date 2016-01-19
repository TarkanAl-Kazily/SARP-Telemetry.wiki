## Welcome to the SARP-Telemetry wiki!  

SARP's goal in 2016 is to launch a rocket to 25,000 feet with a functioning payload. This repository is focusing on one aspect of that payload, specifically, the ability for that payload to transmit data back to the ground station while in flight. This requires telemetry capabilities from 5 to 10 miles from the ground station.  

The payload will be using an Arduino micro-controller to collect data during flight, as well as for sending out transmissions. Prior to having amateur radio certification, we attempted using the low power (20 milliwatts) LoRa module to transmit data, which was successful for short distances less than 1 mile. That repository is here: [LoRa Repository](https://github.com/TarkanAl-Kazily/LoRa).  

### Current Plan

Amateur radio certification, even with the lowest Technician class, enables us to use much more powerful technology, and a greater range of wavelengths. Using a [handheld radio](Radio) designed for amateur use, we can achieve greater range than with the LoRa modules. To enable communication between the radio and the Arduino, a custom circuit called a modem is required. MicroModem is a well documented project that includes schematics to build the modem, and can work with the Automatic Packet Reporting System protocol that is commonly used by amateur radio users. Here is the [MicroAPRS repository](https://github.com/markqvist/MicroAPRS).  