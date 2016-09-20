### Aeroquad
1. Build Quadcopter.
   * For X configuration (opposing motors have same rotation), make sure 2 motors spin clockwise and 2 spin counterclockwise; change wires connecting ESC and motor, not motor and board (board sends output signals).
   * After knowing the direction of the microcontroller's sensor (for AQ32, the arrow on it points north), the motors should be attached to the microcontroller's pins in the following order: 1=NE, 2=NW, 3=SE, and 4=SW. You can check by going to the Configurator's Vehicle Status display, tilting the quadcopter, and seeing which values increase. For example, if you tilt the quadcopter to where the front 2 motors are higher than the back 2, then the back 2 motors should have their motor commands increased.
2. Download [Flight Software](http://aeroquad.com/downloads.php?do=cat&id=1).
3. Download [Aeroquad Setup](http://aeroquad.com/downloads.php?do=cat&id=1).
   * Read AeroQuad32_InstallationSetup.
      * When asked to copy over the binary (.bin), use the [Firmware Builder](http://www.aeroquad.bitnamiapp.com/AQ32/).
4. Download [Aeroquad Configurator](http://aeroquad.com/downloads.php?do=cat&id=2).
   * On left hand side, click the "Upload AeroQuad Flight Software" button.
   * In the "AeroQuad Flight Software Folder" section, give the path to the Flight Software from part 1.
   * Choose the correct Com Port. Upload.
   * From "Initialize EEPROM," click on all 6 calibration buttons in descending order.
      * Don't click the "Upload AeroQuad Flight Software" buttons; that's only for Arduino code.
      * During Transmitter Calibration, after clicking "OK", Disconnect and Connect again to Aeroquad to fix wrong PID configuration bug.

### NVIDIA TK1
1. Follow [Jetson TK1](https://github.com/nathangeorge1/beetlebot/wiki/Jetson-TK1) > Communication > With Monitor Only.
2. Once, the screen pops up, open "Files" on the sidebar and follow instructions at "NVIDIA-INSTALL/README.txt."
   * NEVER UPGRADE THE UBUNTU VERSION!
3. Install [Theano](http://deeplearning.net/software/theano/install.html).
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
   * test with "nosetests theano"
   * theano-cache clear
4. Install [CUDA](https://gist.github.com/jetsonhacks/6da905e0675dcb5cba6f).
   * NOTE: using another CUDA installation method might corrupt the TK1
   * Verify with "nvcc -V".
5. Build Workspace.
   * Install ROS on Ubuntu: http://wiki.ros.org/kinetic/Installation/Ubuntu
   * Create a Catkin Workspace
      * cd catkin_ws/src
      * catkin_init_workspace
      * cd catkin_ws
      * catkin_make
      * [open new tab (to source variables)]
      * [add "source catkin_ws/devel/setup.bash" to .bashrc (in home directory)]
   * Cloning Beetlebot
      * cd catkin_ws/src
      * git clone https://github.com/nathangeorge1/beetlebot.git
      * add "source ~/Documents/catkin_ws/src/beetlebot/devel/setup.bash" to .bashrc
      * add "alias bbmake='/home/nathangeorge1/Documents/catkin_ws/src/beetlebot/bbmake.sh'" to .bashrc
      * [open new tab (to source variables)]
      * bbmake "q_learning"
      * bbmake "util"
      * bbmake (from now on, you only need to use "bbmake")
