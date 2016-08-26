### Aeroquad
1. Build Quadcopter.
   * For X configuration (opposing motors have same rotation), make sure 2 motors spin clockwise and 2 spin counterclockwise; change wires connecting ESC and motor, not motor and board (board sends output signals).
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
1. Follow instructions at "NVIDIA-INSTALL/README.txt."