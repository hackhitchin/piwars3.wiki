# GPIO pin assignments

![GPIO header](https://elementztechblog.files.wordpress.com/2016/05/gpio.png?w=400)

## GPIO pin usage

| Function | BCM pin  | Header | Header | BCM pin   | Function  |
| -------- |:--------:| -----: | :----- |:---------:| --------: |
| Supply to laser rangerfinder | 3.3V | 1 | 2 | 5V | |
| I<sup>2</sup>C data (laser rangefinder) | SDA | 3 | 4 | 5V | Board power input (?) |
| I<sup>2</sup>C clock (laser rangefinder) | SCL | 5 | 6 | GND | Board power input (?) |
| Left sensor XSHUT (laser rangefinder) | GPIO4 | 7 | 8 | TXD | *Reserved for serial* |
| Laser rangefinder ground | GND | 9 | 10 | RXD | *Reserved for serial* |
| Front sensor XSHUT (laser rangefinder) | GPIO17 | 11 | 12 | GPIO18 | **free** |
| Right sensor XSHUT (laser rangefinder) | GPIO27 | 13 | 14 | GND | |
| **free** | GPIO22 | 15 | 16 | GPIO23 | *Reserved for APA102 LEDs* |
| | 3.3V | 17 | 18 | GPIO24 | *Reserved for APA102 LEDs* |
| <strike>*Reserved for SPI*</strike> **free** | <strike>SPI_MOSI</strike> GPIO10 | 19 | 20 | GND | |
| <strike>*Reserved for SPI*</strike> **free** | <strike>SPI_MISO</strike> GPIO9| 21 | 22 | GPIO25 | **free** |
| <strike>*Reserved for SPI*</strike> **free** | <strike>SPI_CLK</strike> GPIO11 | 23 | 24 | <strike>SPI_CE0_N</strike> GPIO8 | <strike>*Reserved for SPI*</strike> **free**  |
| | GND | 25 | 26 | <strike>SPI_CE1_N</strike> GPIO7 | <strike>*Reserved for SPI*</strike> **free** |
| *Not available (ID ROM)* | ID_SD | 27 | 28 | ID_SC | *Not available (ID ROM)* |
| Left motor controller | GPIO5 | 29 | 30 | GND | Motor controller ground |
| Right motor controller | GPIO6 | 31 | 32 | GPIO12 | **free** |
| Swappable function 1 | GPIO13 | 33 | 34 | GND | Swappable function ground |
| Swappable function 2 | GPIO19 | 35 | 36 | GPIO16 | Swappable function 3 |
| Swappable function 4 | GPIO26 | 37 | 38 | GPIO20 | Swappable function 5 |
| Swappable function ground | GND | 39 | 40 | GPIO21 | Swappable function 6 |

## Swappable function

The "swappable function" groups 6 GPIOs and 2 grounds into a single block of pins which allow mounted devices to be easily changed from one challenge to the next using an 8x2 IDC header and ribbon cable, or smaller if available.

### Skittles
| Function | BCM pin  | Header | Header | BCM pin   | Function  |
| -------- |:--------:| -----: | :----- |:---------:| --------: |
| *Unused* | GPIO13 | 33 | 34 | GND | Ground |
| Lifter servo | GPIO19 | 35 | 36 | GPIO16 | Pusher 1 servo |
| Pusher 2 servo | GPIO26 | 37 | 38 | GPIO20 | Ball flinger 1 speed controller |
| Ground | GND | 39 | 40 | GPIO21 | Ball flinger 2 speed controller |

### Golf

| Function | BCM pin  | Header | Header | BCM pin   | Function  |
| -------- |:--------:| -----: | :----- |:---------:| --------: |
| *Unused* | GPIO13 | 33 | 34 | GND | Ground |
| *Unused* | GPIO19 | 35 | 36 | GPIO16 | *Unused* |
| *Unused* | GPIO26 | 37 | 38 | GPIO20 | *Unused* |
| Ground | GND | 39 | 40 | GPIO21 | Golf swing servo |

### Auxiliary motors

| Function | BCM pin  | Header | Header | BCM pin   | Function  |
| -------- |:--------:| -----: | :----- |:---------:| --------: |
| *Unused* | GPIO13 | 33 | 34 | GND | Ground |
| *Unused* | GPIO19 | 35 | 36 | GPIO16 | *Unused* |
| *Unused* | GPIO26 | 37 | 38 | GPIO20 | Aux 1 |
| Ground | GND | 39 | 40 | GPIO21 | Aux 2 |

### Line following

Unknown at the moment how line-following will be done, but sensors could be connected to some of the 6 GPIOs

## Laser rangefinder

This uses 7 contiguous pins in a single line, so a 7-way ribbon jumper cable can connect the Pi to a breakout board to distribute power and I2C to the laser sensors

## Reserved pins

* APA102 LEDs are daisy-chained with a data and clock line from the Pi. The Pimoroni Blinkt board uses them; the Blinkt library is good for driving any number of them, and uses GPIO23 and 24 by default
* Serial is reserved for Arduino or anything else which needs a serial port
* <strike>SPI is reserved in case we fit a display which needs it</strike> We have an I2C display board
* ID ROM is reserved for HAT peripheral identification and shouldn't be used for anything else in case it interferes with the boot process
