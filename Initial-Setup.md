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
3. Install Theano.
   * install pip
      * wget -P Downloads/ https://svn.apache.org/repos/asf/oodt/tools/oodtsite.publisher/trunk/distribute_setup.py
      * sudo python Downloads/distribute_setup.py
      * sudo easy_install pip
   * sudo apt-get install python-numpy python-dev python-nose g++ libblas-dev git
   * pip install --upgrade --no-deps git+git://github.com/Theano/Theano.git --user
4. Install CUDA.
   * wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/armhf/cuda-repo-ubuntu1404_6.5-14_armhf.deb
   * sudo dpkg -i cuda-repo-ubuntu1404_6.5-14_armhf.deb
   * sudo apt-get update
   * sudo apt-get upgrade -y
   * sudo apt-get install -y opencl-headers build-essential protobuf-compiler libprotoc-dev libboost-all-dev libleveldb-dev hdf5-tools libhdf5-serial-dev libopencv-core-dev  libopencv-highgui-dev libsnappy-dev libsnappy1 libatlas-base-dev cmake libstdc++6-4.8-dbg libgoogle-glog0 libgoogle-glog-dev libgflags-dev liblmdb-dev git python-pip gfortran
   * sudo apt-get install -y cuda
   * verify with "nvidia-smi"
   * make sure devices are present with "lsmod | grep -i nvidia"