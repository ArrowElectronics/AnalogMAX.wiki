Anion: try putting these into a two column table. See this page for the original:
https://wiki.trenz-electronic.de/display/PD/TEI0015+-+Communication+Interface+and+Commands


The AnalogMAX-DAQ1 and AnalogMAX-DAQ2 modules implement a handler for executing commands. The serial interface speed is based on the USB driver. The serial baud rate setting continues to exist for historical reasons but does not influence the USB transfer rate. The commands consists of a single character in UTF-8 encoding. Each command must be transmitted individually.  

These commands apply since module revision 02.
<table border="0">
  <tr style="border:none!important;">
    <th style="border:none!important;">Month</th>
    <th style="border:none!important;">Savings</th>
  </tr>
  <tr style="border:none!important;">
    <td style="border:none!important;">January</td>
    <td style="border:none!important;">$100</td>
  </tr>
  <tr style="border:none!important;">
    <td style="border:none!important;">February</td>
    <td style="border:none!important;">$80</td>
  </tr>
</table>

<table border="0">
<tr border="0">
<td border="0">"**1**" &nbsp;&nbsp;</td><td border="0"> Sets the pre-amplification of the ADC's input to 1</td>
</tr>
<tr border="0">
<td border="0">"**2**" &nbsp;&nbsp;</td><td border="0"> Sets the pre-amplification of the ADC's input to 2</td>
</tr>
</table>

"**1**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 1</td>

"**2**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 2

"**4**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 4

"**8**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 8

<br/>

"**t**" &nbsp;&nbsp; The ADC measures 1 mega samples and saves the values into its SD-RAM

"**x**" &nbsp;&nbsp; Instead of ADC values, the value "12345" is stored 1M times into its SD-RAM, values are transmitted via ".", "+" and "*"

"**y**" &nbsp;&nbsp; Instead of ADC value, hexadecimal values, in ascending order, are generated and stored into the SD-RAM,
        the values are transmitted in via "." ,  "+" and "*"

<br/>

"z" &nbsp;&nbsp; The value "12345" is generated and direct transmitted 256 times

"r" &nbsp;&nbsp; The ADC measure once and transmits this value

<br/>

"." &nbsp;&nbsp; A single value of stored ADC or generated measurement is transmitted

"+" &nbsp;&nbsp; 128 values of stored ADC or generated measurements are transmitted

"*" &nbsp;&nbsp; 16 kbit values of stored ADC or generated measurements are transmitted

<br/>

"?" &nbsp;&nbsp; The module returns its ID:
               TEI0015 with ADC AD4003 / 2 MSps returns "1"
               TEI0016 with ADC ADAQ7988 / 0.5 MSps returns "2"
               TEI0016 with ADC ADAQ7980 / 1 MSps returns "3"


"F"   The module activates a square wave signal,
        frequency = 10 kHz and  amplitude is +3,3 V / ground
        the signal is accessible on the pads
               - D5 in normal mode and
               - D6 in time inverted mode

"f"   Deactivation of the square wave signal

