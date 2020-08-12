# Overview  

The Trenz Electronic TEI0023 is a commercial-grade, low cost and small size module integrated with Intel<sup>®</sup> MAX<sup>®</sup> 10. Intel<sup>®</sup> MAX<sup>®</sup> 10 devices are the ideal solution for system management, I/O expansion, communication control planes, industrial, automotive, and consumer applications.  

Refer to <http://trenz.org/tei0023-info> for the current online version of this manual and other available documentation.  

### Key Features  
* Intel<sup>®</sup> MAX<sup>®</sup> 10 Commercial [10M08SAU169C8G]  
    * Package: UBGA-169  
    * Speed Grade: C8 (Slowest)
    * Temperature: 0°C to 85°C  
    * Package compatible device 10M02...10M16 as assembly variant on request possible  
* SDRAM Memory up to 64Mb, 166MHz  
* Dual High Speed USB to Multipurpose UART/FIFO IC  
* 64 Mb Quad SPI Flash - Not on all variants    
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
    * Fully-Differential Programmable-Gain Instrumentation Amplifier   

### Block Diagram  

<img src="https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0023_Block-diagram.png" width="686">  


### Main Components  
<img src="https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0023-Main_Components.png" width="686">    


1. SMA Connector, J5...6  
1. Amplifier, U12    
1. Series Voltage Reference, U8  
1. Analog to Digital Converter, U6      
1. Voltage Regulator, U4 - U10 - U13 - U16  
1. Switching Voltage Regulator, U11   
1. SDRAM Memory, U2  
1. Intel<sup>®</sup> MAX<sup>®</sup> 10, U1  
1. SPI Flash Memory, U5  
1. Oscillator, U7 - U19   
1. FTDI USB2 to JTAG/UART adapter, U3  
1. User LEDs, D2...9  
1. FTDI configuration EEPROM, U9  
1. Configuration/Status LED (Red), D10  
1. Power-on LED (Green), D1  
1. Push button, S1...2  
1. Micro USB Connector, J9  
1. 1x14 pin header, J2 (Not assembled)  
1. 1x6 pin header, J4 (Not assembled)  
1. 1x4 Header, J3 (Not assembled)  
1. 1x14 pin header, J1 (Not assembled)  

### Initial Delivery State  

| Storage device name | Content | Notes |
|---------------------|---------|-------|
| Quad SPI Flash      | Not Programmed	|  |
| EEPROM | Programmed | FTDI configuration |
| SDRAM	| Not Programmed |  |  
  
**Table: Initial delivery state of programmable devices on the module**  


### Configuration Signals  

The FPGA configuration for Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGAs can be stored through JTAG interface either in external configuration device (QSPI flash memory U5) or on the FPGA itself since the Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGA offers non-volatile memory on chip. The FPGA configuration is loaded from the non-volatile memory when the board is powered up.  

To configure the FPGA directly, the JTAG interface can be used to configure the FPGA volatile, means the configuration is lost after power off. 

Reset process must be done by pressing push button S1.  

| Signal | Push Button | Pin Header | Note |
|--------|-------------|------------|------|
| RESET  | S1          | J2         | Connected to nCONFIG |  

**Table: Boot process**  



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

**Table: General I/Os to Pin Headers and connectors information**  


### FPGA I/O Banks  

<table>
     <tr>
         <th> FPGA Bank </th>
         <th> I/O Signal Count </th>
         <th> Connected to </th>
         <th> Notes </th>
     </tr>
     <tr>
         <td rowspan="2"> Bank 1A </td>
         <td> 7 </td>
         <td> 1x14 Pin header, J1 </td>
         <td> AIN0...6 </td>
     </tr>
     <tr>
         <td> 1 </td>
         <td> Jumper, J3 </td>
         <td> AIN7 </td>
     </tr>
     <tr>
         <td> Bank 1B </td>
         <td> 5 </td>
         <td> 1x6 Pin header, J4 </td>
         <td> JTAG_EN, TDI, TDO, TMS, TCK </td>
     </tr>
     <tr>
        <td rowspan="6"> Bank 2 </td>
        <td> 1 </td>
        <td> 12MHz Oscillator, U7 </td>
        <td> CLK12M </td>
    </tr>
    <tr>
        <td> 4 </td>
        <td> 1x14 Pin header, J1 </td>
        <td> D2...5 </td>
    </tr>
    <tr>
        <td> 4 </td>
        <td> A2D, U6 </td>
        <td> ADC_SDI, ADC_SDO, ADC_SCK, ADC_CNV </td>
    </tr>
    <tr>
        <td> 3 </td>
        <td> Amplifier, U12 </td>
        <td> AMP_A0, AMP_A1, AMP_A2 </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> A2D, U6 </td>
        <td> ADC_PWR_EN1 </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> 100MHz Oscillator, U19 </td>
        <td> CLK_EN </td>
    </tr>
    <tr>
       <td rowspan="2"> Bank 3 </td>
       <td> 22 </td>
       <td> SDRAM, U2 </td>
       <td> RAM_ADDR_CMD </td>
    </tr>
     <tr>
        <td> 1 </td>
        <td> A2D, U6 </td>
        <td> PDB_AMP </td>
    </tr>
    <tr>
       <td rowspan="3"> Bank 5 </td>
       <td> 9 </td>
       <td> 1x14 Pin header, J2 </td>
       <td> DIO6...14 </td>
    </tr>
    <tr>
        <td> 2 </td>
        <td> 1x14 Pin header, J1 </td>
        <td> DIO0...1 </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> D12_R </td>
        <td> DIO12 </td>
    </tr>
    <tr>
       <td rowspan="4"> Bank 6 </td>
       <td> 16 </td>
       <td> SDRAM, U2 </td>
       <td> DQ0...15 </td>
    </tr>
    <tr>
        <td> 2 </td>
        <td> SDRAM, U2 </td>
        <td> DQM0...1 </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> D11_R </td>
        <td> DIO11 </td>
    </tr>
   <tr>
        <td> 1 </td>
        <td> A2D, U6 </td>
        <td> PDB_REF </td>
    </tr>
    <tr>
       <td rowspan="5"> Bank 8 </td>
       <td> 8 </td>
       <td> User Red LEDs, D2...9 </td>
       <td> LED1...8 </td>
    </tr>
    <tr>
        <td> 6 </td>
        <td> SPI Flash, U5 </td>
        <td> F_CS, F_CKL, F_DI, F_DO, nSTATUS, DEVCLRn </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> Red LED, D10 </td>
        <td> CONF_DONE </td>
    </tr>
    <tr>
        <td> 6 </td>
        <td> FTDI JTAG/UART Adapter, U3 </td>
        <td> BDBUS0...5 </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> Push Button, S2 </td>
        <td> USER_BTN </td>
    </tr>
</table>

**Table: FPGA I/O Banks**  


### Micro-USB2 Connector  

The Micro-USB2 connector J9 provides an interface to access the UART and JTAG functions via FTDI FT2232 chip. The use of this feature requires that USB driver is installed on your host PC.  

| Pins | Connected to |	Note |
|------|--------------|------|
| VBUS | USB_VBUS |  |
| D+   | FTDI FT2232H U3, DP pin |  |
| D-   | FTDI FT2232H U3, DM pin |  |  

**Table: Micro USB-2 connector pins**  


### JTAG Interface  

JTAG access to the TEI0023 FPGA through pin header connector J4.  

| JTAG Signal | Pin Header Connector | Note |
|-------------|----------------------|------|
| TMS	      | J4-6 |  |
| TDI         | J4-5 |  |
| TDO         | J4-4 |  |
| TCK	      | J4-3 |  |
| JTAG_EN     | J4-2 | Pulled-up to 3.3V |  

**Table: JTAG pins connection**  

### Test Points    

| Test Point | Signal | Connected to | Notes |  
|-------------|-------|---------------|------| 
| TP1	      | +1.8 V  |  V_Lin, U13   ↔   A2D, U12 |
| TP2	      | VREF_OUT | V_Lin, U8   ↔   A2D, U6 |
| TP6	      | +14V_A	|  V_Lin, U10   ↔   Amplifier, U12 |  
| TP7	      | -14V_A	|  V_Lin, U10   ↔   Amplifier, U12 | 
| TP8	      | +14.5V	|  V_Switch, U11 / D11   ↔   L6 / V_Lin u10 | 
|TP9	      | -14.5V	|  V_Switch, U11 / L12   ↔   L7 / V_Lin u10 |  
|TP10	      | +5V5_A	|  u16   ↔   V_Lin, U8 / A2D, U12 |   

**Table: Test Points Information**  


# On-board Peripherals  

| Chip/Interface | Designator | Notes |
|----------------|------------|-------|
| [SDRAM](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-SDRAM)	| U2 |  |
| [FTDI FT2232H](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-FTDIFT2232H) | U3 | JTAG/UART Adapter |
| [SPI Flash](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-FTDIFT2232H) | U5 |  |
| [EEPROM](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-EEPROM) | U9 |  |
| [Oscillator](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-clocksources) | U7 | 12 MHz clock source |
| [ADC](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-ADC) |	U12 | Analog to Digital Converter |
| [Push Buttons](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-PushButtons) | S1...2	|  |
| [8x User LEDs](https://wiki.trenz-electronic.de/display/PD/TEI0023+TRM#TEI0023TRM-LEDs) | D2...9 | Red LEDs |  

**Table: On board peripherals**  


### SDRAM  

TEI0023 is equipped with a Winbond 64 MBit (8 MByte) SDRAM chip in standard configuration, variants with 256 Mbit (32 MByte) memory density are also available. The SDRAM chip is connected to the FPGA bank 3 and 6 via 16-bit memory interface with 166MHz clock frequency and CL3 CAS latency.  


<table>
     <tr>
         <th> SDRAM I/O Signals </th>
         <th> Signal Schematic Name </th>
         <th> Connected to </th>
         <th> Notes </th>
     </tr>
     <tr>
         <td> Address inputs </td>
         <td> A0 ... A13 </td>
         <td> bank 3 </td>
         <td> - </td>
     </tr>
     <tr>
         <td> Bank address inputs </td>
         <td> BA0 / BA1 </td>
         <td> bank 3 </td>
         <td> - </td>
     </tr>
     <tr>
         <td> Data input/output </td>
         <td> DQ0 ... DQ15 </td>
         <td> bank 6 </td>
         <td> - </td>
     </tr>
     <tr>
         <td> Data mask </td>
         <td> DQM0 ... DQM1 </td>
         <td> bank 6 </td>
         <td> - </td>
     </tr>
     <tr>
         <td> Clock </td>
         <td> CLK </td>
         <td> bank 3 </td>
         <td> - </td>
     </tr>
     <tr>
         <td rowspan="5"> Control Signals </td>
         <td> CS </td>
         <td> bank 3 </td>
         <td> Chip select </td>
     </tr>
     <tr>
         <td> CKE </td>
         <td> bank 3 </td>
         <td> Clock enable </td>
     </tr>
     <tr>
         <td> RAS </td>
         <td> bank 3 </td>
         <td> Row Address Strobe </td>
     </tr>
     <tr>
         <td> CAS </td>
         <td> bank 3 </td>
         <td> Column Address Strobe </td>
     </tr>
     <tr>
         <td> WE </td>
         <td> bank 3 </td>
         <td> Write Enable </td>
     </tr>
</table>

**Table: SDRAM interface IOs and pins**  


### FTDI FT2232H  

The FTDI chip U3 converts signals from USB2 to a variety of standard serial and parallel interfaces. Refer to the FTDI [data sheet](http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT2232H.pdf) to get information about the capacity of the FT2232H chip. FTDI FT2232H chip is used in MPPSE mode for JTAG, 6 I/O's of Channel B are routed to FPGA bank 8 of the FPGA SoC and are usable for example as GPIOs, UART or other standard interfaces.  

The configuration of FTDI FT2232H chip is pre-programmed on the EEPROM U9.  

<table>
     <tr>
         <th> FTDI Chip U3 Pin </th>
         <th> Signal Schematic Name </th>
         <th> Connected to </th>
         <th> Notes </th>
     </tr>
     <tr>
         <td> ADBUS0 </td>
         <td> TCK </td>
         <td> FPGA bank 1B, pin G2 </td>
         <td rowspan="4"> JTAG interface </td>
     </tr>
     <tr>
         <td> ADBUS1 </td>
         <td> TDI </td>
         <td> FPGA bank 1B, pin F5 </td>
     </tr>
     <tr>
         <td> ADBUS2 </td>
         <td> TDO </td>
         <td> FPGA bank 1B, pin F6 </td>
     </tr>
     <tr>
         <td> ADBUS3 </td>
         <td> TMS </td>
         <td> FPGA bank 1B, pin G1 </td>
     </tr>
     <tr>
         <td> BDBUS0 </td>
         <td> BDBUS0 </td>
         <td> FPGA bank 8, pin A4 </td>
         <td> User configurable </td>
     </tr>
     <tr>
         <td> BDBUS1 </td>
         <td> BDBUS1 </td>
         <td> FPGA bank 8, pin B4 </td>
         <td> User configurable </td>
     </tr>
     <tr>
         <td> BDBUS2 </td>
         <td> BDBUS2 </td>
         <td> FPGA bank 8, pin B5 </td>
         <td> User configurable </td>
     </tr>
     <tr>
         <td> BDBUS3 </td>
         <td> BDBUS3 </td>
         <td> FPGA bank 8, pin A6 </td>
         <td> User configurable </td>
     </tr>
     <tr>
         <td> BDBUS4 </td>
         <td> BDBUS4 </td>
         <td> FPGA bank 8, pin B6 </td>
         <td> User configurable </td>
     </tr>
     <tr>
         <td> BDBUS5 </td>
         <td> BDBUS5 </td>
         <td> FPGA bank 8, pin A7 </td>
         <td> User configurable </td>
     </tr>
  <tr>
         <td> BDBUS6 </td>
         <td> BDBUS6 </td>
         <td> FPGA bank 6, pin C11 </td>
         <td> User configurable </td>
     </tr>
  <tr>
         <td> BDBUS7 </td>
         <td> BDBUS7 </td>
         <td> FPGA bank 3, pin J7 </td>
         <td> User configurable </td>
     </tr>
  <tr>
         <td> BCBUS0 </td>
         <td> BDBUS0 </td>
         <td> FPGA bank 5, pin J9 </td>
         <td> User configurable </td>
     </tr>
   <tr>
         <td> BCBUS1 </td>
         <td> BCBUS1 </td>
         <td> FPGA bank 3, pin K5 </td>
         <td> User configurable </td>
     </tr>
   <tr>
         <td> BCBUS2 </td>
         <td> BCBUS2 </td>
         <td> FPGA bank 3, pin L4 </td>
         <td> User configurable </td>
     </tr>
  <tr>
         <td> BCBUS3 </td>
         <td> BCBUS3 </td>
         <td> FPGA bank 3, pin L5 </td>
         <td> User configurable </td>
     </tr>
  <tr>
         <td> BCBUS4 </td>
         <td> 	BCBUS4 </td>
         <td> FPGA bank 3, pin N12 </td>
         <td> User configurable </td>
     </tr>
</table>

**Table: FTDI chip interfaces and pins**  

### SPI Flash  

On-board serial configuration memory (U5) is provided by Winbond with 64 MBit (8 MByte) storage capacity. This non-volatile memory is used to store initial FPGA configuration via JTAG interface. The memory is connected to FPGA bank 8 via SPI interface.    

| Signal Schematic Name	| Connected to | Notes |
|-----------------------|--------------|-------|
| F_CS | FPGA bank 8, pin B3 | Chip select |
| F_CLK	| FPGA bank 8, pin A3 |	Clock |
| F_DI | FPGA bank 8, pin A2 | Data in / out |
| nSTATUS | FPGA bank 8, pin C4 | Data in / out, configuration dual-purpose pin of FPGA |
| DEVCLRN | FPGA bank 8, pin B9	| Data in / out, configuration dual-purpose pin of FPGA |
| F_DO | FPGA bank 8, pin B2 | Data in / out |  

**Table: Quad SPI Flash memory interface**  


### EEPROM  

The configuration of FTDI FT2232H chip is pre-programmed on the EEPROM U9.  

| Schematic | Connected to | Notes |
|-----------|--------------|-------|
| EECS | FTDI U3, Pin EECS | |
| EECLK | FTDI U3, Pin EECLK |
| EEDATA | FTDI U3, Pin EEDATA |  

**Table: I2C EEPROM interface MIOs and pins**  


### ADC  

The TEI0023 board is equipped with the Analog Devices ADAQ4003BBCZ 18-bit 2MSPS ADC.    

| Pins | Connected to |	Notes |
|------|--------------|-------|
| IN+ | Instrumentation Amplifier U14, VOUT- | |
| IN- | Instrumentation Amplifier U14, VOUT+ | |
| SDI |	FPGA, Bank 2, pin M2, ADC_SDI | |
| SDO |	FPGA, Bank 2, pin M1,  ADC_SDO | |
| SCK | FPGA, Bank 2, pin N3,  ADC_SCK | |
| CNV |	FPGA, bank 2, pin N2, ADC_CNV | |

**Table: A2D converter interface and pins**  

### LEDs  

| Designator | Color | Connected to | Active Level | Note |
|------------|-------|--------------|--------------|------|
| D2...9 | Red | LED1...8 | Active High | User LEDs |
| D10 |	Red | CONF_DONE | Active Low | Configuration DONE LED |
| D1 | Green | 3.3V | Active High | After power on it will be on |

**Table: On-board LEDs**  

### Push Buttons  

| Designator | Connected to | Functionality | Note |
|------------|--------------|---------------|------|
| S1 | RESET | General reset | |
| S2 | USER_BTN | User push button | Connected to FPGA Bank 8 |

**Table: On-board Push Buttons**  


### Clock Sources  

| Clock Source | Schematic Name | Frequency | Note |
|--------------|----------------|-----------|------|
| Microchip MEMS Oscillator, U7	| CLK12M | 12.00 MHz | Connected to FTDI FT2232 U3, pin 3. <br/> Connected to FPGA bank 2, pin H6. |  

**Table: Oscillators**  

# Power and Power-On Sequence  

### Power Supply  

To power-up the module, power supply with minimum current capability of 1A is recommended.  

### Power Consumption  

| FPGA | Typical Current |
|------|-----------------|
|Intel<sup>®</sup> MAX<sup>®</sup> 10 10M08 FPGA SoC | TBD* |  

**Table: Power Consumption**  

 * TBD - To Be Determined

Actual power consumption depends on the FPGA design and ambient temperature.   
  
### Power Distribution Dependencies  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0023_PWR_PD.png)  

**Figure: Power Distribution**  


### Power-On Sequence  

There is no specific or special power-on sequence, just one single power source is needed. After power on the green LED (D1) will be on.  


### Power Rails  

| Power Rail Name | Connector J2 Pin | Connector J9 Pin | Direction | Notes |
|-----------------|------------------|------------------|-----------|-------|
| VIN |	J2-13 |	- | Input | 5 V - Pin Header |
| 3.3V | J2-12 | - | Output | |
| 5V | J2-14 | - | Output | |
| USB_VBUS | - | J9-1 |	Input |	5 V - USB Connector |  

**Table: Module power rails**  


### Bank Voltages  

| Bank | Schematic Name	| Voltage | Notes |
|------|----------------|---------|-------|
| Bank 1A | VCCIO1A | 3.3V | |
| Bank 1B | VCCIO1B | 3.3V | |
| Bank 2  | VCCIO2 | 3.3V | |
| Bank 3  | VCCIO3 | 3.3V | |
| Bank 5  | VCCIO5 | 3.3V | |
| Bank 6  | VCCIO6 | 3.3V | |
| Bank 8  | VCCIO8 | 3.3V | |  

**Table: Intel<sup>®</sup> MAX<sup>®</sup> 10 SoC bank voltages**  


# Technical Specifications  

### Absolute Maximum Ratings  

| Symbols | Description | Min |	Max | Unit | Reference Document |
|---------|-------------|-----|-----|------|--------------------|
| VIN | Supply voltage | 4.75 |	5.25 | V | |
| CH1-, CH1+ | Analog input voltage on amplifier U12 pin 1, 10 | -20 | 20 | V | LTC6373 datasheet |
| T_STG | Storage Temperature |	-65 | +125 | °C | |

**Table: Absolute maximum ratings**  

### Recommended Operating Conditions  

Operating temperature range depends also on customer design and cooling solution. Please contact us for options.  

| Symbols | Min | Max |	Unit | Reference Document |
|---------|-----|-----|------|--------------------|
| VIN supply voltage (5.0V nominal) | 4.75 | 5.25 | V | |
| Analog input voltage on amplifier U12 pin 1 (CH1-), 10 (CH1+) | -10 | 10 | V | LTC6373 datasheet |
| T_OP | 0 | +85 | °C |	10M08SAU169C8G datasheet |

**Table: Recommended operating conditions**  


### Physical Dimensions  

Module size: 25 mm × 86.5 mm. Please download the assembly diagram for exact numbers.  

PCB thickness: 1.598 mm.  

<img src="https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0023_Dimensions.png" width="686">  

