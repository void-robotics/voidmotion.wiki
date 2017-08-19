[Introductory Video](https://1drv.ms/v/s!AtMnE-c8_U50ikhNC_SMQdy3ALNT)

### Virtual Machines
1. Install Theano
   * `conda install theano`
2. Install Other Dependencies
   * sudo apt-get install libopencv-dev
3. Build Workspace.
   * [Install ROS on Ubuntu](http://wiki.ros.org/kinetic/Installation/Ubuntu)
   * Create a Catkin Workspace
      * cd catkin_ws/src
      * catkin_init_workspace
      * cd catkin_ws
      * catkin_make
         * if failed, run `pip install catkin_pkg`
      * [add "source ~/catkin_ws/devel/setup.bash" to .bashrc (in home directory)]
      * [open new tab (to source variables)]
   * Cloning Newmind
      * cd catkin_ws/src
      * git clone https://github.com/nathangeorge1/newmind.git
      * add "alias nmmake='/home/[your username]/catkin_ws/src/newmind/nmmake.sh'" to .bashrc
      * [open new tab (to source variables)]
      * Change all instances of "nathan" located at `src/util/include/util/Const.hpp` with your VM's username
      * nmmake init (from now on, you only need to use `nmmake`)
         * if you need to clean, use "nmmake clean"
         * if failed, run `pip install rospkg`, `sudo apt-get install python3-yaml`, and `pip install empy`
      * `nmmake`
      * add "source ~/catkin_ws/src/newmind/devel/setup.bash" to .bashrc
8. Optional: Install IDE Qt Creator
   * sudo apt-get install build-essential qt5-default qtcreator -y
   * open with terminal: qtcreator
      * didn't open by searching applications
      * Remember to switch to edit mode

### Jetson Boards
1. Follow [Jetson TK1 and TX1](https://github.com/nathangeorge1/newmind/wiki/Jetson-TK1-and-TX1) > Communication > With Monitor Only.
2. On a host Linux 14.04 x64 bit computer (or VM), download [Jetpack](https://developer.nvidia.com/embedded/jetpack).
3. On the host, [install Jetpack](http://docs.nvidia.com/jetpack-l4t/2_3/index.html#developertools/mobile/jetpack/l4t/2.3/jetpack_l4t_install.htm).
   * Using a cable, the installation flashes the board (also installs CUDA).
   * NEVER UPGRADE THE UBUNTU VERSION!
   * When manually inputting the IP on host, use "hostname -I" on the board while connected to wifi to find it.
4. On the TK1 (not TX1), install the [Grinch Kernel](http://www.jetsonhacks.com/2015/05/26/install-grinch-kernel-for-l4t-21-3-on-nvidia-jetson-tk1/) (to communicate with USB peripherals).
5. On the TK1, install [Theano](http://deeplearning.net/software/theano/install.html).
   * If necessary, install the Chromium Web Browser: sudo apt-get install chromium-browser
   * install pip
      * Method 1
         * wget -P Downloads/ https://svn.apache.org/repos/asf/oodt/tools/oodtsite.publisher/trunk/distribute_setup.py
         * sudo python Downloads/distribute_setup.py
         * sudo easy_install pip
      * Method 2
         sudo apt-get install python-pip
   * sudo apt-get install python-numpy python-dev python-nose g++ libblas-dev git
   * pip install --upgrade --no-deps git+git://github.com/Theano/Theano.git --user
   * sudo apt-get build-dep python-scipy
   * sudo pip install scipy --upgrade
   * sudo pip install --upgrade theano
      * use pip install Theano --user if you don't have sudo access
   * [Configure Theano](http://deeplearning.net/software/theano/library/config.html) by adding "export THEANO_FLAGS=mode=FAST_RUN,device=gpu,floatX=float32" to your .bashrc.
   * [Test Theano](http://deeplearning.net/software/theano/tutorial/using_gpu.html)
6. Install Other Dependencies
   * sudo apt-get install libopencv-dev
7. Build Workspace.
   * Install ROS on Ubuntu
      * on TK1: git clone https://github.com/jetsonhacks/installROS.git
      * on TX1: git clone https://github.com/jetsonhacks/installROSTX1.git
   * Create a Catkin Workspace
      * cd catkin_ws/src
      * catkin_init_workspace
      * cd catkin_ws
      * catkin_make
      * [add "source ~/catkin_ws/devel/setup.bash" to .bashrc (in home directory)]
      * [open new tab (to source variables)]
   * Cloning Newmind
      * cd catkin_ws/src
      * git clone https://github.com/nathangeorge1/newmind.git
      * add "alias nmmake='/home/[your username]/catkin_ws/src/newmind/nmmake.sh'" to .bashrc
      * [open new tab (to source variables)]
      * Change all instances of "nathan" located at `src/util/include/util/Const.hpp` with your VM's username
      * nmmake init (from now on, you only need to use "nmmake")
         * if you need to clean, use "nmmake clean"
      * add "source ~/catkin_ws/src/newmind/devel/setup.bash" to .bashrc
      * nmmake
8. Optional: Install IDE Qt Creator
   * sudo apt-get install build-essential qt5-default qtcreator -y
   * open with terminal: qtcreator
      * didn't open by searching applications
      * Remember to switch to edit mode