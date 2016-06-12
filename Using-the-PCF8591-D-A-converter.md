## Wiring

The PCF8591 D/converter (henceforth "converter", "board" or module) has four pins. Connect them to the Server/PWM Pi Hat breakout board as follows:

* VCC: breakout 3.3V
* GND: breakout GND
* SCL: breakout SCL
* SDA: breakout SDA

Switch on the Pi. You should now issue the command `sudo i2cdetct -y 1. If the converter is functional you will see a device with address 0x48 in the output. 

## Software