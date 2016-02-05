## Possible cases regarding transmission (from best to worse)
1. The rocket transmits data and we receive 'perfect' data - exact position, altitude, measurements - the entire flight and after touchdown.
2. The rocket transmits data but we don't receive 'perfect' data, just random garbage from the rocket the entire flight and after touchdown.
3. The rocket is transmitting 'perfect'/'garbage' data, but we lose signal during flight.
4. The rocket is transmitting 'perfect'/'garbage' data, but stops transmitting during flight.
5. The rocket doesn't transmit any data from pre-launch through the entire flight.  

Case 1 is the optimal case, in which our main telemetry system works perfectly. In case 5, the telemetry system wasn't working pre-launch, and would be able to be debugged before ignition. In cases 2-4 however, something goes wrong in flight, where we can't manually debug the transmitter. To increase the likelihood of recovery of the rocket, a second transmission system in the nosecone allows for additional redundancy in transmission.

## Contingency Plan for #2 - getting garbage data from the rocket  
In this case, we don't have accurate location data, but we are receiving a signal from the rocket. Likely causes for this outcome is a poor connection between the Arduino and the MicroModem, a poor connection between the MicroModem and the radio, or a fault in our ground station (which is fixable pre-launch). To resolve this issue, having a second GPS+Transmitter dedicated solely to transmitting GPS location.