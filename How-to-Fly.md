* Do [Initial Setup for Aeroquad Hardware and Controller](https://github.com/nathangeorge1/beetlebot/wiki/Initial-Setup-for-Aeroquad-Hardware-and-Controller) once.
* Decide to Control Via Remote Controller or Autonomously
   * Using Remote Controller
      * [How to Turn On](http://aeroquad.com/showwiki.php?title=Using-the-transmitters-sticks-and-switches-to-operate-your-AeroQuad&s=227ec908cc8a1e3e92406a52d4b9dc48)
      * General Information
         * In the top-right "Information Display":
            * Vehicle Status: Remote Control Information
            * Sensor Data: graphs continuous sensor data
            * Transmitter Data: graphs continuous transmitter Data
            * Motor Commands: to test motors
         * Adjust knobs (one below each joystick) if still tilting after PID configuration.
            * Left Knob: left (highers motors 1,3) and right (highers motors 2,4)
            * Right Knob: left (highers motors 2,3) and right (highers motors 1,4) 
   * Using Autonomous Arduino Code
      * Mega
         * Add all changes within "AeroQuad-master" to appropriate locations within "~/arduino1.6.13".
         * Restart IDE (so new changes to libraries can take effect).
         * Upload via Arduino IDE.
         * making a [rosserial_arduino](http://wiki.ros.org/rosserial_arduino/Tutorials/CMake) package does not work
         * Run with instructions found at [Initial Setup for ROS in Arduino](https://github.com/nathangeorge1/beetlebot/wiki/Initial-Setup-for-ROS-in-Arduino).
      * AQ32
         * Disconnect from Configurator.
         * Make changes at AeroQuad _AeroQuadRootDir_/AeroQuad/AeroQuad.ino in the loop().
         * Run "beetlebot/aqmake1.bat" from "C:\MinGW\msys\1.0\msys.bat".
         * Run "beetlebot/aqmake2 - Shortcut.bat".
            * If getting error about illegal device name, press the reset button on the AQ32.
         * Run "beetlebot/aqmake3 - Shortcut.bat".
         * press RESET button on AQ32.
      * Upload Binary File and Calibrate
         * Make sure the right Com Port is selected in the bottom.
         * Plug in the AQ32; and in the bottom-right hand side, click "Connect."
         * Only need to do these steps if the hardware design physically changes.
            * From "Initialize EEPROM," click on all 6 calibration buttons in descending order, except for "Magnetometer Calibration."
            * During Transmitter Calibration, after clicking "OK", Disconnect and Connect again to Aeroquad to fix wrong PID configuration bug.
         * Above that, click "Upload to AeroQuad."