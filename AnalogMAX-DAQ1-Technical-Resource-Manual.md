# Overview  

The Trenz Electronic TEI0015 is a commercial-grade, low cost and small size module integrated with Intel® MAX 10.  Intel MAX 10 devices are the ideal solution for system management, I/O expansion, communication control planes, industrial, automotive, and consumer applications.  

Refer to <http://trenz.org/tei0015-info> for the current online version of this manual and other available documentation.  

### Key Features  
* Intel® MAX 10 Commercial [10M08SAU169C8G]  
    * Package: UBGA-169  
    * Speed Grade: C8 (Slowest)
    * Temperature: 0°C to 85°C  
    * Package compatible device 10M02...10M16 as assembly variant on request possible  
* SDRAM Memory up to 64Mb, 166MHz  
* Dual High Speed USB to Multipurpose UART/FIFO IC  
* 64 Mb Quad SPI Flash  
* 4Kb EEPROM Memory  
* 8x User LED  
* Micro USB2 Receptacle 90  
* 18 Bit 2MSPS Analog to Digital Converter  
* 2x SMA Female Connector  
* I/O interface: 23x GPIO  
* Power Supply:  
    * 5V  
* Dimension: 86.5mm x 25mm  
* Others:  
    * Instrumentation Amplifier  
    * Differential Amplifier  
    * Operational Amplifier  

### Block Daigram  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0015_TRM_BD.png)  

### Main Components  
  
![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0015_TRM_main_components.png)  

**TEI0015 main components**  

1. SMA Connector, J5...6  
1. Amplifier, U12 - U14 - U6  
1. Series Voltage Reference, U8  
1. Analog to Digital Converter, U15    
1. Voltage Regulator, U10 - U13 - U16  
1. Switching Voltage Regulator, U11 - U4  
1. SDRAM Memory, U2  
1. Intel® MAX 10, U1  
1. SPI Flash Memory, U5  
1. 12.00 MHz MEMS oscillator, U7  
1. FTDI USB2 to JTAG/UART adapter, U3  
1. User LEDs, D2...9  
1. FTDI configuration EEPROM, U9  
1. Configuration/Status LED (Red) , D10  
1. Power-on LED (Green), D1  
1. Push button, S1...2  
1. Micro USB Connector, J9  
1. 1x14 pin header, J2 (Not assembled)  
1. 1x6 pin header, J4 (Not assembled)  
1. 1x4 Header, J3 (Not assembled)  
1. 1x14 pin header, J1 (Not assembled)  

### Initial Delivery State  

 Storage device name | Content | Notes 
:--------------------|:--------|:------
 Quad SPI Flash      | Not Programmed	|  
 EEPROM | Programmed | FTDI configuration |
 SDRAM	| Not Programmed |  

  