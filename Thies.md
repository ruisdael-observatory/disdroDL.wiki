
# Serial connection details

* ID = 61 (this should be different for each Thies)
* Baud = 9600
* Bits = 8
* Parity = N
* Stop bits = 1
* Communication = Half-duplex, RS-485

* device: `/dev/ttyACM0`


## communication 
To communicate with the Thies the command construction is in the format:

`{ID number}{Command code}{Parameter number as a 5 digit number}{Carriage return}`

To alter the settings on the Thies, firstly it needs to be placed in configuration mode. The command to do this (for an instrument with an ID of 61):

`61KY00001\r`  ie `echo -en "61KY00001\r" > /dev/ttyACM0` 

The Thies will reply:

`!61KY00001/r`

After this the required command can be sent to the instrument. To change the ID for example to 22, the following code can be sent:

`61ID00022\r` ie `echo -en "61ID00022\r" > /dev/ttyACM0` 

After changing the ID, the next command will start with the new ID number. AS an example to request the telegram with the new ID the following command would be used:

`22TR00004\r`

# Debug Serial connection


`echo -en "61KY00001\r" > /dev/ttyACM0 `

`tail -f  /dev/ttyACM0`

# USB Ports

## identify Parsivel and Thies Ports

Parsivel is at /dev/ttyUSB0


`python -m serial.tools.list_ports -v`
```
/dev/ttyACM0        
    desc: USB Single Serial
    hwid: USB VID:PID=1A86:55D3 SER=5586004457 LOCATION=1-1.2:1.0
/dev/ttyAMA0        
    desc: ttyAMA0
    hwid: fe201000.serial
/dev/ttyUSB0        
    desc: FT232R USB UART - FT232R USB UART
    hwid: USB VID:PID=0403:6001 SER=A10KN2XG LOCATION=1-1.3
```

`lspci`

```
00:00.0 PCI bridge: Broadcom Inc. and subsidiaries BCM2711 PCIe Bridge (rev 20)
01:00.0 USB controller: VIA Technologies, Inc. VL805 USB 3.0 Host Controller (rev 01)
```




`lsusb -D /dev/bus/usb/001/003`
```
Device: ID 1a86:55d3 QinHeng Electronics USB Single Serial
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               1.10
  bDeviceClass            2 Communications
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0         8
  idVendor           0x1a86 QinHeng Electronics
  idProduct          0x55d3 
  bcdDevice            4.45
  iManufacturer           0 
  iProduct                2 USB Single Serial
  iSerial                 3 5586004457
```

`lsusb -D /dev/bus/usb/001/004`

```
Device: ID 0403:6001 Future Technology Devices International, Ltd FT232 Serial (UART) IC
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0         8
  idVendor           0x0403 Future Technology Devices International, Ltd
  idProduct          0x6001 FT232 Serial (UART) IC
  bcdDevice            6.00
  iManufacturer           1 FTDI
  iProduct                2 FT232R USB UART
  iSerial                 3 A10KN2XG
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0020
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xa0
```