### Setup TX1
* [Setup TX1](https://github.com/nathangeorge1/beetlebot/wiki/Initial-Setup-for-Jetson-TK1-and-TX1)

### Physical Construction
* Attach [base](https://www.amazon.com/KOOKYE-Platform-Stainless-Chassis-Raspberry/dp/B01N033CPQ/ref=sr_1_fkmr0_1?ie=UTF8&qid=1485988587&sr=8-1-fkmr0&keywords=kookye+base+robotic) to [arm](https://www.amazon.com/SainSmart-Control-Palletizing-Arduino-MEGA2560/dp/B00YTW763Y). The arm should go facing in front and underneath the base so that the 1st servo is covered but the rest isn't covered.
   * Because adjusting the treads can be difficult, use gloves and needle nose pliers to more easily remove the connectors.
* Attach an Arduino Mega to the underside.
* Attach 2 3.7V battery in its case so that it can connect to the Mega.
* Using an [H Bridge](http://web.ics.purdue.edu/~fwinkler/616/sn754410_Arduino.pdf), connect the motors to the battery and to the Mega.
* Connect the servos to the Mega (5V).
* Test the connection using code found in src/controller/ground.
* Attach a [camera](https://www.e-consystems.com/ar0330-lowlight-usb-cameraboard.asp) to front of base.

### Setup for Object Detection
* Install [Caffe SSD](https://myurasov.github.io/2016/11/27/ssd-tx1.html).
   * Don't uncomment cuDNN unless you switch to version 5.0, because the default version (5.1) is not working.
   * Some dependencies don't download properly, which can be found on the [main installation page](http://caffe.berkeleyvision.org/installation.html#compilation) and you can search for more bugs at [Google Groups](https://groups.google.com/forum/#!forum/caffe-users).