### Hardware
* [Diagram](http://elinux.org/Jetson_TK1)
* [Documentation](http://developer.download.nvidia.com/embedded/jetson/TK1/2014-03-24/JetsonTK1_ModuleSpecification_PM375_V1.01.pdf)

### Software
* [C++ Hello World](http://elinux.org/Jetson/Hello_World)

### Communication
* With Monitor Only
   * Connect power.
   * Plug in USB Hub.
      * Plug in keyboard.
      * Plug in mouse.
   * Connect HDMI cable.
   * Connect Ethernet cable.
* With Host Computer
   * Connect power.
   * ssh username@ip
      * Make sure TK1 is connected to an Ethernet cable.
      * username/password by default is ubuntu/ubuntu
      * To find ip, after initial setup, log into TK1 (instruction in Initial Setup)
* With Arduino
   * Connect an [RS232 Shield](https://www.sparkfun.com/products/13029) to an Arduino.
   * [Test the connection](https://github.com/cheydrick/Canonical-Arduino-Read/blob/master/canonicalarduinoread.c).
      * [Serial UART Tutorial](http://elinux.org/Jetson/Tutorials/Communicate_To_Arduino)
      * [Code Walkthrough](https://chrisheydrick.com/2012/06/24/how-to-read-serial-data-from-an-arduino-in-linux-with-c-part-4/)
      * [Arduino Serial Communication Explanation](https://www.arduino.cc/en/reference/serial)

### Debugging
* Black Screen
   * Follow [Jetson TK1](https://github.com/nathangeorge1/beetlebot/wiki/Jetson-TK1) > Communication > With Monitor Only.
   * On a host Linux 14.04 x64 bit computer (or VM), download [Jetpack](https://developer.nvidia.com/embedded/jetpack).
   * [Install Jetpack](http://docs.nvidia.com/jetpack-l4t/2_3/index.html#developertools/mobile/jetpack/l4t/2.3/jetpack_l4t_install.htm) (flashes system)
      * Also install CUDA.