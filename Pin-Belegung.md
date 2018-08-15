
# STM 32

| Funktion Platine                             | Funktion STM32 | PIN STM32                        |
|----------------------------------------------|----------------|----------------------------------|
| DS18B20                                      | GPIO           | PB5                              |
| LDR                                          | GPIO           | PA1                              |
| WordClock-Logger (externer USB UART-Adapter) | USART: TX      | PBA9                             |
|                                              | USART: RX      | PA10                             |
| User Button                                  | GPIO USER      | PA11                             |
| WPS Button                                   | GPIO WPS       | PA12                             |
| ESP8266 Rx/Tx                                | USART 2: TX    | PA2                              |
|                                              | USART 2: RX    | PA3                              |
| ESP8266 RST/CH_PD                            | RST            | PA0                              |
|                                              | CH_PD          | PA5                              |
| ESP8266 GPIO0                                | GPIO0          | PA4                              |
| ESP8266 GPIO13/15                            | GPIO13         | PA9                              |
|                                              | GPIO15         | PA10                             |
| RTC / EEPROM                                 | I2C1: SCL      | PB6                              |
|                                              | I2C1: SDA      | PB7                              |
| WS2812                                       | DMA1           | PA8                              |
| WS2812 Power On/Off                          |                | PB3, PB4, PB12, PB13, PB14, PB15 |