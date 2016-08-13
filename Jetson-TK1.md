### Hardware
* [Details and Diagram](http://elinux.org/Jetson_TK1)
* [Documentation](http://developer.download.nvidia.com/embedded/jetson/TK1/2014-03-24/JetsonTK1_ModuleSpecification_PM375_V1.01.pdf)

### Software
* [C++ Hello World](http://elinux.org/Jetson/Hello_World)

### Communication
* From Host Computer
   * ssh username@ip
      * username/password by default is ubuntu/ubuntu
      * To find ip, after initial setup, log into TK1 (instruction in Initial Setup)
* With Arduino
   * Connect an [RS232 Shield](https://www.sparkfun.com/products/13029) to an Arduino.
   * [Test the connection](https://github.com/cheydrick/Canonical-Arduino-Read/blob/master/canonicalarduinoread.c).
      * [Serial UART Tutorial](http://elinux.org/Jetson/Tutorials/Communicate_To_Arduino)
      * [Code Walkthrough](https://chrisheydrick.com/2012/06/24/how-to-read-serial-data-from-an-arduino-in-linux-with-c-part-4/)
      * [Arduino Serial Communication Explanation](https://www.arduino.cc/en/reference/serial)