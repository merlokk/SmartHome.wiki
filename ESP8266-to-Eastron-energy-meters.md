## ESP8266 to Eastron energy meters (SDM220, SDM230, SDM630)

Code [here](https://github.com/merlokk/SmartHome/tree/master/ESP8266EASTRON)

Module was bought here [Progress](http://iqprog.ru/contact) (Ukraine)

Development:
![development](https://github.com/merlokk/SmartHome/blob/master/ESP8266EASTRON/images/DSC_0126.JPG)
Release:
![release](https://github.com/merlokk/SmartHome/blob/master/ESP8266EASTRON/images/DSC_0091.JPG)
![release](https://github.com/merlokk/SmartHome/blob/master/ESP8266EASTRON/images/DSC_0120.JPG)

You can assemble it itself by

[ESP8266 Serial Wi-Fi ESP-01 Adapter+Esp-01 Transceiver](http://www.ebay.com/itm/262852156260) or [WeMos D1 Mini Pro 16MB](http://www.ebay.com/itm/262671685292)

and [Industrial TTL To RS485 Module](http://www.ebay.com/itm/262712810687) or [TTL To RS485 Adapter](http://www.ebay.com/itm/262701778126)

ESP8266:
![ESP-01](https://github.com/merlokk/SmartHome/blob/master/images/parts/ESP8266%20Serial%20Wi-Fi%20ESP-01-1.jpg)
![WeMos D1 Mini Pro](https://github.com/merlokk/SmartHome/blob/master/images/parts/WeMos%20D1%20Mini%20Pro%2016MB-1.jpg)
RS-485:
![rs-485](https://github.com/merlokk/SmartHome/blob/master/images/parts/TTL%20To%20RS485%20Adapter-1.jpg)
![rs-485 industrial](https://github.com/merlokk/SmartHome/blob/master/images/parts/Isolated-TTL-to-RS485-module-1.jpg)


Connections:

- Serial port ESP8266 (Tx - IO1, Rx - IO3) - to TTL/RS-485 convertor
- Serial1 port ESP8266 - debug port
- LED1 - GPIO12 ESP8266
- LED2 - GPIO14 ESP8266
- Programming switch - on programming pin ESP8266

