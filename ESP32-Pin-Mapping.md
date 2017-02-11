# RATT ESP32 Pin Mapping


| Pin        | Peripheral    | Function                                        |
| ---------- |---------------| ------------------------------------------------|
| GPIO2      | SD Card       | D0 (must be pulled low to go into download mode)|
| GPIO4      | SD Card       | D1 (not used in 1-line mode)                    |
| GPIO12/MTDI| SD Card       | D2 (not used in 1-line mode)                    |
| GPIO13/MTCK| SD Card       | D3 (not used in 1-line mode)                    |
| GPIO14/MTMS| SD Card       | CLK                                             |
| GPIO12/MTDO| SD Card       | CMD                                             |
| GPIO33     | TFT Display   | SPI SCK                                         |
| GPIO34     | TFT Display   | SPI MOSI                                        |
| GPIO35     | TFT Display   | SPI MISO                                        |
| GPIO36     | TFT Display   | SPI Chip Select                                 |
| GPIO37     | TFT Display   | Data/Command                                    |
| GPIO38     | TFT Display   | Backlight                                       |
| GPIO39     | TFT Display   | Controller Reset                                |
