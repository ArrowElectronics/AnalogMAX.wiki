# Introduction
The AnalogMAX-DAQ1/DAQ2/DAQ3 Evaluation Kits are very similar. They are sample and capture analog data from a signal source, and then transmit that data to a PC to be displayed in a graphical user interface GUI software. The kit is composed of these elements:
* One AnalogMAX-DAQ1, AnalogMAX-DAQ2, or AnalogMAX-DAQ3 module (includes analog signal source)
* One USB cable
* GUI PC Software. Two options:
  * Jupyter Notebook
  * DAQCapture GUI Windows app

# Prerequisites
* Windows PC with at least one available USB port (second required if using Symphona signal source)
* Chrome or Edge web browser is required if using Jupyter Notebook. (No browser required if using DAQCapture GUI.)

# Architecture
* The module contains a high speed, high resolution, low power Analog to Digital Converter (ADC)
  * **AnalogMAX-DAQ1:** Based on Analog Devices' AD4000 Series 16-/18-/20-Bit Easy Drive, Differential SAR ADCs  
  * **AnalogMAX-DAQ2:** Based on Analog Devices' ADAQ7980/ADAQ7988 16-Bit, 1 MSPS/500 kSPS, μModule<sup>®</sup> Data Acquisition System  
  * **AnalogMAX-DAQ3:** Based on Analog Devices ADAQ4020 20-Bit, 1.8 MSPS, μModule<sup>®</sup> Data Acquisition Solution    
* The analog signal source may be generated a number of ways:
  * Connecting SMA cables from an Analog Devices Symphona signal generator board
  * Connecting SMA cables from any user-generated signal
  * Looping back an internal square wave which is generated on the module itself
* The ADC is controlled by an Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGA, which manages a serial command protocol across a USB interface. Serial commands are sent to the module to cause it to generate a sample record and then respond with the sample values.

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Architecture.png)  

# Next Step
* [Quick Start](Quick-Start)

# Reference documentation
* [Communication Interface and Command Reference](Command-Reference) 
* [AnalogMAX Portfolio product brief](../blob/master/product_briefs/AnalogMAX%20portfolio%20PB.pdf)  
* Product Briefs
  - [DAQ1](../blob/master/product_briefs/AnalogMax%20DAQ1_PB.pdf)  
  - [DAQ2](../blob/master/product_briefs/AnalogMax%20DAQ2_PB.pdf)  
  - [DAQ3](../blob/master/product_briefs/AnalogMAX%20DAQ3_PB.pdf)
* BOM  
  - [DAQ1](../blob/master/Bill%20of%20Materials/BOM_DAQ1-TEI0015.csv)  
  - [DAQ2](../blob/master/Bill%20of%20Materials/BOM_DAQ2-TEI0016.csv) 
  - DAQ3
    - [C8A](../blob/master/Bill%20of%20Materials/BOM-TEI0023-01-08-C8A.csv)  
    - [C8B](../blob/master/Bill%20of%20Materials/BOM-TEI0023-01-08-C8B.csv) 
* Schematics  
  - [DAQ1](../blob/master/Schematics/DAQ1_schematic.PDF)   
  - [DAQ2](../blob/master/Schematics/DAQ2_schematic.PDF)   
  - DAQ3  
    - [C8A](../blob/master/Schematics/SCH-TEI0023-01-08-C8A.PDF)   
    - [C8B](../blob/master/Schematics/SCH-TEI0023-01-08-C8B.PDF)    
