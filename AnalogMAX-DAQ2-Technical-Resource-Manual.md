# Overview  

The Trenz Electronic TEI0016 is a commercial-grade module based on Intel® MAX 10. Intel MAX 10 devices are the ideal solution for system management, I/O expansion, communication control planes, industrial, automotive, and consumer applications.  

Refer to <http://trenz.org/tei0016-info> for the current online version of this manual and other available documentation.  


### Key Features  

* Intel® MAX 10 Commercial [10M08SAU169C8G]  
    * Package: UBGA-169  
    * Speed Grade: C8 (Slowest)  
    * Temperature: 0°C to 85°C  
    * Package compatible device 10M02...10M16 as assembly variant on request possible  
* SDRAM Memory up to 64Mb, 166MHz  
* Dual High Speed USB to Multipurpose UART/FIFO IC
* 64Mb Quad SPI Flash
* 4Kb EEPROM Memory 
* 8x User LED 
* Micro USB2 Receptacle 90
* 16 Bit Analog to Digital Converter with 1 MSPS or 500 kSPS
* 2x SMA Female Connector
* I/O interface: 23x GPIO
* Power Supply:
    * 5V
    * Minimum 1A
* Dimension: 25 mm x 86.5 mm
* Others:
    * Instrumentation Amplifier
    * Differential Amplifier
    * Operational Amplifier  

### Block Diagram  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0016_TRM_BD.png)  


### Main Components  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0016_TRM_main_components.png)  

**TEI0016 main components**
1. SMA Connector, J5...6
1. Amplifier, U12
1. Analog to Digital Converter, U6
1. Voltage Reference, U8
1. Voltage Regulator, U10 - U13 - U16
1. Switching Voltage Regulator, U11 - U4
1. SDRAM Memory, U2
1. Intel® MAX 10, U1
1. SPI Flash Memory, U5
1. 12.00 MHz MEMS oscillator, U7
1. FTDI USB2 to JTAG/UART adapter, U3
1. User LEDs, D2...9
1. 4Kb EEPROM, U9
1. Configuration LED (Red) , D10
1. Power-on LED (Green), D1
1. Push button, S1...2
1. Micro USB2 Receptacle, J9
1. 1x14 pin header, J2 (Not assembled)
1. 1x6 pin header, J4 (Not assembled)
1. Jumper, J3
1. 1x14 pin header, J1 (Not assembled)  

### Initial Delivery State  

| Storage device name | Content | Notes |
|---------------------|---------|-------|
| Quad SPI Flash      | Not Programmed	|  |
| EEPROM | Programmed | FTDI configuration |
| SDRAM	| Not Programmed |  |  
  
**Table:** Initial delivery state of programmable devices on the module  

### Configuration Signals  

The FPGA configuration for Intel MAX 10 FPGAs can be stored through JTAG interface either in external configuration device (QSPI flash memory U5) or on the FPGA itself since the Intel MAX 10 FPGA offers non-volatile memory on chip. The FPGA configuration is loaded from the non-volatile memory when the board is powered up.  

To configure the FPGA directly, the JTAG interface can be used to configure the FPGA volatile, means the configuration is lost after power off.  

Reset process must be done by pressing push button S1.  

| Signal | Push Button | Pin Header | Note |
|--------|-------------|------------|------|
| RESET  | S1          | J2         | Connected to nCONFIG |  

**Table:** Reset process  


# Signals, Interfaces and Pins  

### I/Os on Pin Headers and Connectors  

<table>
     <tr>
         <th> FPGA Bank </th>
         <th> Connector Designator </th>
         <th> I/O Signal Count </th>
         <th> Voltage Level </th>
         <th> Notes </th>
     </tr>
     <tr>
         <td> Bank 1A </td>
         <td> J1 </td>
         <td> 7 </td>
         <td> 3.3V </td>
         <td> AIN0...6 </td>
     </tr>
     <tr>
         <td> Bank 1B </td>
         <td> J4 </td>
         <td> 5 </td>
         <td> 3.3V </td>
         <td> JTAG interface </td>
     </tr>
     <tr>
         <td> Bank 2 </td>
         <td> J1 </td>
         <td> 4 </td>
         <td> 3.3V </td>
         <td> DIO2...5 </td>
     </tr>
     <tr>
        <td rowspan="2"> Bank 5 </td>
        <td> J2 </td>
        <td> 9 </td>
        <td> 3.3V </td>
        <td> DIO6...14 </td>
    </tr>
    <tr>
        <td> J1	</td>
        <td> 2 </td>
        <td> 3.3V </td>
        <td> DIO0...1 </td>
    </tr>
    <tr>
       <td> Bank 8 </td>
       <td> J2 </td>
       <td> 1 </td>
       <td> 3.3V </td>
       <td> RESET </td>
    </tr>
</table>

**Table:** General I/Os to Pin Headers and connectors information  