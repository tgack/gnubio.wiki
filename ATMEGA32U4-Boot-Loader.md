[Home](wiki/)

* **Toolchain**<br/>
> avr-gcc: Version 4.5.3<br/>
> avr-ld: Version 2.20.1.20100303<br/>
> avr-as: Version 2.20.1.20100303<br/>
> avr-objcopy: Version 2.20.1.20100303<br/>
> make: Version 3.81<br/>

* **Flash Memory Usage**<br/>
> 0x0000 ... 0x0003 Reset Vector<br/>
> 0x0090 ... 0x0093 TWI Interrupt vector<br/>
> 0x3700 ... 0x37FF Extended .text segment, 2 pages, (Byte Address = 0x6E00)<br/>
> 0x3800 ... 0x3FFF Bootloader .text segmement, (Byte Addres = 0x7000)<br/>

* **RAM Memory Usage**<br/>
> None<br/>

* **EEPROM**<br/>
> 0x03FC ... 0x03FD Application Reset Interrupt Vector<br/>
> 0x03FE ... 0x03FF TWI Interrupt Vector<br/>

* **Fuses**<br/>
> BODLEVEL: 2V6<br/>
> HWBE: NO<br/>
> OCDEN: NO<br/>
> JTAGEN: YES<br/>
> SPIEN: YES<br/>
> WDTON: NO<br/>
> EESAVE: NO<br/>
> BOOTSZ: 2048W_3800<br/>
> BOOTRST: NO<br/>
> CKDIV8: NO<br/>
> DCOUT: NO<br/>
> SUT_CKSEL: EXTOSC_8MHZ_XX_16KCK_65MS<br/>


* **Fuse Registers**<br/>
> EXTENDED: 0xFB<br/>
> HIGH: 0X99<br/>
> LOW: 0xFF<br/>


