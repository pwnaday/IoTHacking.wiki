I. ASUS TEW-827DRU/A Router
# ![ASUS TEW-827DRU/A Router](https://images-na.ssl-images-amazon.com/images/I/711d1Usbj-L._AC_SL1500_.jpg)
## 1. Schematic
### To connect to the router over serial console, connect a USB UART adapter to the device according to the following schematics:
![](https://i.imgur.com/TOVqhiU.png)
![](https://i.imgur.com/D8LzU5A.jpg)
![](https://i.imgur.com/QkzwuiN.jpg)
![](https://i.imgur.com/tWhc8E4.jpg)
### To be clear, the UART pins on the router's pcb are ordered as such:
### _
###   o RX
###   o TX
###   o GND
###   o VCC
### V
## 2. Connecting to serial console
### Clone the repository and make sure UART.c/UART.h are configured to connect to the device. Run make to build the binary. A root shell should launch automatically.
## 3. Troubleshooting
### If the console displays garbage values, you probably didn't ground the circuit properly..
