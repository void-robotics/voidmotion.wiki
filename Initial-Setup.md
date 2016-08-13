### Aeroquad
1. Download [Flight Software](http://aeroquad.com/downloads.php?do=cat&id=1).
2. Download [Aeroquad Setup](http://aeroquad.com/downloads.php?do=cat&id=1).
   * Run AeroQuad32Setup_v1.1/AeroQuad32Setup/01_OneTimeSetup/01_InstallVirtualComPortDriver/VCP_V1.3.1_Setup_x64 for 64 bit computers. (This allowed the COM Ports to be recognized on the Aeroquad Configurator.)
   * I personally didn't need to complete the rest, but it might be necessary, depending on the computer.
3. Download [Aeroquad Configurator](http://aeroquad.com/downloads.php?do=cat&id=2).
   * On left hand side, click the "Upload AeroQuad Flight Software" button.
   * In the "AeroQuad Flight Software Folder" section, give the path to the Flight Software from part 1.
   * Choose the correct Com Port. Upload.
   * From "Initialize EEPROM," click on all 6 calibration buttons in descending order.
      * During Transmitter Calibration, after clicking "OK", Disconnect and Connect again to Aeroquad to fix wrong PID configuration bug.

### NVIDIA TK1
1. Follow instructions at "NVIDIA-INSTALL/README.txt."