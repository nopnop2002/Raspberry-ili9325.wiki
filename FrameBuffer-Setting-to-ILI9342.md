### Vertical writing for RPi         


---

### Horizontal writing for RPi         

---

### Vertical writing for OPi         

sudo modprobe fbtft_device name=flexpfb &#92;   
gpios=reset:6,dc:11,wr:21,cs:12,db00:7,db01:8,db02:9,db03:10,db04:20,db05:200,db06:201,db07:198

sudo modprobe flexfb width=your_tft_width height=your_tft_height buswidth=8 init=&#92;   
-1,0x28,-2,20,&#92;   
-1,0x36,0x08,&#92;   
-1,0x3A,0x55,&#92;   
-1,0x21,&#92;   
-1,0x11,-2,120,&#92;   
-1,0x29,-2,20,&#92;   
-3

---

### Horizontal writing for OPi         

sudo modprobe fbtft_device name=flexpfb rotate=90 &#92;   
gpios=reset:6,dc:11,wr:21,cs:12,db00:7,db01:8,db02:9,db03:10,db04:20,db05:200,db06:201,db07:198

sudo modprobe flexfb width=your_tft_width height=your_tft_height buswidth=8 init=&#92;   
-1,0x28,-2,20,&#92;   
-1,0x36,0x68,&#92;   
-1,0x3A,0x55,&#92;   
-1,0x21,&#92;   
-1,0x11,-2,120,&#92;   
-1,0x29,-2,20,&#92;   
-3

---

OrangePi ZERO + TFT HAT + ILI9342   

![ili9342](https://user-images.githubusercontent.com/6020549/28993658-de4e0920-79f6-11e7-9809-1bca857cd715.JPG)
