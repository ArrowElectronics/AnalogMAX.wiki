# AnalogMAX-DAQ1 and AnalogMAX-DAQ2 Quick Start Guide

## Updating Firmware
The modules are shipped from the factory pre-loaded with Firmware. If this is not the case or a firmware update is required, please follow these instructions: [Updating Firmware](Updating-Firmware).

## Installing GUI PC Demo Software
The GUI PC Demo Software consists of:
* Jupyter Notebook environment
* Anaconda distribution of Python
* Pyserial (Python serial port support library)
* Demo application software written in Python

Jupyter Notebook is an open-source web application that supports an open source distribution of Python called Anaconda. The application is written in Python and executes within a web browser. The Pyserial library allows the application software to access the serial/USB driver used to communicate with the FTDI chip on the AnalogMAX-DAQ1 or AnalogMAX-DAQ2 module. (The serial/USB driver is standard in modern Windows installations and does not require an explicit installation.)

Instructions for downloading and installing the demo are here: [Installing GUI PC Software](Installing-GUI-PC-Software). 

## Running the demo
The demo software sends commands to the module to configure the gain setting and initiate sampling. The software collects the samples and displays two types of graphical data:
* A record of analog samples in the time domain
* A Fourier transformation in the frequency domain.

This demo merely provides an example of how a user can evaluate the ADC device with very little effort by using a simple communication interface. It will help illustrate how the user could later further extend the demo software, write a new application using the existing protocol, or even write custom application software and embedded firmware if desired.

 
   <img src="https://github.com/ArrowElectronics/iCOMOX/blob/master/images/TBD.png" width="200">