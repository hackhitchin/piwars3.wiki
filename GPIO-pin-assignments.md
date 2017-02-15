# GPIO pin assignments

![GPIO header](https://elementztechblog.files.wordpress.com/2016/05/gpio.png?w=400)

## GPIO pin usage

| Function | BCM pin  | Header | Header | BCM pin   | Function  |
| -------- |:--------:| -----: | :----- |:---------:| --------: |
| Supply to laser boards | 3.3V | 1 | 2 | 5V |  |
| I<sup>2</sup>C data | SDA | 3 | 4 | 5V | |
| I<sup>2</sup>C clock | SCL | 5 | 6 | GND | |
| Left sensor XSHUT | GPIO4 | 7 | 8 | TXD | *Reserved for serial* |
| Ground | GND | 9 | 10 | RXD | *Reserved for serial* |
| Front sensor XSHUT | GPIO17 | 11 | 12 | | |
| Right sensor XSHUT | GPIO27 | 13 | 14 | GND | |
| | | 15 | 16 | GPIO23 | *Reserved for APA102 LEDs* |
| | 3.3V | 17 | 18 | GPIO24 | *Reserved for APA102 LEDs* |
| *Reserved for SPI* | SPI_MOSI | 19 | 20 | GND | |
| *Reserved for SPI* | SPI_MISO| 21 | 22 | | |
| *Reserved for SPI* | SPI_CLK | 23 | 24 | SPI_CE0_N | *Reserved for SPI* |
| | GND | 25 | 26 | SPI_CE1_N | *Reserved for SPI* |
| *Not available (ID ROM)* | ID_SD | 27 | 28 | ID_SC | *Not available (ID ROM)* |
| | | 29 | 30 | GND | |
| | | 31 | 32 | | |
| | | 33 | 34 | GND | |
| | | 35 | 36 | | |
| | | 37 | 38 | | |
| | GND | 39 | 40 | | |

## Laser rangefinder

This uses 7 contiguous pins in a single line, so a 7-way ribbon jumper cable can connect the Pi to a breakout board to distribute power and I2C to the laser sensors

## Reserved pins

* APA102 LEDs are daisy-chained with a data and clock line from the Pi. The Pimoroni Blinkt board uses them; the Blinkt library is good for driving any number of them, and uses GPIO23 and 24 by default
* Serial is reserved for Arduino or anything else which needs a serial port
* SPI is reserved in case we fit a display which needs it
* ID ROM is reserved for HAT peripheral identification and shouldn't be used for anything else in case it interferes with the boot process
