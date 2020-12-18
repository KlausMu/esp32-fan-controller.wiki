The AZ-touch is great for putting everything together in a nice housing, including a TFT touch display for setting pwm or target temperature. It also has a small prototyping area where you can put all the electronic parts (pullups, RC circuit, wires). You can use both the older <a href="https://www.az-delivery.de/en/products/az-touch-wandgehauseset-mit-touchscreen-fur-esp8266-und-esp32">2.4 inch ArduiTouch</a> or the newer <a href="https://www.az-delivery.de/en/products/az-touch-wandgehauseset-mit-2-8-zoll-touchscreen-fur-esp8266-und-esp32">2.8 inch AZ-Touch</a>

Pictures here are taken from the older <a href="https://www.az-delivery.de/en/products/az-touch-wandgehauseset-mit-touchscreen-fur-esp8266-und-esp32">2.4 inch ArduiTouch</a>
## Frontside of ArduiTouch (AZ-touch is similar)
<!-- ![ArduiTouchFrontside](https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchFrontsideWiring.jpg) -->
<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchFrontsideWiring.jpg"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchFrontsideWiring.jpg"></a>
This is how everything is wired on the prototyping area of the ArduiTouch (AZ-touch is similar)
number in picture | parts
------------ | -------------
1 | 3.3V output from ESP32, connected to<br>- VIN of BME280 <br>- pullups for I2C<br>- pullup for fan tacho
2 | GND of ESP32, connected to<br>- GND of BME280<br>- RC circuit for fan tacho
&nbsp; | <b>BME280 temperature sensor</b>
3 | I2C (SCL, SDA)
4 | pullups 3.3k for I2C
&nbsp; | <b>fan tacho</b>
5 | tacho pin fan
6 | pullup 10k
7 | RC circuit: 3.3k, 100pF
8 | esp32 input pin
&nbsp; | <b>rest of fan</b>
9 | fan PWM
10 | fan 12V

## Backside of ArduiTouch (AZ-touch is similar)
<!-- ![ArduiTouchBackside](https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchBackside.jpg) -->
<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchBackside.jpg"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/ArduiTouchBackside.jpg"></a>

## ArduiTouch with breadboard
For testing purposes, you could also use the following setup:
<!-- ![Breadboard](https://github.com/KlausMu/esp32-fan-controller/wiki/images/tempControllerModeArduiTouchAndBreadboard.jpg) -->
<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/tempControllerModeArduiTouchAndBreadboard.jpg"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/tempControllerModeArduiTouchAndBreadboard.jpg"></a>

The ArduiTouch/AZ-touch is used for two reasons here:
* to power the fan (12V from ArduiTouch/AZ-touch is taken)
* <b>to have a common GND for the fan and the ESP32</b>. Otherwise you could have problems with setting fan speed via pwm or getting a correct tacho signal.

To power the ESP32, an USB cable is used. You need this anyway for flashing the firmware.
