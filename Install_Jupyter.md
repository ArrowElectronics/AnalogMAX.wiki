This page explains how to install the components necessary to run the PC GUI software for the Evaluation Kits.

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
The first image shows how to launch the Anaconda Command Prompt. The second image shows how to install pyserial.

<img src="https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/anaconda_prompt_launch.jpg" alt="prompt" width="300">
<img src="https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/anaconda_pyserial_install.jpg" alt="prompt" width="400">

## Downloading the Jupyter Demos
Download the file that corresponds to your Evaluation Kit.
* [AnalogMAX-01](../blob/master/GUI_software/AnalogMAX-01_TEI0010_Jupyter_demos_2020-02-25.zip)
* [AnalogMAX-DAQ1](../blob/master/GUI_software/AnalogMAX-DAQ1_TEI0015-0x-08-C8A_Jupyter-ADC-demo_V2.1_quartus18.1_20191023.zip)
* [AnalogMAX-DAQ2](../blob/master/GUI_software/AnalogMAX-DAQ2_TEI0016-0x-08-C8B_Jupyter-ADC-demo_V2.1_quartus18.1_20191023.zip)  
* [AnalogMAX-DAQ3](../blob/master/GUI_software/AnalogMAX-DAQ3_TEI0023-0x-08-C8B_Jupyter-ADC-demo_V3.0_quartus18.1_20200305.zip)


## Making the demos accessible for Jupyter
The Jupyter Windows application has access to the Windows _user_ folder. It is convenient to create a folder named **arrow_demos** in which you can place the Jupyter files. The path will look similar to this:

C:\users\your_username\arrow_demos

After downloading the file, unzip it and copy the contents to the **arrow_demos** folder. The software is now ready for use.

## Next Step:
Click [here](Setup_Jupyter) to setup and configure Jupyter in order to run demos.