[Manual](https://wooshbikes.co.uk/manuals/VLCD5.pdf)
[casainho docs](https://opensourceebikefirmware.bitbucket.io/development_tsdz2/About_Tongsheng_TSDZ2_mid_drive_motors--LCD_-_VLCD5.html) - probably older PCB version

MCU - HR7P194FGL
Main DCDC - [XL7005A ](https://www.lcsc.com/datasheet/lcsc_datasheet_1811081614_XLSEMI-XL7005A_C50848.pdf) - low current - always on
USB / 5V pogo pin secondary DCDC - TPS54160  - switchable by MCU, but usually always on, maybe turns off when >1.5A detected. 
