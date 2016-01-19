To transmit the data, we will make use of an off the shelf handheld radio. For initial testing, we are making use of the Baofeng BF-888s for these reasons:  
* It is inexpensive at $14 from Amazon  
* It has programmable frequencies  
* It can interface with the MicroModem through the standardized headphone jacks on the side  
* It has achieved suitable range from initial testing  
![BF-888s image from the Amazon item page](http://ecx.images-amazon.com/images/I/61xugJPzwBL._SL1200_.jpg)
More information about the BF-888s [here](http://www.miklor.com/BF888/888-Manual.php).  

### Programmable frequencies  
Using [Chirp](http://chirp.danplanet.com/projects/chirp/wiki/Home) we can program in custom frequencies into the BF-888s. The radio transmits on frequencies from 400 MHz to 470 MHz, so we are able to use any frequencies legal for Technician use in that range. It has the ability to store 16 frequencies, so by choosing a wide range of frequencies, we can better ensure that our transmissions will not be interfered with during launch, by choosing the best signal prior to launch.  

### Headphone jacks
The BF-888s has two jacks in the side of the radio for use with a head-mounted speaker/microphone setup. With these jacks, we can connect an Arduino to control the PTT (push to talk) switch and the incoming signal pin to transmit data according to our desired data protocol. In addition, it is possible to receive data using the second jack, and have the Arduino process that data.  

### Preliminary Range Testing
To test the BF-888s range capability, I worked with another licensed amateur radio operator by having a short conversation at the Bainbridge Island Ferry Terminal using the automatic repeater stationed on the Columbia Tower in Seattle, Washington.  

![Distance calculated using https://www.daftlogic.com/projects-google-maps-distance-calculator.htm](http://i.imgur.com/QX323gq.png)  

Because we were able to carry out a conversation using the repeater over 8 miles away (through some trees) it is reasonable to assume that with a good enough ground station antenna, the BF-888s will have strong communication with ground during the majority of the flight, at least until landing when it may be behind more trees or a hill.