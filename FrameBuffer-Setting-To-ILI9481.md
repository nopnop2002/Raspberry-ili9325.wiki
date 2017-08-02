### for RPi         

It can't work by ModelB+.   
A reason isn't understood.   

### Vertical writing for OPi         

sudo modprobe fbtft_device name=flexpfb &#92;   
gpios=reset:6,dc:11,wr:21,cs:12,db00:7,db01:8,db02:9,db03:10,db04:20,db05:200,db06:201,db07:198

sudo modprobe flexfb width=your_tft_width height=your_tft_height buswidth=8 init=&#92;   
-1,0x01,-2,5,&#92;   
-1,0xD0,0x07,0x42,0x18,&#92;   
-1,0xD1,0x00,0x07,0x18,&#92;   
-1,0xD2,0x01,0x02,&#92;   
-1,0xC0,0x10,0x3B,0x00,0x02,0x11,&#92;   
-1,0xC5,0x03,&#92;   
-1,0x36,0x38,&#92;   
-1,0x3A,0x55,&#92;   
-1,0x11,-2,120,&#92;   
-1,0x29,-2,20,&#92;   
-3
-3

---

### Horizontal writing for OPi         

sudo modprobe fbtft_device name=flexpfb rotate=90 &#92;   
gpios=reset:6,dc:11,wr:21,cs:12,db00:7,db01:8,db02:9,db03:10,db04:20,db05:200,db06:201,db07:198

sudo modprobe flexfb width=your_tft_width height=your_tft_height buswidth=8 init=&#92;   
-1,0x01,-2,5,&#92;   
-1,0xD0,0x07,0x42,0x18,&#92;   
-1,0xD1,0x00,0x07,0x18,&#92;   
-1,0xD2,0x01,0x02,&#92;   
-1,0xC0,0x10,0x3B,0x00,0x02,0x11,&#92;   
-1,0xC5,0x03,&#92;   
-1,0x36,0x58,&#92;   
-1,0x3A,0x55,&#92;   
-1,0x11,-2,120,&#92;   
-1,0x29,-2,20,&#92;   
-3

---

OrangePi Lite + TFT HAT + ILI9481

![opi-tft-hat-8](https://user-images.githubusercontent.com/6020549/28571104-45a091b6-717c-11e7-880b-d4b50520f8e0.JPG)
