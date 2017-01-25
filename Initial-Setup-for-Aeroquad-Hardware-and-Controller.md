1. Build Quadcopter.
   * For X configuration (opposing motors have same rotation), make sure 2 motors spin clockwise and 2 spin counterclockwise; change wires connecting ESC and motor, not motor and board (board sends output signals).
   * After knowing the direction of the microcontroller's sensor (for AQ32, the "X arrow" on it points north), the motors should be attached to the microcontroller's pins in the following order: 1=NE, 2=NW, 3=SE, and 4=SW. You can check by going to the Configurator's Vehicle Status display, tilting the quadcopter, and seeing which values increase. For example, if you tilt the quadcopter to where the front 2 motors are higher than the back 2, then the back 2 motors should have their motor commands increased.
   * Propellers (MR): motors 1 & 3
   * Pusher Propellers (MRP): motors 2 & 4
2. Setup for Remote Control or User Code
   * Mega
      * run "sudo apt-get install ros-indigo-rosserial-arduino"
         * if needed, replace _indigo_ with the version you use
      * run "sudo apt-get install ros-indigo-rosserial"
      * Download [Arduino Linux Arm](https://www.arduino.cc/en/Main/Software). (It can be put anywhere, but we put it in the home directory.)
      * Unzip it, and run install.sh.
      * cd ~/arduino-1.6.13/libraries
      * rosrun rosserial_arduino make_libraries.py .
      * Test it out by clicking on the Arduino button on your desktop, opening the Blink example at File > Examples > 01.Basics > Blink, and uploading it to your arduino. If the orange light on it blinks, then the connection is established.
      * [Copy Over Aeroquad Code](http://aeroquad.com/showwiki.php?title=Arduino:Uploading-via-the-Arduino-IDE&s=227ec908cc8a1e3e92406a52d4b9dc48)
         * Copy over everything within "AeroQuad-master" to "~/arduino-1.6.13/libraries".
            * You will need to copy everything within the "Libraries" folder inside of "AeroQuad-master" and put it within "~/arduino-1.6.13/libraries" as well. It can't be within the "Libraries" folder.
         * When you upload code to the Arduino, you will have some warnings about improper libraries; you can remove those within "~/arduino-1.6.13/libraries".
      * Test by Uploading AeroQuad code and running "rosrun rosserial_python serial_node.py port _baud:=num", where num is the appropriate baud rate located in AeroQuad.h.
         * If there are issues, [redownload rosserial](http://answers.ros.org/question/196204/unable-to-sync-with-device-arduino-uno/).
   * AQ32
      * On a Windows machine, download MinGW MSYS: http://www.mingw.org/wiki/MSYS.
      * Clone Beetlebot to "C:\MinGW\msys\1.0\home\"_UserName_". 
      * Follow AeroQuad32_InstallationSetup instructions at "beetlebot/src/controller/AeroQuad/AeroQuad32Setup".
         * Create Binary: [Method 1](http://aeroquad.com/showwiki.php?title=AQ32:Commandline-compilation-and-manual-uploading-for-advanced-users&s=227ec908cc8a1e3e92406a52d4b9dc48) (for user code and remote controller)
            * When downloading "CodeSourcery ARM EABI Lite," right click on executable > Compatibility > check "Run this program in compatibility mode for:".
            * If msys download doesn't work, try this [executable](http://genome.sph.umich.edu/wiki/Installing_MinGW_%26_MSYS_on_Windows#Installing_MinGW.2FMSYS) instead.
            * Refer to this [video](https://www.youtube.com/watch?v=9T056RMG7WE) for configuring "UserConfiguration.h."         
         * Create Binary: Method 2 (for remote controller)
            * When asked to copy over the binary (.bin), use the [Firmware Builder](http://www.aeroquad.bitnamiapp.com/AQ32/).
      * Download [Aeroquad Configurator](http://aeroquad.com/downloads.php?do=cat&id=2).
