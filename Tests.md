## Ground Station Tests -- Tests focused on ensuring the ground station is functioning.  

### Basic Tests -- Using a computer to supply data, using fake data.  
1. We can send a text message (a.k.a. data) with a MicroModem and receive and display it with the ground station computer.  
2. We can send GPS location data with a MicroModem and receive and display it with the ground station computer with a map display.  
3. We can send both GPS location data and text message at the same time and receive them.  
4. We can do this from long range.  

## Arduino Telemetry Tests -- Tests focused on ensuring that the telemetry package is sending.  

### Intermediate Tests -- Using an Arduino to supply data, using fake data.  
1. We can send a text message originating from an Arduino to a MicroModem and receive and display it with the ground station computer.  
2. We can send GPS location data originating from an Arduino to a MicroModem and receive and display it with the ground station computer with a map display.  
3. We can send both GPS location data and text message originating from an Arduino at the same time.  

### Advanced Tests -- Using an Arduino to supply data, using actual sensors.  
1. We can send a text message originating from an Arduino's sensors to a MicroModem and receive and display it with the ground station computer.  
2. We can send GPS location data originating from an Arduino's sensors to a MicroModem and receive and display it with the ground station computer with a map display.  
3. We can send both GPS location data and text message originating from an Arduino's sensors at the same time.  

### Interference Tests -- Ensuring that we can shield our sensors and reduce radio interference.  
1. Compare sensor data with expected data while transmitting for accuracy.  
2. Compare transmitted telemetry data when transmitted alone vs with backup transmitter.  
3. Test quality of backup locator when concurrently transmitting.  

### Optimization Tests -- Ensuring that the radio is the right one for the job.
1. Test radio's battery life while transmitting - must be 4 hours minimum.
2. Test optimum frequency allowed by nosecone.
3. Select highest gain antenna for selected frequency that fits our size constraint that is compatible with the selected radio and repeat prior optimization tests to check effectiveness.  
