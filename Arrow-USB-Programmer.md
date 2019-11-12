Anion: Try to make this page look like this:
https://wiki.trenz-electronic.de/display/PD/Arrow+USB+Programmer


One time installation of Quartus support libraries is needed. There are no custom USB drivers needed, WHQL certified Drivers from FTDIChip are used.

## Table of content  
* [Download Setup Files](#download-setup-files)
* [JTAG Frequency](#jtag-frequency)
* Installing Instruction of the newest version
   * Windows
   * Linux
* Revision change history  

## Download Setup Files
* [Arrow USB Programmer Setup Libraries](https://shop.trenz-electronic.de/Download/?path=Trenz_Electronic/Software/Drivers/Arrow_USB_Programmer)  


## JTAG Frequency
Default JTAG Speed with driver Version 2.2 is 20 MHz.

USB Controller | Maximum Frequency | Other valid frequencies  
:------------- | :---------------- | :--------------------- 
FT2232D	       | 6 MHz	           | 3 MHz, 2 MHz, 1.5 MHz, 1.2 MHz … 92 Hz
FT2232H	       | 20 MHz	           | 15 MHz, 10 MHz, 7.5 MHz, 6 MHz … 460 Hz
  
<br/>  

Change on Linux:  
* Change via [Quartus Tools](https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/solutions/rd06242013_922.html) or ".arrow_usb_blaster.conf" file, see install instructions  

Change on Windows:  
* Change via [Quartus Tools](https://www.intel.com/content/www/us/en/programmable/support/support-resources/knowledge-base/solutions/rd06242013_922.html) or change registry:
   * Open Registry Editor on section: HKEY_LOCAL_MACHINE\SOFTWARE\
   * Browse to Altera Corporation\JTAGServer\Hardware_Arrow_USB_Blaster
   * Change value from TckFrequency
* See also PDF included in "C:\Program Files\Arrow\Arrow USB Blaster" installation  
  

## Installing Instruction of the newest version
### Windows
1. Install Quartus Software
1. Download the appropriate version of Arrow USB Programmer2
1. Run Install to install the Arrow USB Programmer.The setup executable installs the programmer DLL and adds some keys to the registry of the PC.
1. After connecting  Arrow USB Programmer2 to the PC, two unknown devices might appear in the “Other devices” section of device manager of the PC.
1. Windows usually automatically finds the appropriate drivers for these devices. After some time, the “Other devices” section should be empty. Instead, two USB Serial Converters should be listed in the section “USB Serial Bus controllers”. Furthermore, a USB Serial Port should be listed in the “Ports (COM & LPT)” section.

<u>Note:</u>  
* In case Windows does not automatically find the appropriate drivers go to <http://www.ftdichip.com/Drivers/D2XX.htm> to download the setup executable to install the required drivers.  

<u>Known issues:</u>
* In case Arrow USB Blaster is selectable on Quartus, but no device can be detected, reinstall FTDI drivers from <http://www.ftdichip.com/Drivers/D2XX.htm>.
* HW server service of quartus request only one time programmer from Arrow DLLs. In case of dynamically connect/disconnect FTDI programmer or other FTDI based boards it's sometimes needed to restart HW server service of Quartus to link again to the correct FTDI.  

>For problems on Windows, please check Troubleshooting Guide and use Diagnostic program, available on [Arrow_USB_Programmer Setup Libraries Download Area](https://shop.trenz-electronic.de/Download/?path=Trenz_Electronic/Software/Drivers/Arrow_USB_Programmer).  

<div bgcolor="#f2f2f2">For problems on Windows, please check Troubleshooting Guide and use Diagnostic program, available on [Arrow_USB_Programmer Setup Libraries Download Area](https://shop.trenz-electronic.de/Download/?path=Trenz_Electronic/Software/Drivers/Arrow_USB_Programmer).</div>  

Linux
Be sure you have the right permissions for doing as follows.

Copy the file libjtag_hw_arrow.so to the directory linux64 of thw Quartus installation directory e.g. /usr/local/intelFPGA_lite/19.1/quartus/linux64 .
Make sure the Arrow USB Programmer is not linked to a virtual COM port.
Please check readme of the download for more detailed instructions

The frequency of the JTAG clock TCK can be configured using an additional configuration file. The programmer hardware library searches the configuration data using different file names at two different locations.

as ".arrow_usb_blaster.conf" in the home directory of the user who has started the JTAG demon. This possibility is intended to set the frequency for an individual user or project.
as "arrow_usb_blaster.conf" under "/etc" if it was not found in the home directory. This is to change the settings globally.
If no configuration file is found the default setting is used which is 20 MHz.

If there is the need to change the JTAG clock frequency, copy the file "arrow_usb_blaster.conf" and adjust the frequency to your needs.

The programmer shared library uses the FTDI library libftd2xx version 1.4.8 which is statically linked.

The programmer shared library for Linux has been developed and tested under Ubuntu 16.04 LTS. However it should also work with other Linux distributions.



Known issues:

During the enumeration process, the FTDI USB controller performs a reset. Depending on the hardware used, this might remove the power from the FPGA and therefore might erase the contents of the FPGA.