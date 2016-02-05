## Possible cases regarding transmission (from best to worse)
1. The rocket transmits data and we receive 'perfect' data - exact position, altitude, measurements - the entire flight and after touchdown.
2. The rocket transmits data but we don't receive 'perfect' data, just random garbage from the rocket the entire flight and after touchdown.
3. The rocket is transmitting 'perfect'/'garbage' data, but we lose signal during flight.
4. The rocket is transmitting 'perfect'/'garbage' data, but stops transmitting during flight.
5. The rocket doesn't transmit any data from pre-launch through the entire flight.  

Case 1 is the optimal case, in which our main telemetry system works perfectly. In case 5, the telemetry system wasn't working pre-launch, and would be able to be debugged before ignition. In cases 2-4 however, something goes wrong in flight, where we can't manually debug the transmitter. To increase the likelihood of recovery of the rocket, a second transmission system in the nosecone allows for additional redundancy in transmission.

## Contingency Plan for Cases 2-4 - getting garbage or no data from the rocket  
In this case, we don't have accurate location data, but we are receiving a signal from the rocket. Likely causes for this outcome is a poor connection between the Arduino and the MicroModem, a poor connection between the MicroModem and the radio, or a fault in our ground station (which is fixable pre-launch). To resolve this issue (and the later ones), having a second GPS+Transmitter dedicated solely to transmitting GPS location provides location information redundancy.  

[BigRedBee](http://www.bigredbee.com/index.htm) has a number of different GPS APRS transmitters that we can purchase for prices between $100 to $500 (or more). They include a GPS and a transmitter, all self contained, and can be programmed for a specific frequency and call sign based on our needs. They are powered via a Lithium Ion battery (based on the model - between 3V and 9V), and thus can be on a separate, secure power system. They transmit using APRS protocol, and can be picked up on the APRS tracking system, allowing our rocket to show up on websites like [aprs.fi](aprs.fi) for ease of tracking.  

## Contingency Plan for Case 5 - telemetry pre-launch tests come up negative
In this case, the rocket is still on the ground, and so we would want to test the ground station for receiving other communications, and then test connections in the nosecone with the radio and the electronics. A checklist for tests and expected vs possible results and possible fixes will be worked on in the future.