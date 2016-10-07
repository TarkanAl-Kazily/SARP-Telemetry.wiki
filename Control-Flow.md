#Basic Control Flow:
Arduinos have a very simple system functionality.  When the board is booted, it runs one set of operations once, then enters an infinite loop.  For our purposes, we will call this one time run the init, and the infinite loop will simple be called the main loop.

#Init:
Here we will mainly set up our pins to communicate with our sensors and other devices using SPI, all except for the [telemetry system](https://github.com/TarkanAl-Kazily/SARP-Telemetry/wiki), which communicates through serial (more information available [here](https://github.com/TarkanAl-Kazily/SARP-Telemetry/wiki)).

#Main Loop:
The main loop will run every x seconds (or milliseconds).  X is yet to be determined.  The main loop is broken up into three main sub-tasks:

##Get:
Get our sensor information.  This may involve taking multiple readings over a period of time and averaging the results to compensate for noisy readings.  All hail the power of the [bell curve](https://en.wikipedia.org/wiki/Normal_distribution)!

##Process:
Compile our data into a standardized form, likely a string of the following form:

(Message start tag)(Time stamp)(Data)(Message end tag)

##Flush:
Push our message to both the on-board Data Logger and the telemetry system.