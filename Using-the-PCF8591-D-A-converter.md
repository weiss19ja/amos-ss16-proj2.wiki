## Basic Wiring

The PCF8591 D/converter (henceforth "converter", "board" or module) has four pins. Connect them to the Server/PWM Pi Hat breakout board as follows:

* VCC: breakout 3.3V
* GND: breakout GND
* SCL: breakout SCL
* SDA: breakout SDA

Switch on the Pi. You should now issue the command `sudo i2cdetct -y 1`. If the converter is functional you will see a device with address `0x48` in the output. 

## Testing Functionality

By default, the A/D inputs are wired to components on the board - light sensor, potentiometer etc. This is ideal for testing if the board converter works correctly. Using a screwdriver, turn the potentiometer all the way to the right. Now, save this script and run it:

    #!/usr/bin/env python3
    import smbus as smbus
    DEV_ADDR = 0x48
    bus = smbus.SMBus(1)
    aout = 0
    for a in range(0,4):
        bus.write_byte_data(DEV_ADDR, 0x40 | ((a+1) & 0x03), aout)
        v = bus.read_byte(DEV_ADDR)
        print("value " + str(a) + ": " + str(v))

It prints four readings from the A/D converters. `value 3` should be 255. Now turn the potentiometer all the way in the other direction and execute the script again. The value should have changed to 0. If all this works your PCF8591 is wired correctly and working!

## Connecting the IR sensors

Remove all three jumpers from the A/D board. They connected the on-board sensors to the analog inputs, which we now need for our custom IR sensors. Connect the wire coming from your IR sensor to `AIN0` on the board. 

## Software

We will now use a Python script to obtain the sensor readings. The script also triggers the IR LED next to the sensor. 

It works as follows:
* The LED is turned off.
* A sensor reading of the so called baseline is taken.
* The LED is turned on.
* The distance reading is taken.

Reading the baseline allows us to determine the influence of environmental lighting on our distance readings. 

The complete testing script can be found at [this gist](https://gist.github.com/m-hofmann/6c13a672a8e87fd5c47550513ed21979). The file also contains logic to print the values and calculate a percentage out of the raw sensor readings.

## Results

Sensor readings showed a permanent base measurement of around 20 in a dimly lit room (in a range from 0 to 255). 
Next, percentage values were calculated out of actual sensor readings with the IR LED enabled. These percentages were already made with the baseline being compensated for.

Due to IR light being scattered by the environment, a permanent sensor reading of around 20 % was present. It was therefore decided to use the following rating for distances:
* over 30 %: collision (far)
* over 40 %: collision (medium)
* over 50 %: collision (close)

Note that the values due not follow a logarithmic scale as they probably should. This is due to the fact that there is a strong dependency remaining on the material that is used for IR light reflection:
* Using a piece of aluminum sheet metal, a far collision was detected as soon as the metal was as close as 30 cm.
* Using the author's hand, a far collision was detected as soon as the hand was as close as 10 cm.

In the first case, sensor readings also were strongly depending on the orientation of the metal.

