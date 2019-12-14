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

## Starting Jupyter
To open Jupyter, press the windows key and type Jupyter, this presents "Jupyter Notebook (AnacondaX)" to you,
from which one can start Jupyter.

Jupyter is based on the server client structure, the server is executed in the background, and the client is a webpage
inside your default browser.

So opening it starts the server, which opens a console displaying status messages of the server.
The console must be open all the time, you want Jupyter to run. You can minimize it.  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/Jupyter_Notebook_cmd.png)  


## Opening a demo
Generally, the Jupyter tab inside your browser is in itself a file browser. Jupyter has access only to
your user or home folder which it displays after the program start. To start a notebook, one has to
navigate to the folder containing the notebook file.

Left clicking on a folder opens it. Going back or a level up is accomplished by clicking the back button
of your browser.

The path to this demo or notebook from within Windows Explorer looks like this:  
  
C:\Users\your_username\arrow_demos\TEI0015-0x-08-C8A_Jupyter-ADC-demo_V2.1_quartus18.1_20191023\TE0015_&_TEI0016-Jupyter-ADC-demo_V2.1\
  
From within the Chrome Browser the path looks like this. Pay note of the **arrow_demos** portion of the path to insure the files were copied to the correct path:  
  
localhost:8888/tree/arrow_demos/TEI0015-0x-08-C8A_Jupyter-ADC-demo_V2.1_quartus18.1_20191023/TE0015_%26_TEI0016-Jupyter-ADC-demo_V2.1/
  
In the picture below these steps are shown.  
![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/jupyter_path.png)  
  
  
Click on the TE0015_&_TEI0016-Jupyter-ADC-demo_V2.1.ipynb. This will start the application in another tab as shown below:

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/jupyter_demo.png)
  
  
## Alter the COM port to yours  
Every demo communicates with the module by a serial communication port. This port has been assigned
a number during the driver installation. In our case it is **COM5**.  

In dependency to the code of a demo, there are two variants.

**Variant 1:**  
At the beginning of the Notebook is a line:

ser = serial.Serial('COM5', 115200)
                  or
comport = 'COM5'

Replace the comport number in **red** with yours and **save** this change by pressing "**s**" **whilst holding** the
**control key** (**Ctrl + s**).  

**Variant 2:**  
Some demos contain a graphical user interface. The available comport will be presented
automatically and can be selected trough the GUI.  
As an option, a default comport can be set at the beginning of the notebook.

A notebook consists of cells, in which its content resides. Demos so far only contain one cell, to run the demo,
the PC's focus must be upon the cell, left clicking into the cells source code focuses this cell.  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/run_demo.png)  


Now the demo can be run through pressing the **run** button,  
**stopped** by the button with the black rectangular,  
**reloaded** through the circular arrow and lastly  
**reloaded and rerun** by the two arrowed button.

The notebook can be closed either by closing the tab or via File → "Close and Halt".

Often demos gather data from the module and display them in graph plots.
All output of a notebooks cell is displayed below the cell.


## Using the demo  
This demo is designed with the focus of capturing signals. Therefore the module works like a storage
oscilloscope. After a trigger event, the module saves 1 million samples of ADC measurement in its SDRAM.

The demo scans for existing comports in its initialisation phase. So the module needs to be connected
to the computer prior to running the demo.

When this demo runs, it displays a graphical user interface, setup the comport, the demo automatically selects
the module. After this, the demo and the module can communicate.
  
![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/using_demo.jpg)  

Now supply a signal to the inputs (via SMA jack or connector J8).
Another option is to use the module's internal square wave signal output. Connect the digital outputs D5 and D6 to
the input pins. Click the checkbox in the application to activate the internal square wave signal output.
Be careful, do not short the outputs D5 or D6 to ground.

One can set up a pre amplification gain of the input signal and the amount of samples to be processed.
By pressing the button Capture FFT data, the input signal will be plotted and shown.
  
![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/signal_spectrum.jpg)  
