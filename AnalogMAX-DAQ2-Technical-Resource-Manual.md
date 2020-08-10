# Overview  

The Trenz Electronic TEI0016 is a commercial-grade module based on Intel<sup>®</sup> MAX<sup>®</sup> 10. Intel<sup>®</sup> MAX<sup>®</sup> 10 devices are the ideal solution for system management, I/O expansion, communication control planes, industrial, automotive, and consumer applications.  

Refer to <http://trenz.org/tei0016-info> for the current online version of this manual and other available documentation.  


### Key Features  

* Intel<sup>®</sup> MAX<sup>®</sup> 10 Commercial [10M08SAU169C8G]  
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

1. SMA Connector, J5...6
1. Amplifier, U12
1. Analog to Digital Converter, U6
1. Voltage Reference, U8
1. Voltage Regulator, U10 - U13 - U16
1. Switching Voltage Regulator, U11 - U4
1. SDRAM Memory, U2
1. Intel<sup>®</sup> MAX<sup>®</sup> 10, U1
1. SPI Flash Memory, U5
1. 12.00 MHz MEMS oscillator, U7
1. FTDI USB2 to JTAG/UART adapter, U3
1. User LEDs, D2...9
1. 4Kb EEPROM, U9
1. Configuration LED (Red), D10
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
  
**Table: Initial delivery state of programmable devices on the module**  

### Configuration Signals  

The FPGA configuration for Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGAs can be stored through JTAG interface either in external configuration device (QSPI flash memory U5) or on the FPGA itself since the Intel<sup>®</sup> MAX<sup>®</sup> 10 FPGA offers non-volatile memory on chip. The FPGA configuration is loaded from the non-volatile memory when the board is powered up.  

To configure the FPGA directly, the JTAG interface can be used to configure the FPGA volatile, means the configuration is lost after power off.  

Reset process must be done by pressing push button S1.  

| Signal | Push Button | Pin Header | Note |
|--------|-------------|------------|------|
| RESET  | S1          | J2         | Connected to nCONFIG |  

**Table: Reset process**  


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
        <td rowspan="4"> Bank 2 </td>
        <td> 4 </td>
        <td> 1x14 Pin header, J1 </td>
        <td> D2...5 </td>
    </tr>
    <tr>
        <td> 5 </td>
        <td> A2D, U15 </td>
        <td> ADC_EN, ADC_SDI, ADC_SDO, ADC_SCK, ADC_CNV </td>
    </tr>
    <tr>
        <td> 1 </td>
        <td> 12MHz Oscillator, U7 </td>
        <td> CLK12M </td>
    </tr>
    <tr>
        <td> 2 </td>
        <td> Amplifier, U12 </td>
        <td> nIAMP_A0, nIAMP_A1 </td>
    </tr>
    <tr>
       <td> Bank 3 </td>
       <td> 22 </td>
       <td> SDRAM, U2 </td>
       <td> RAM_ADDR_CMD </td>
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
       <td rowspan="3"> Bank 6 </td>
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
       <td rowspan="5"> Bank 8 </td>
       <td> 8 </td>
       <td> User Red LEDs, D2...9 </td>
       <td> LED0...7 </td>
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
| VBUS | USB_VBUS | |
| D+ | FTDI U3, DP pin | |
| D- | FTDI U3, DM pin | |  

**Table: Micro USB-2 connector pins**  


### JTAG Interface  

JTAG access to the TEI0016 SoM through pin header connector J4.  

| JTAG Signal | Pin Header Connector | Note |
|-------------|----------------------|------|
| TMS	      | J4-6 |  |
| TDI         | J4-5 |  |
| TDO         | J4-4 |  |
| TCK	      | J4-3 |  |
| JTAG_EN     | J4-2 | Pulled-up to 3.3V |  

**Table: JTAG pins connection**  


# On-board Peripherals  

| Chip/Interface | Designator | Notes |
|----------------|------------|-------|
| SDRAM	| U2 |  |
| FTDI FT2232H | U3 | JTAG/UART Adapter |
| SPI Flash | U5 |  |
| EEPROM | U9 |  |
| Oscillator | U7 | 12 MHz clock source |
| ADC |	U12, U14 | Analog to Digital Converter |
| 8x User LEDs | D2...9 | Red LEDs |
| Push Buttons | S1...2	|  |  

**Table: On board peripherals**  

### SDRAM  

TEI0016 is equipped with a Winbond 64 MBit (8 MByte) SDRAM chip in standard configuration, variants with 256 Mbit (32 MByte) memory density are also available. The SDRAM chip is connected to the FPGA bank 3 and 6 via 16-bit memory interface with 166MHz clock frequency and CL3 CAS latency.  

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

The FTDI chip U3 converts signals from USB2 to a variety of standard serial and parallel interfaces. Refer to the FTDI [data sheet](http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT2232H.pdf) to get information about the capacity of the FT2232H chip.FTDI FT2232H chip is used in MPPSE mode for JTAG, 6 I/O's of Channel B are routed to FPGA bank 8 of the FPGA SoC and are usable for example as GPIOs, UART or other standard interfaces.  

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
</table>

**Table: FTDI chip interfaces and pins**  


### SPI Flash  

On-board serial configuration memory (U5) is provided by Winbond with 64 MBit (8 MByte) storage capacity. This non volatile memory is used to store initial FPGA configuration via JTAG interface. The memory is connected to FPGA bank 8 via SPI interface.  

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

The boards with article nuber - TEI0016-03-08-C8A - are equipped with the Analog DevicesADC - ADAQ7988BCCZ - 16-bit 500kSPS, boards wit article number TEI0016-03-08-C8B are equipped with the Analog Devices ADC - ADAQ7980BCCZ - 16-bit 1.0MSPS.  

The ADC can be distinguished via its part code:  

   * TEI0016-03-08-C8A: ADAQ7988BCCZ - 16-bit 500kSPS - starts with Y6H  
   * TEI0016-03-08-C8B: ADAQ7980BCCZ - 16-bit 1.0MSPS - starts with Y6F  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0016_part_code_variants.png)  

**Figure: TEI0016 part code variants**  

| Pins | Connected to | Notes |
|------|--------------|-------|
| IN+  | U8, VOUT | VREF_ADC |
| IN- |	U12, VOUT | |
| SDI |	Bank 2, ADC_SDI	| |
| SDO |	Bank 2, ADC_SDO	| |
| SCK |	Bank 2, ADC_SCK	| |
| CNV | Bank 2, ADC_CNV | |

**Table: ADC converter interface and pins**  

### LEDs  

| Designator | Color | Connected to | Active Level | Note |
|------------|-------|--------------|--------------|------|
| D2...9 | Red | LED1...8 | Active High | User LEDs |
| D10 |	Red | CONF_DONE | Active Low | Configuration DONE LED |
| D1 | Green | 3.3V Power Rail | Active High | After power on it will be on |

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
| Microchip MEMS Oscillator, U7	| CLK12M | 12.00 MHz | Connected to FTDI FT2232 U3, pin 3. <br/> Connected to FPGA SoC bank 2, pin H6. |  

**Table: Oscillators**  

# Power and Power-On Sequence  

### Power Supply  

To power-up the module, power supply with minimum current capability of 1A is recommended.  

### Power Consumption  

| FPGA | Typical Current |
|------|-----------------|
|Intel<sup>®</sup> MAX<sup>®</sup> 10 10M08 FPGA SoC | TBD* |  

**Table: Power Consumption**  

    

### Power Distribution Dependencies  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0016_TRM_Power_distribution.png)  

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
| CH1-, CH1+ | Analog input voltage on amplifier U12 pin 1, 10 | -30 | 30 | V | AD8251 datasheet |
| T_STG | Storage Temperature |	-40 | +85 | °C | |

**Table: Absolute maximum ratings**  

### Recommended Operating Conditions  

Operating temperature range depends also on customer design and cooling solution. Please contact us for options.  

| Symbols | Min | Max |	Unit | Reference Document |
|---------|-----|-----|------|--------------------|
| VIN supply voltage (5.0V nominal) | 4.75 | 5.25 | V | |
| Analog input voltage on amplifier U12 pin 1 (CH1-), 10 (CH1+) | -10 | 10 | V | |
| T_OP | 0 | +70 | °C |	W9864G6JT-6 datasheet |

**Table: Recommended operating conditions**  


### Physical Dimensions  

Module size: 86.5 mm × 25 mm.  Please download the assembly diagram for exact numbers.  

PCB thickness: 1.22 mm.  

![](https://github.com/ArrowElectronics/AnalogMAX/blob/master/images/TEI0016_TRM_Physical_Dimensions.png)  

