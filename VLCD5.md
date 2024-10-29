* [Manual](https://wooshbikes.co.uk/manuals/VLCD5.pdf)
* [casainho docs](https://opensourceebikefirmware.bitbucket.io/development_tsdz2/About_Tongsheng_TSDZ2_mid_drive_motors--LCD_-_VLCD5.html) - probably older PCB version

* MCU - HR7P194FGL
* Main DCDC - [XL7005A ](https://www.lcsc.com/datasheet/lcsc_datasheet_1811081614_XLSEMI-XL7005A_C50848.pdf) - low current - always on. Also 5V, I think?
* USB / 5V pogo pin secondary DCDC - TPS54160  - switchable by MCU, but usually always on, maybe turns off when >1.5A detected. Set to 5.3V OC. 

![20241029_015058](https://github.com/user-attachments/assets/896a135a-42e7-4697-843b-c02dc30e9457)

R61 (input shunt resistor) heats up quiet a bit if powered from low voltage, e.g. <20V, and phone charging is active. 
![img_20241029_012853](https://github.com/user-attachments/assets/5648ad37-8980-4cbe-8947-d062aecc5243)

USB has its own shunt resistor (R47 = 1ohm) that doesn't heat up much as it's connected to solid grounds on both sides, despite 1W dissipation at 1A charging current.  It also serves as a current limiting resistor for the USB devices (0.7A-1.3A depending on the device). With it shorted the current easily can go to 2A on some devices. It also serves as ADC input for the MCU. It is used to display animated icon when USB is connected and probably also to disable TPS54160 above certain current. 

_For now I shorted it with wires attached to D10 and hopefully I don't burn D4 and L2 when my phone uses 1.6A. TPS54160 itself doesn't heat up too much. The effect is that there is no stupid animation but also no overcurrent protection_