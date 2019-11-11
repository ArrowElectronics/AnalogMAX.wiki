# AnalogMAX-DAQ1 and AnalogMAX-DAQ2 Quick Start Guide

## Updating Firmware
The modules are shipped from the factory pre-loaded with Firmware. If this is not the case or a firmware update is required, please follow these instructions: [Updating Firmware](Updating-Firmware).

## Installing GUI PC Demo Software
The demo requires PC software which can be downloaded and installed here: [Installing GUI PC Software](Installing-GUI-PC-Software). The GUI PC Demo Software consists of:
* Jupyter Notebook running a Python application
* Anaconda distribution of Python
* Pyserial (python serial port support library)

Jupyter Notebook is an open-source web application that supports an open source distribution of Python called Anaconda. The application is written in Python and executes within a web browser. The Pyserial library allows the application software to access the serial/USB driver used to communicate with the FTDI chip on the AnalogMAX-DAQ1 or AnalogMAX-DAQ2 module.

Note that this driver is standard in modern Windows installations and does not require an explicit installation.

allows you to create and share documents that contain live code, equations, visualizations and narrative text. 

## Running the demo
The demo software sends commands to the module to setup the gain setting and initiate sampling. The software collects the samples and displays two types of graphical data: a record of analog samples in the time domain, a Fourier transformation in the frequency domain.

This demo is only an example of how to use the communication interface to evaluate the ADC device with very little effort. The user could further extend the demo software, write a new application using the existing protocol, or also write custom application software and embedded firmware if desired.

 
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">