### Installation
* run "sudo apt-get install ros-indigo-rosserial-arduino"
   * if needed, replace _indigo_ with the version you use
* run "sudo apt-get install ros-indigo-rosserial"
* sudo apt-get install arduino arduino-core
* In bash, go to the directory of the Arduino IDE (can find by opening the IDE > File > Preferences > Sketchbook Location)
* rosrun rosserial_arduino make_libraries.py .
* Test it out by clicking on the Arduino button on your desktop, opening the Blink example at File > Examples > 01.Basics > Blink, and uploading it to your arduino. If the orange light on it blinks, then the connection is established.
* In the Arduino IDE, click Sketch > Import Library... > Add Library... > [search for ros_lib in the Sketchbook Location]
* In the Arduino IDE, click Sketch > Import Library... > ros_lib
* Download ZIP from [Standard C++ Github](https://github.com/maniacbug/StandardCplusplus).
* Unzip it in Sketchbook Location.
* Follow the same procedure for adding ros_lib (add library then click on the name).
* Test ROS is installed by Verifying code (blue check mark in Arduino IDE).

### How to Run
* Upload code in Arduino IDE (blue right arrow button).
* Run "rosrun rosserial_python serial_node.py _port:=port _baud:=num", where port is the path found in Arduino IDE > Tools Serial Port and num is the appropriate serial baud rate specified with Serial.begin(num).
   * If there are issues, [redownload rosserial](http://answers.ros.org/question/196204/unable-to-sync-with-device-arduino-uno/).