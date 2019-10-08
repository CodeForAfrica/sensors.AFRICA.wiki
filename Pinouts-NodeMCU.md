> Previous page: [APIs](APIs) - Next page: [Datasheets, Specifications](Datasheets)

**Addition to the pinout:**
For NodeMCUs v3, VIN is really the input. There, the NodeMCU can be supplied with 5V. It is no longer possible to write the voltage of the USB port there, as was possible with version 2. For our project, therefore, connect the 5V line of the sensor (PPD42NS or SDS011) to VU (next to the soldered ESP8266).

# NodeMCU v2
![Pinout NodeMCU v2](/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/raw/master/static/esp8266-nodemcu-dev-kit-v2-pins.jpg)
  
# NodeMCU v3

Take these boards VU (V USB) for 5 volts.

![Pinout NodeMCU v3](/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/raw/master/static/esp8266-nodemcu-dev-kit-v3-pins.jpg)