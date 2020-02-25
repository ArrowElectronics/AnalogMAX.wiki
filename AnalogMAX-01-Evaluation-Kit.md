# Introduction
The AnalogMAX-01 Evaluation Kit samples and captures analog data from a signal source, and then transmit that data to a PC to be displayed in a graphical user interface GUI software. The kit is composed of these elements:
* One AnalogMAX-01 module
* One USB cable
* GUI PC Software

# Prerequisites
* PC with at least two available USB ports, running Windows, with a web browser.
* Analog stimuli to test such as: smoke or aerosol source, a heat source, and analog signal source.

Note that even without specific stimuli, you can still observe the overall function of the Evaluation Kit. Temperature and analog sensing can be demonstrated by placing your finger on the sensors and watching a change in temperature or AC noise pickup.

# Architecture
The sensors are controlled by an Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGA, which manages a serial command protocol across a USB interface. Serial commands are sent to the module to cause it to generate a sample record and then respond with the sample values. Data may be displayed in a GUI.

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Architecture.png)  

# Next Steps
* [Quick Start](Quick-Start)
* [Installing GUI PC Software (Jupyter Notebook)](Installing-GUI-PC-Software)
* [Updating Firmware](Updating-Firmware)

# Reference documentation
* [Communication Interface and Command Reference](Command-Reference)
* [AnalogMAX-01 BOM](../blob/master/Bill%20of%20Materials/AnalogMAX_BOM.xlsx)
* [AnalogMAX-01 Schematics](../blob/master/Schematics/SCH-TEI0010-01.PDF)  
* [AnalogMAX-01 Product Brief](../blob/master/product_briefs/AnalogMax-01_PB_A4_Feb13New.pdf)  