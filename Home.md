This is the first part of a two-part simple project based on STM32WLE5JC microcontrollers, where one STM32 microcontroller acts as the transmitter and the other as the receiver.

This project demonstrates how to simply read humidity and temperature data from an SHT30 sensor using STM32 and the I2C protocol. The read data is sent via LoRa to another STM32WLE5JC, which acts as the receiver. The project also shows how to use the sequencer and low power mode.

Most important files:
1. Core/src/main.c - Receiving data from the SHT30, creating tasks to work with the sequencer.
2. SubGHz_Phy/App/subghz_phy_app.c - Sending data via LoRa.

Hardware:
1. Development board Wio-E5 mini: Wio-E5 mini. This board includes the STM32WLE5JC, UART/USB-C converter, power supply, and antenna.
2. SHT30 - Humidity and temperature sensor with I2C communication.
3. 5V USB power supply
![transmitter](https://github.com/user-attachments/assets/21e3cb07-9a80-4b24-bd4c-916127773fb9)
Fig.1 Hardware setup

![SHT30](https://github.com/user-attachments/assets/0e5bddcf-184f-4f3b-87e1-433c5ac58b93)
Fig.2 SHT30 
  