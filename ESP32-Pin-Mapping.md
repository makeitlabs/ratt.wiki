# RATT ESP32 Pin Mapping


| Pin        | Peripheral    | Function                                        |
|------------|---------------| ------------------------------------------------|
| GPIO4      | RFID Reader   | Serial TXD (ESP32 data out - not used - move due to SD card conflict!)  |
| GPIO5      | RFID Reader   | Serial RXD (ESP32 data in from RFID module)     |
| GPIO18     | RFID Reader   | Serial RTS (not used, need to remove from code) |
| GPIO19     | RFID Reader   | Serial CTS (not used, need to remove from code) |
| -          |               |                                                 |
| GPIO2      | SD Card       | D0 (must be pulled low to go into download mode)|
| GPIO4      | SD Card       | D1 (not used in 1-line mode)                    |
| GPIO12/MTDI| SD Card       | D2 (not used in 1-line mode)                    |
| GPIO13/MTCK| SD Card       | D3 (not used in 1-line mode)                    |
| GPIO14/MTMS| SD Card       | CLK                                             |
| GPIO12/MTDO| SD Card       | CMD                                             |
| -          |               |                                                 |
| GPIO26     | I2S Audio     | Codec BCK                                       |
| GPIO25     | I2S Audio     | Codec WS/LRCLK                                  |
| GPIO22     | I2S Audio     | Codec DOUT                                      |
| -          |               |                                                 |
| GPIO18     | TFT Display   | SPI SCK                                         |
| GPIO19     | TFT Display   | SPI MISO                                        |
| GPIO23     | TFT Display   | SPI MOSI                                        |
| GPIO36     | TFT Display   | SPI Chip Select                                 |
| GPIO37     | TFT Display   | Data/Command                                    |
| GPIO38     | TFT Display   | Backlight                                       |
| GPIO39     | TFT Display   | Controller Reset                                |
