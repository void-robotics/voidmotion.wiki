### Aeroquad
1. Build Quadcopter.
   * For X configuration (opposing motors have same rotation), make sure 2 motors spin clockwise and 2 spin counterclockwise; change wires connecting ESC and motor, not motor and board (board sends output signals).
   * After knowing the direction of the microcontroller's sensor (for AQ32, the "X arrow" on it points north), the motors should be attached to the microcontroller's pins in the following order: 1=NE, 2=NW, 3=SE, and 4=SW. You can check by going to the Configurator's Vehicle Status display, tilting the quadcopter, and seeing which values increase. For example, if you tilt the quadcopter to where the front 2 motors are higher than the back 2, then the back 2 motors should have their motor commands increased.
   * The pusher propellers (MRP) should be attached to motors 2 and 4, while the regular propellers (MR) should be attached to motors 1 and 3. (Reversing them will cancel the upward torque and nothing will happen.)
2. Setup for Remote Control or User Code
   * Mega
      * run "sudo apt-get install ros-indigo-rosserial-arduino"
         * if needed, replace _indigo_ with the version you use
      * run "sudo apt-get install ros-indigo-rosserial"
      * Download the Linux Arm version. (It can be put anywhere, but we put it in the home directory.)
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

### NVIDIA TK1
1. Follow [Jetson TK1](https://github.com/nathangeorge1/beetlebot/wiki/Jetson-TK1) > Communication > With Monitor Only.
2. On a host Linux 14.04 x64 bit computer (or VM), download [Jetpack](https://developer.nvidia.com/embedded/jetpack).
3. On the host, [install Jetpack](http://docs.nvidia.com/jetpack-l4t/2_3/index.html#developertools/mobile/jetpack/l4t/2.3/jetpack_l4t_install.htm).
   * Using a cable, the installation flashes the TK1 (also installs CUDA).
   * NEVER UPGRADE THE UBUNTU VERSION!
   * When manually inputting the IP, use "hostname -I" to find it.
4. On the TK1, intall the [Grinch Kernel](http://www.jetsonhacks.com/2015/05/26/install-grinch-kernel-for-l4t-21-3-on-nvidia-jetson-tk1/) (to communicate with USB peripherals).
5. On the TK1, install [Theano](http://deeplearning.net/software/theano/install.html).
   * install pip
      * wget -P Downloads/ https://svn.apache.org/repos/asf/oodt/tools/oodtsite.publisher/trunk/distribute_setup.py
      * sudo python Downloads/distribute_setup.py
      * sudo easy_install pip
   * sudo apt-get install python-numpy python-dev python-nose g++ libblas-dev git
   * pip install --upgrade --no-deps git+git://github.com/Theano/Theano.git --user
   * sudo apt-get build-dep python-scipy
   * sudo pip install scipy --upgrade
   * sudo pip install --upgrade theano
      * use pip install Theano --user if you don't have sudo access
   * [Configure Theano](http://deeplearning.net/software/theano/library/config.html) by adding "export THEANO_FLAGS=mode=FAST_RUN,device=gpu,floatX=float32" to your .bashrc.
   * [Test Theano](http://deeplearning.net/software/theano/tutorial/using_gpu.html)
6. Build Workspace.
   * Install ROS on Ubuntu
      * [on Host](http://wiki.ros.org/kinetic/Installation/Ubuntu)
      * on Jetson TK1
         * git clone https://github.com/jetsonhacks/installROS.git
         * ./installROS/installROS.sh
   * Create a Catkin Workspace
      * cd catkin_ws/src
      * catkin_init_workspace
      * cd catkin_ws
      * catkin_make
      * [add "source ~/catkin_ws/devel/setup.bash" to .bashrc (in home directory)]
      * [open new tab (to source variables)]
   * Cloning Beetlebot
      * cd catkin_ws/src
      * git clone https://github.com/nathangeorge1/beetlebot.git
      * add "alias bbmake='/home/[your username]/catkin_ws/src/beetlebot/bbmake.sh'" to .bashrc
      * [open new tab (to source variables)]
      * bbmake init (from now on, you only need to use "bbmake")
         * if you need to clean, use "bbmake clean"
      * add "source ~/catkin_ws/src/beetlebot/devel/setup.bash" to .bashrc
