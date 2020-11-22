```
import smbus # i2c library
import time
# i2c channel number
I2C_CH=1

# BH1750 address
BH1750_DEV_ADDR=0x23


CONT_H_RES_MODE = 0X10
CONT_H_RES_MODE2 = 0X11
CONT_L_RES_MODE = 0X13
ONETIME_H_RES_MODE = 0X20
ONETIME_H_RES_MODE2 = 0X21
ONETIME_L_RES_MODE = 0X23

# create i2c channel library
i2c=smbus.SMBus(I2C_CH)
# read 2BYTE as CONT_HRES_MODE
time.sleep(1)

while 1:
    try:
        luxBytes = i2c.read_i2c_block_data(BH1750_DEV_ADDR, CONT_H_RES_MODE, 2)
    # type conversion BYTE to INT
        lux=int.from_bytes(luxBytes, byteorder='big')

        print('{0} lux'.format(lux))
        time.sleep(1)
    except IOError:
         print("IOERROR!")
         pass
```