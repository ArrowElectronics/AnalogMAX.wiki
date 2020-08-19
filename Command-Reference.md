The AnalogMAX-01 interface is not publicly documented but this page describes the command reference for the AnalogMAX-DAQ1, AnalogMAX-DAQ2 and AnalogMAX-DAQ3 products which implement a handler for executing commands. The serial interface speed is based on the USB driver. The serial baud rate setting continues to exist for historical reasons but does not influence the USB transfer rate. The commands consists of a single character in UTF-8 encoding. Each command must be transmitted individually. All data is transmitted in readable ASCII format, and commands are not echoed by the module. 

These commands are recognized by AnalogMAX-DAQ1 and AnalogMAX-DAQ2 since module revision 02:

"**1**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 1</td>

"**2**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 2

"**4**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 4

"**8**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 8

<br/>

These commands are recognized by AnalogMAX-DQA3 in every module revision:  

"**0**" &nbsp;&nbsp; Deactivates the pre-amplifier

"**1**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 0.25

"**2**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 0.5

"**3**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 1

"**4**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 2

"**5**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 4

"**6**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 8

"**8**" &nbsp;&nbsp; Sets the pre-amplification of the ADC's input to 16

<br/>

These commands are recognized by every module:

"**t**" &nbsp;&nbsp; The ADC measures 1 mega samples and saves the values into its SD-RAM

"**x**" &nbsp;&nbsp; Instead of ADC values, the value "12345" is stored 1M times into its SD-RAM, values are transmitted via ".", "+" and "*"

"**y**" &nbsp;&nbsp; Instead of ADC value, hexadecimal values, in ascending order, are generated and stored into the SD-RAM,the values are transmitted in via "." ,  "+" and "*"

<br/>

"**z**" &nbsp;&nbsp; The value "12345" is generated and direct transmitted 256 times

"**r**" &nbsp;&nbsp; The ADC measure once and transmits this value

<br/>

"**.**" &nbsp; &nbsp; A single value of stored ADC or generated measurement is transmitted

"**+**"&nbsp;&nbsp; 128 values of stored ADC or generated measurements are transmitted

"**\***" &nbsp; &nbsp;16 kbit values of stored ADC or generated measurements are transmitted

<br/>

"**?**" &nbsp;&nbsp; The module returns its ID:  
  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; TEI0015 with ADC AD4003 / 2 MSps returns "1"  
  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; TEI0016-0x-08-C8A with ADC ADAQ7988 / 0.5 MSps returns "2"  
  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; TEI0016-0x-08-C8B with ADC ADAQ7980 / 1 MSps returns "3"  
  &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; TEI0023A with ADC AD4003 / 2 MSps returns "4" 


"**F**" &nbsp;&nbsp; The module activates a square wave signal,  
 &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; frequency = 10 kHz and  amplitude is +3,3 V / ground  
 &nbsp;&nbsp; &nbsp;&nbsp; &nbsp;&nbsp; the signal is accessible on the pads  
 &nbsp;&nbsp; &nbsp;&nbsp;  &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; - D5 in normal mode and  
 &nbsp;&nbsp; &nbsp;&nbsp;  &nbsp;&nbsp; &nbsp;&nbsp;&nbsp; - D6 in time inverted mode  

"**f**" &nbsp;&nbsp; Deactivation of the square wave signal




<h3>Communicating with module:</h3>  
<p>To communicate with the module, a serial comport port with a speed set to <strong>115200</strong> bits needs to be opened.<br/>Commands consists of a single <strong>character</strong> in <strong>UTF-8</strong> encoding.<br/>It is good practice to communication with the module following these steps:</p> 
 
<ul>
<li>Open a serial comport</li>
<li>Clear the PCs serial comport input buffer of the opened comport</li>
<li>Send the desired commands, each one in a single write operation to the comport</li>
<li>Close the serial comport as soon as possible</li>
</ul>

<p>These steps apply also for read operations.</p>

<h3>Using the ADC for high speed consecutive measurements</h3>
<p>The module provides a method to gather highly accurate consecutive ADC measurements in a single event.<br/>In this mode of operation, one mega sample of ADC values are performed and stored inside the modules SD-RAM.</p>
<p>The following step should be taken in this mode:</p>
<ul>
<li>Open a serial comport</li>
<li>For TEI0015 and TEI0016: &nbsp;&nbsp; Send the command "1", "2", "4" or "8" for the ADC pre-amplification of 1, 2, 4, 8 <br/>
For TEI0023: &nbsp;&nbsp; Send the command "1", "2", "3", "4", "5", "6" or "7" for the ADC pre-amplification of 0.25, 0.5, 1, 2, 4, 8 and 16</li>
<li>Send the command &quot;t&quot; to trigger the consecutive measurement. <br/>(The module always measures 1 MSample of data into its SD-RAM)</li><li>Clear the PCs serial comport input buffer of the opened comport</li><li>Send the command &quot;+&quot; or &quot;*&quot;to the module, it then transmits 128 or&nbsp;16384 Samples of ADC values</li>
<li>Read the amount of ADC values in one chunk of 128 or 16384 samples from the PCs serial input buffer<br/>(Otherwise there is a high possibility of a misalignment of nibbles)</li>
<li>Repeat the reading of chunks to a maximum of 1 mega sample</li>
<li>Close the comport</li>
</ul>

<p>After a trigger event, the one mega sample of data is stored until your retrigger. So processing the data can<br/>be done for each chunk individually or the whole one mega sample.</p>
<p>Information to convert the RAW ADC data into standard integer values.</p>

<h4>Module TEI0015 - AD4003BCPZ-RL7</h4><p>Resolution: 18-bit in 5 nibbles<br/>Maximum sampling rate: 2 MSPS</p>
<p>Order of Values:</p>
<div class="table-wrap">
<table class="wrapped confluenceTable">
<colgroup><col/>
<col/><col/>
<col/><col/>
<col/></colgroup>
<tbody>
<tr>
<th class="confluenceTh"><br/></th>
<th class="confluenceTh">Hex</th>
<th colspan="1" class="confluenceTh">Dec</th>
<th class="confluenceTh"><br/></th>
<th colspan="1" class="confluenceTh">Hex</th>
<th colspan="1" class="confluenceTh">Dec</th>
</tr>
<tr>
<td class="confluenceTd">Mid scale</td>
<td class="confluenceTd">0x00000</td>
<td colspan="1" class="confluenceTd">0</td>
<td class="confluenceTd"><br/></td>
<td colspan="1" class="confluenceTd"><br/></td>
<td colspan="1" class="confluenceTd"><br/></td>
</tr>
<tr>
<td colspan="1" class="confluenceTd">Positive 1 LSB</td>
<td colspan="1" class="confluenceTd">0<span>x00001</span></td>
<td colspan="1" class="confluenceTd">1</td>
<td colspan="1" class="confluenceTd">to full scale -1 LSB</td>
<td colspan="1" class="confluenceTd">0x1ffff</td>
<td colspan="1" class="confluenceTd">131071</td>
</tr>
<tr>
<td class="confluenceTd">Negative full scale</td>
<td class="confluenceTd"><span>0x20000</span></td>
<td colspan="1" class="confluenceTd">131072</td>
<td class="confluenceTd">to -1 LSB</td>
<td colspan="1" class="confluenceTd"><span>0x3FFFF</span></td>
<td colspan="1" class="confluenceTd">262143</td>
</tr>
</tbody>
</table>
</div>

<p>The layout of the ADC circuit is further described in the Analog Devices circuit note <a href="https://www.analog.com/media/en/reference-design-documentation/reference-designs/CN0385.pdf" class="external-link">CN-0385</a>.</p>

<h4>Module TEI0016 - ADAQ7988 / ADAQ7980</h4>
<p>Resolution: 16-bit in 4 nibbles<br/>Maximum sampling rate: 0.5 MSps / 1 MSps</p><p>Order of Values:</p>
<div class="table-wrap">
<table class="wrapped confluenceTable">
<colgroup><col/><col/><col/><col/><col/><col/></colgroup>
<tbody>
<tr>
<th class="confluenceTh"><br/></th>
<th class="confluenceTh">Hex</th>
<th colspan="1" class="confluenceTh">Dec</th>
<th class="confluenceTh"><br/></th>
<th colspan="1" class="confluenceTh">Hex</th>
<th colspan="1" class="confluenceTh">Dec</th>
</tr>
<tr>
<td class="confluenceTd">Negative full scale is</td>
<td class="confluenceTd">0x0000</td>
<td colspan="1" class="confluenceTd">0</td>
<td class="confluenceTd">to -1 LSB</td>
<td colspan="1" class="confluenceTd">0x7fff</td>
<td colspan="1" class="confluenceTd">32767</td>
</tr>
<tr>
<td colspan="1" class="confluenceTd">Mid scale is</td>
<td colspan="1" class="confluenceTd"><span>0x8000 </span></td>
<td colspan="1" class="confluenceTd">32768</td>
<td colspan="1" class="confluenceTd"><br/></td>
<td colspan="1" class="confluenceTd"><br/></td>
<td colspan="1" class="confluenceTd"><br/></td>
</tr>
<tr>
<td class="confluenceTd">Positive 1 LSB</td>
<td class="confluenceTd"><span>0x8001</span></td>
<td colspan="1" class="confluenceTd">32769</td>
<td class="confluenceTd">to full scale</td>
<td colspan="1" class="confluenceTd"><span>0xffff</span></td>
<td colspan="1" class="confluenceTd">65536</td>
</tr>
</tbody>
</table>
</div>

<p>The layout of the ADC circuit is further described in the Analog Devices circuit note <a href="https://www.analog.com/media/en/reference-design-documentation/reference-designs/CN0393.pdf" class="external-link">CN-0393</a>.</p></div></p>


#### Module TEI0023 - ADAQ4003BBCZ  

Resolution: 18-bit in 5 nibbles  
Maximum sampling rate: 2 MSPS  

Order of Values:  

|    |  Hex  |  Dec  |   |  Hex   |   Dec  |
|----|-------|-------|---|--------|--------|
| Mid scale | 0x00000 |	0 |  |  |  |
| Positive 1 LSB  | 0x00001 | 1	| to full scale -1 LSB | 0x1ffff | 131071 |
| Negative full scale |	0x20000	| 131072 | to -1 LSB |	0x3FFFF | 262143 |


