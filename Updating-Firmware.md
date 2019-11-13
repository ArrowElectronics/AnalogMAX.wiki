Before updating firmware, it is necessary to install the Arrow USB Programmer and associated drivers as described [here](Arrow-USB-Programmer).

Anion: please copy graphics from here and use them:
https://wiki.trenz-electronic.de/display/PD/TEI0015+-+Jupyter+Firmware+Update

The module is shipped with the Firmware suitable for all Reference designs.
This guide is for restoring the firmware to factory condition, in case it has been altered.

For restoring the firmware of the module, one needs:

* Intel - Quartus prime Lite Edition - Version 18.1
* Arrow-USB-Blaster-Setup-2.2.exe (Install drivers if not done)
* the firmware, a *.pof file as part of the compressed demo folder  

Quartus prime and Arrow-USB-Blaster need to be installed prior to updating the firmware.
In addition, the compressed folder needs to be extracted.  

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

