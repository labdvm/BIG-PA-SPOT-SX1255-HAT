# BIG-PA-SPOT-SX1255-HAT
This is upgraded "Little PA" board with better RF-PA chip with more RF power
- V1.5 refreshed
- Added 1A fuse for the USB-C.
- Changed mosfets BSS84 with DMP1045U for better Rds(on) on the 3.3V
- Changed the R41 from 62R to 47R for better Iref (TQP7M9106)
- The L2,L3,L4,L5,L6 must be "wirewound" for better Q factor.
- 40pin (2x20) RPI connector must be with long legs (do not use standard connector) !
- The capacitors from the 100pF and below must be with 1% tolerance or better.
- You can use custom made heatsink for the PA, the max. heatsink dimension is 44mm x 27mm.
- Use M2 brass with 3mm height for the heatsink mounting and 21~24W/mK 4mm thermal pad for the RF chip.
- The heatsink and cooler fan are mandatory !
- For the USB-C power supply do not use Smart chargers, use simple power supply 5V/2A !

- SAW Bandpass filter:
- RX, TA0665A (https://www.aliexpress.com/item/1005011831789075.html?pdp_ext_f=%7B%22sku_id%22%3A%2212000056730460079%22%7D&sourceType=1&spm=a2g0o.wish-manage-home.0.0)

- Z32IT


You can order from here:

<a href="https://www.pcbway.com/project/shareproject/BIG_PA_SPOT_SX1255_HAT_dd64679f.html"><img src="https://www.pcbway.com/project/img/images/frompcbway-1220.png" alt="PCB from PCBWay" /></a>
