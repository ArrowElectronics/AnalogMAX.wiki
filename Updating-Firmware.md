## Installing the Arrow USB Programmer

Before updating firmware, it is necessary to install the Arrow USB Programmer and associated drivers as described [here](Arrow-USB-Programmer).

The module is shipped with the Firmware suitable for all Reference designs.
This guide is for restoring the firmware to factory condition, in case it has been altered.

For restoring the firmware of the module, one needs:

* Intel - Quartus prime Lite Edition - Version 18.1
* Arrow-USB-Blaster-Setup-2.2.exe (Install drivers if not done)
* the firmware, a *.pof file as part of the compressed demo folder  

Quartus prime and Arrow-USB-Blaster need to be installed prior to updating the firmware.
In addition, the compressed folder needs to be extracted.  

## Downloading the firmware

Each demo has similar firmware which runs on a Nios® II soft core embedded processor in an Intel® MAX® 10 FPGA. This firmware controls the analog components on the board and samples and captures sensor data. It also manages a serial command protocol across a USB interface. Serial commands are sent to the processor to cause it to generate a sample record and then respond with the sample values. It transmits the response data to a PC to be displayed in graphical user interface GUI software.

Download the firmware file that corresponds to your Evaluation Kit.
* [AnalogMAX-01 with pre-built Quartus](https://github.com/ArrowElectronics/AnalogMAX/blob/master/embedded_firmware/AnalogMAX-01_TEI0010-test_board-quartus_18.1-20191111104330.zip)
* [AnalogMAX-01 without pre-built Quartus](https://github.com/ArrowElectronics/AnalogMAX/blob/master/embedded_firmware/AnalogMAX-01_TEI0010-test_board_noprebuilt-quartus_18.1-20191111104210.zip)
* [AnalogMAX-DAQ1](https://github.com/ArrowElectronics/AnalogMAX/blob/master/embedded_firmware/AnalogMAX-DAQ1_TEI0015-03-08-C8A-adc_test_ad4003-quartus_18.1-20190910.zip)
* [AnalogMAX-DAQ2](../blob/master/embedded_firmware/AnalogMAX-DAQ2_TEI0016-03-08-C8B-adc_test_adaq7980-quartus_18.1-20190926.zip)
* [AnalogMAX-DAQ3](../blob/master/embedded_firmware/TEI0023_adc-adaq4003_20200716.zip)

Note that for AnalogMAX-01 file with pre-built Quartus includes a prebuilt folder. The programming files .pof for FPGA and different source files for hardware .sopcinfo and software .elf are included in subfolders. The reference design is the same in both cases.


## Programming the firmware

In the **windows start menu** search for **Intel FPGA 18.1. ... Lite Edition** and open **programmer**.

In its window press "Hardware Setup..." which leads to an other new window.

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Quartus%20prime%20lite%20V18.1.png)


In it press right next to "Currently selected hardware" and select "Arrow-USB-Blaster [USBX]",
whereby the "X" in [USBX] is a placeholder.

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Quartus%20prime%20lite%20V18.1%20hardware%20setup.png)

Then, press "Close" and return to the previous window.

Now the hardware is selected and through pressing "Add File" the downloaded *.pof firmware file can be selected.

The window layout changes slightly.

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Quartus%20prime%20lite%20V18.1%20marker%20and%20start.png)


Mark the "Program/Configure" box for the selected file. The programming of the FPGA is executed, when you press the button "Start".
When the programming finishes, the Quartus Prime Programmer can be closed.

Click [here](Quick-Start) to return to the **Quick Start** page.