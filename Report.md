**Introduction**-
The motivation for this project is to provide a way to transmit video data wirelessly with a embedded system. For this project, two micro-controllers(uC) are used; one as the transmitter and the other as a receiver. Both of these uC are interfaced with RF24 transceivers. The transmitter holds the video data in SD card attached via SD card reader module. The receiver will display the video through the touch screen module. However, due to hardware constraints, such as Arduino clock speed, we change from sending video data to picture data.

**Equipment**-
* 1x [Arduino Uno](http://www.amazon.com/IEIK-Board-ATmega328P-Cable-Arduino/dp/B00P2FX9WY/ref=sr_1_5?s=electronics&ie=UTF8&qid=1462658554&sr=1-5&keywords=arduino+uno) - $9.99
* 1x [Arduino Mega](http://www.amazon.com/ATmega2560-16AU-ATMEGA16U2-Arduino-MEGA2560-Duemilanove/dp/B00OH21CRM/ref=sr_1_2?s=electronics&ie=UTF8&qid=1462658613&sr=1-2&keywords=arduino+mega) - $12.99
* 2x [RF24 Transceiver](http://www.amazon.com/Addicore-nRF24L01-Transceiver-Antistatic-Compatible/dp/B00E594ZX0/ref=sr_1_1?ie=UTF8&qid=1462658439&sr=8-1&keywords=arduino+transceiver) - $6.45
* 1x [2.8in. 320x240 TFT LCD touchscreen](http://www.amazon.com/SainSmart-Arduino-Mega2560-Raspberry-Display/dp/B00J9AAZNE/ref=sr_1_6?ie=UTF8&qid=1462658278&sr=8-6&keywords=sainsmart+tft+display) - $15.99  
* 6x Button - $
* 2x Breadboard
* 6x 220 ohm Resistors
* SD card reader module
* SD card

**Procedure** -
LCD Screen
* LED_A -> 5v
* VCC -> 5v
* RD -> 3.3v
* GND -> GND
* DB0-DB7 -> D37-D30
* DB8-DB15 -> D22-D29
* RS -> D38
* WR -> D39
* CS -> D40
* REST -> D41
The rest are unconnected

RF24 Transceiver
For the Arduino MEGA the pins go into the following I/O: 
CE -> D7
CSN -> D8
SCK -> D52 
MOSI -> D51 
MISO -> D50 
IRQ -> Unconnected 
Arduino UNO pin assignment: 
CE -> D7
CSN -> D8
SCK -> D13
MOSI -> D11
MISO -> D12 
IRQ -> Unconnected
**Background**-



**Code Explanation**-

**Results**-

**Resources**-