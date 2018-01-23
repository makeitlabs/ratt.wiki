# RATT Raspberry Pi (Zero W) Pin Mapping


| Pin        | Raspberry Pi Functions          | RATT Usage    | Function                                        |
|------------|---------------------------------| --------------|-------------------------------------------------|
| 1          | +3V3 OUT                        |               |                                                 |
| 2          | +5V                             |               |                                                 |
| 3          | GPIO2/I2C1_SDA                  | I2C SDA       |                                                 |
| 4          | +5V                             |               |                                                 |
| 5          | GPIO3/I2C1_SCL                  | I2C SCL       |                                                 |
| 6          | GND                             |               |                                                 |
| 7          | GPIO4/GPCLK0                    | I/O exp IRQ   | Active low interrupt from I/O expander          |
| 8          | GPIO14/UART0_TX                 | RFID TX       | Optional TX to RFID module (or other device)    |
| 9          | GND                             |               |                                                 |
| 10         | GPIO15/UART0_RX                 | RFID RX       | Received data from RFID module                  |
| 11         | GPIO17                          |               |                                                 |
| 12         | GPIO18/PWM0/SPI1_CS0/I2S_CLK    | I2S CLK       | Clock for I2S audio DAC                         |
| 13         | GPIO27/ARM_TMS                  |               |                                                 |
| 14         | GND                             |               |                                                 |
| 15         | GPIO22                          |               |                                                 |
| 16         | GPIO23                          | LCD BACKLIGHT | On/Off/PWM control of LED backlight in LCD      |
| 17         | +3V3 OUT                        |               |                                                 |
| 18         | GPIO24                          | LCD D/C       | Data/Command control for LCD                    |
| 19         | GPIO10/SPI_MOSI                 | LCD_MOSI      | Master Out Slave In (data to LCD)               |
| 20         | GND                             |               |                                                 |
| 21         | GPIO9/SPI_MISO                  | LCD_MISO      | Master In Slave Out (data from LCD)             |
| 22         | GPIO25                          | LCD_RESET     | Reset control for LCD                           |
| 23         | GPIO11/SPI_SCLK                 | LCD_SCLK      | SPI Clock for LCD                               |
| 24         | GPIO8/SPI_CS0                   | LCD_CS        | Chip select for LCD                             |
| 25         | GND                             |               |                                                 |
| 26         | GPIO7/SPI_CS1                   |               |                                                 |
| 27         | ID_SD                           | NC            |                                                 |
| 28         | ID_SC                           | NC            |                                                 |
| 29         | GPIO5/GPCLK1                    |               |                                                 |
| 30         | GND                             |               |                                                 |
| 31         | GPIO6/GPCLK2                    |               |                                                 |
| 32         | GPIO12                          |               |                                                 |
| 33         | GPIO13/PWM1                     |               |                                                 |
| 34         | GND                             |               |                                                 |
| 35         | GPIO19/PWM1/SPI1_MISO/I2S_LRCLK | I2S LRCLK     | LR Clock for I2S audio DAC                      |
| 36         | GPIO16/SPI1_CS2                 |               |                                                 |
| 37         | GPIO26                          |               |                                                 |
| 38         | GPIO20/SPI1_MOSI/I2S_DIN        |               |                                                 |
| 39         | GND                             |               |                                                 |
| 40         | GPIO21/SPI1_SCLK/I2S_DOUT       | I2S DOUT      | Data for I2S audio DAC                          |
