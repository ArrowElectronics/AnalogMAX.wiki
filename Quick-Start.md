# Quick Start Guide for AnalogMAX-01, AnalogMAX-DAQ1, AnalogMAX-DAQ2, and AnalogMAX-DAQ3

## Updating Firmware
The modules are shipped from the factory pre-loaded with Firmware. If this is not the case or a firmware update is required, please follow these instructions: [Updating Firmware](Updating-Firmware).

## Installing GUI PC Demo Software Environment
The AnalogMAX-01 uses a Jupyter Notebook environment for the demo
The AnalogMAX-DAQ1/2/3 products may be used with either a Jupyter Notebook or with the standalone Windows application DAQCapture.

The two software environments both support the following functionality on the AnalogMAX-DAQ1/2/3 products:
* Configuration of gain
* Configuration of sample record size
* Enable/Disable of internal signal generator loopback

The two software environments differ in the following ways:

### Jupyter Notebook
The Jupyter Notebook demo software is flexible and extensible and acts as a starting point for users who desire a starting point that they plan to extend. For the AnalogMAX-DAQ1/2/3 products a time domain signal and FFT signal are displayed. The Jupyter Notebook software environment consists of:
* Jupyter Notebook environment
* Anaconda distribution of Python
* Pyserial (Python serial port support library)
* Demo application software written in Python
* A supported web browser
  


### DAQCapture Windows application
DAQCapture is a standalone application distributed as a single windows executable and is simple to run. The application supports AnalogMAX-DAQ1/2/3 and displays the following:
* Time domain signal
* FFT
* INL
* DNL
* Sample capture capability

## AnalogMAX-01

|Feature |Jupyter Notebook  |DAQCapture |
|:-------------|:-------------|:-------------|
|Display  |Accelerometer, Temperature, Smoke Sensor, ADC/DAC/GPIO by default and is further customizable|Not supported|
|AnalogMAX-DAQ1/2/3|Demo displays time and frequency domain by default and is further customizable|Demo fixed to display time and frequency domain, INL, and DNL|

## AnalogMAX-DAQ1/2/3

|Feature |Jupyter Notebook  |DAQCapture |
|:-------------|:-------------|:-------------|
|Display  |Time and frequency domain|Time and frequency domain, INL, DNL|
|Data capture|no|yes|
|Gain configurable|yes|yes|
|Sample size configurable|yes|yes|
|Internal signal source configurable|yes|yes|
|Customizable|yes|no|



The two software environment options are summarized in this table

|Product Type |Jupyter Notebook  |DAQCapture |
|:-------------|:-------------|:-------------|
|AnalogMAX-01  |Demo displays Accelerometer, Temperature, Smoke Sensor, ADC/DAC/GPIO by default and is further customizable|Not supported|
|AnalogMAX-DAQ1/2/3|Demo displays time and frequency domain by default and is further customizable|Demo fixed to display time and frequency domain, INL, and DNL|


## Next Step:
Choose one of the following depending on your product and preferences:
  
[Install Jupyter Notebook](Install_Jupyter)
  
[Install DAQCapture](Install_DAQCapture)
