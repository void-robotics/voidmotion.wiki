* Do [Initial Setup > Aeroquad](https://github.com/nathangeorge1/beetlebot/wiki/Initial-Setup) once.
* Upload Binary File and Calibrate
   * Make sure the right Com Port is selected in the bottom.
   * Plug in the AQ32; and in the bottom-right hand side, click "Connect."
   * Above that, click "Upload to AeroQuad."
   * From "Initialize EEPROM," click on all 6 calibration buttons in descending order, except for "Magnetometer Calibration."
   * During Transmitter Calibration, after clicking "OK", Disconnect and Connect again to Aeroquad to fix wrong PID configuration bug.
* Using Remote Controller
   * [How to Turn On](http://aeroquad.com/showwiki.php?title=Using-the-transmitters-sticks-and-switches-to-operate-your-AeroQuad&s=227ec908cc8a1e3e92406a52d4b9dc48)
   * General Information
      * In the top-right "Information Display":
         * Vehicle Status: Remote Control Information
         * Sensor Data: graphs continuous sensor data
         * Transmitter Data: graphs continuous transmitter Data
         * Motor Commands: to test motors
* Using Autonomous Arduino Code
   * Disconnect from Configurator.
   * Make changes at AeroQuad _AeroQuadRootDir_/AeroQuad/AeroQuad.ino in the loop().
   * Run "beetlebot/awmake1.bat" from "C:\MinGW\msys\1.0\msys.bat".
   * Run "beetlebot/aqmake2 - Shortcut.bat".
      * If getting error about illegal device name, press the reset button on the AQ32.
   * Run "beetlebot/aqmake3 - Shortcut.bat".
   * press RESET button on AQ32.
   * Upload Binary File and Calibrate (see above)
------
   * Make changes at AeroQuad _AeroQuadRootDir_/AeroQuad/AeroQuad.ino in the loop().
   * [Rebuild](http://aeroquad.com/showwiki.php?title=AQ32:Commandline-compilation-and-manual-uploading-for-advanced-users&s=227ec908cc8a1e3e92406a52d4b9dc48) at _AeroQuadRootDir_ using "make -C BuildAQ32" from terminal at "C:\MinGW\msys\1.0\msys.bat."
   * Copy binary file from AeroQuad/BuildAQ32/objSTM32/AeroQuad32/AeroQuadMain.bin to AeroQuad32Setup_v1.1\AeroQuad32Setup\02_FlashBinaries.
   * Re-flash AQ32.
      * Within AeroQuad32Setup_v1.1/AeroQuad32Setup, run the following as Administrator
         * "reset.bat".
         * ".\FlashDFUSeF4.bat AeroQuadMain.bin"
      * press RESET button on AQ32.
   * Upload Binary File and Calibrate (see above)