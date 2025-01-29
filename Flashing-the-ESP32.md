## I you haven't already got Arduino Studio setup and configured for ESP32 SOC's then follow these steps.  

## The following Libraries will need to be installed from within the Libraries Manager of Arduino Studio:  
* ESP8266Audio  
* ArdunioJSON
* Arduino
* Preferences
* AsyncTCP
* ArduinoWebSockets
* SPI
* LittleFS
* AudioFileSourceLittleFS
* AudioOutputI2S
* AudioGeneratorMP3  
* Wire (Note : Not needed if using RC522 RFID Module)

## These additional libraries will need to be downloaded and installed manually:  
* [ESPAsyncWebServer](https://github.com/MintyTrebor/ESPWebFileManager)
* [Zaparoo-esp32-launch-api](https://github.com/ZaparooProject/zaparoo-esp32-launch-api)  
### PN532 Module Only:  
* [PN532 & NDEF](https://github.com/MintyTrebor/PN532)  
### RC522 Module Only:  
* [NDEF](https://github.com/TheNitek/NDEF)
* [MFRC522](https://github.com/MintyTrebor/rfid)  
