This page explains how to install the components necessary to run the PC GUI software for the AnalogMAX-DAQ1 and AnalogMAX-DAQ2 Evaluation Kits.

## Installation of Jupyter Environment and Anaconda Python Distribution
The simplest way to install Jupyter is accomplished though the installation of Anaconda. This may install more than is needed but is a simple way to install nearly all requirements in one step. Download and install Anaconda [here](https://docs.anaconda.com/anaconda/install/windows/).

If the installer offers you the installation of optional applications, just skip those, they are
not needed to run the demos or edit their code.

## Installation of Pyserial
At least with Anaconda installation on Windows, pyserial (python serial port support library) is not
included and has to be installed. This can be done from the Anaconda command prompt. To open the
Anaconda command prompt, just press the windows key, type Anaconda prompt and open it. Enter

**conda install -c anaconda pyserial**

into the command prompt an press enter. This starts the search for software dependencies of pyserial,
you are asked to confirm the installation, to proceed press Y.  
The console shows a message when pyserial is installed and thereafter the console is no longer needed
and can be closed.

## Making the demos accessible for Jupyter
Depending on the type of board you have, download one of the following demos. The AnalogMAX-DAQ2 may have two file options C8A and C8B which depend on the type of ADC installed on the board. The ADAQ7980 part is installed by default and corresponds to the file with C8B in the file name. In this case you should download that file:
* [AnalogMAX-DAQ1](https://shop.trenz-electronic.de/Download/?path=Trenz_Electronic/Modules_and_Module_Carriers/2.5x8.65/TEI0015/Reference_Design/Jupyter)
* [AnalogMAX-DAQ2](https://shop.trenz-electronic.de/de/Download/?path=Trenz_Electronic/Modules_and_Module_Carriers/2.5x8.65/TEI0016/Reference_Design/Jupyter)


The download is a folder, containing all the necessary files and documents. The **download folder** is compressed into a zip archive and need to be extracted, to be accessible for
Jupyter.  
Jupyter has access to the user folder, so a convenient way is to copy the extracted demo folder
(TEI001X-0x-08-C8A_Jupyter-ADC-demo_Vx.y_quartusxy.z_...) into your users folder, for example:

C:\Users\Username\ **download folder**