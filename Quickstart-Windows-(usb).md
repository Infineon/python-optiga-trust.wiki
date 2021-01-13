# Connect OPTIGA Trust
Use any FTDI USB-HID/I2C Converter board to connect OPTIGA Trust via USB to your windows machine.

# Install Python 3.x
Get python here [here](https://www.python.org/downloads/) and install.

# Open windows shell and run:
`pip3 install optigatrust` (should install depency asn1crypto oscrypto )

# Open python shell (goto windows shell and type `python`)
Include OPTIGA Trust python library:

`from optigatrust.rand import *`

Get random bytes from OPTIGA Trust:

`get_random_bytes(8)`

# Be happy
Your output should look something like this (bytes are random)
```
Loaded: liboptigatrust-libusb-win-i686.dll
b'\xfbX\xebS\xb0\xd3\xbfg'
```                                                                                                                                                                                                                                                                                                                                                                                       