## Goal: send back flight data from our payload
### (Design Overview)  
Requirements:  
- Communication range - between 5 to 10 miles
- Small - fits within the nosecone, with our payload
- Must be reliable and usable data
- Design must connect and communicate with our payload  

**To accomplish this, we will use Ham Radio Licensed Frequencies that require a person with a Technician license**  

MicroModem is 3cm x 5cm and takes information from a Serial connection with an Arduino to send over radio, connected through the headset inputs on a handheld radio.  

[The MicroModem Board](http://unsigned.io/wp-content/uploads/2014/12/BoardOverview.pdf)  

An inexpensive ($14) and small (1" x 2" x 4.5" approximate size, 5oz weight) radio is the Baofeng BF-888s handheld radio which achieved at least 8 miles in communication to and from the Columbia Tower Repeater from Bainbridge Island. The BF-888s cannot operate on standard APRS frequencies, but that is not necessary for our project (to achieve this functionality, we can retransmit from our ground station on a standard APRS frequency).BF-888s needs battery life testing to determine if it's battery life is enough.  

## BF-888s Analysis and Test Results Summary  
- At least 8 miles range line of sight
- Operates on 400 - 470 MHz frequency
- Dimensions (not counting antenna) 4.53"  x  2.36"  x  1.30"
- Weight 5.3oz   

### Reasoning for transmitting telemetry data using this radio:
- At higher frequencies, there is more 'space' for transmissions. So we will be more able to find a clear frequency in the 400 - 470 MHz range than in the 130 - 150 Mhz range.
- This radio is very inexpensive and small
- This radio works with the MicroModem to send data in the easily decodable APRS format
- By not transmitting our main telemetry data on the APRS frequency (144.39 MHz) we do not run the risk of interference from other signals
- A smaller antenna is more effective at UHF (400 MHz) than VHF (144 MHz)  

## MicroModem Analysis and Test Results Summary  
- Communicates with Arduino over Serial connection, and operates transmission properly with a handheld radio
- Price $65 - $100 depending on shipping option
- Sends APRS format messages
- Board size is 1.15" x 1.9"
- Requires 5v power source at 51mA idle power consumption  

## Upcoming Testing -- A.K.A. Setting up a ground station!
The MicroModem has been tested in conjunction with another Baofeng radio (different model, but still uses the same headset pinout) to send short range messages in APRS format. Long range testing will need a developed ground station listening on the selected transmitted frequency with:
- Antenna with high enough gain and optimization for the frequency and power of transmission, as well as the spin and speed of the rocket which will affect the signal.  
- A radio to demodulate the signal  
- A second modem - I've been recommended things like the the [Signal Link USB](http://www.tigertronics.com/slusbmain.htm) to decode the received unmodulated signal from the radio and send it to the computer.
- Software to display the packet data received and interpreted by the Signal Link. Something like [AGW Packet Engine](http://www.soundcardpacket.org/default.aspx)  

In addition, some additional testing will need to be done in regards to the BF-888s that will go on the rocket:
- Optimal frequency for transmission through the nosecone. If this frequency isn't in the UHF range, then a different handheld radio will be necessary.
- Battery life - it will be necessary to make sure that the battery in the BF-888s can transmit for 4 hours.
- Antenna size - investigating in a higher gain antenna compatible with the BF-888s or a similar size radio will make building the ground station easier.
- **Electronic Interference - we will need to ensure that the electronic components in the nosecone are shielded from radio frequency interference, as that causes noise and destroys data and the electronic components. This is particularly important concerning the Cosmic Ray Detector, since we do not want to create false positives by transmitting.**  

##[Contingency Plans](Contingency Plans)