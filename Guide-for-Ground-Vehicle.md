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

### Setup for SLAM
* Install [Pangolin](https://github.com/stevenlovegrove/Pangolin).
   * sudo apt-get install libglew-dev
   * cd ~
   * git clone https://github.com/stevenlovegrove/Pangolin.git
   * cd Pangolin
   * mkdir build
   * cd build
   * cmake ..
   * make -j2
      * will most likely crash if using `-j` or something higher
* [There are more required dependencies.]
* Build [ORB_SLAM2](https://github.com/raulmur/ORB_SLAM2)
   * git clone https://github.com/raulmur/ORB_SLAM2.git ORB_SLAM2
   * cd ORB_SLAM2
   * add `find_package(Qt5Core)` and `find_package(Qt5Widgets)` below `project(...)` within ORB_SLAM2/CMakeLists.txt and ORB_SLAM2/Thirdparty/DBoW2/CMakeLists.txt
   * within ORB_SLAM2/build.sh, change all 3 instances of `cmake .. -DCMAKE_BUILD_TYPE=Release` to `sudo cmake .. -DCMAKE_BUILD_TYPE=Release -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda-8.0 -DCUDA_USE_STATIC_CUDA_RUNTIME=false -DOpenCV_DIR=/opt/ros/kinetic`
      * make sure to change the `cuda-8.0` part to your version of CUDA and the `kinetic` part to your distro
   * within ORB_SLAM2/build.sh, change all 3 instances of `make -j` to `sudo make -j2`
   * chmod +x build.sh
   * ./build.sh
   * Test by doing the GitHub's Readme Part 5. Stereo Examples's EuRoC Dataset Machine Hall 01 ASL Format.
   * chmod +x ros_build.sh
   * ./build_ros.sh
   * Test by doing the GitHub's Readme Part 7. ROS Examples's Running Stereo Node EuRoC Dataset Machine Hall 01 Rosbag Format.