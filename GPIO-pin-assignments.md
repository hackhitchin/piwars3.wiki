# GPIO pin assignments

![GPIO header](https://elementztechblog.files.wordpress.com/2016/05/gpio.png?w=400)

## Laser rangefinder

| Header pin | BCM pin   | Function  |
| ---------- |:---------:| :----- |
| 1          | 3.3V      | Supply to laser boards |
| 3          | SDA       | I<sup>2</sup>C data |
| 5          | SCL       | I<sup>2</sup>C clock |
| 7          | GPIO4     | Left sensor XSHUT |
| 9          | GND       | Ground |
| 11         | GPIO17    | Front sensor XSHUT |
| 13         | GPIO27    | Right sensor XSHUT |

This uses 7 contiguous pins in a single line, so a 7-way ribbon jumper cable can connect the Pi to a breakout board to distribute power and I2C to the laser sensors