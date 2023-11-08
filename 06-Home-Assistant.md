<a href="https://www.home-assistant.io/">Home Assistant</a> is an open source home automation software.

The ESP32 fan controller will be automatically integrated into your Home Assistant installation via <a href="https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery">MQTT discovery</a>.
Thanks a lot for the contribution by <a href="https://github.com/nhangeland">Niklas</a>.

This is how the ESP32 fan controller looks like in the Dashboard when the <a href="https://www.home-assistant.io/dashboards/thermostat/">Thermostat Card</a> is used.

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_Thermostat_Card.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_Thermostat_Card.png"></a>

# Requirements
* working Home Assistant installation
* working ESP32 fan controller with MQTT and Home Assistant discovery activated
* running MQTT broker (a standalone one like <a href="https://mosquitto.org/">Mosquitto</a> or the one from Home Assistant)
* working connection between Home Assistant and the MQTT broker. Working connection between ESP32 and the MQTT broker.

# Integration
In file "config.h" you have to uncomment
```
  #define useHomeassistant
```
Please also set up everything in "config.h" according to your environment so that WiFi and MQTT are running.

After flashing and rebooting the ESP32, please wait some seconds, then you should see in Home Assistant the following entity ("Settings" - "Devices & services"):

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_entity.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_entity.png"></a>

The new entity is a <a href="https://developers.home-assistant.io/docs/core/entity/climate/">Climate Entity</a>
You can simply click on the entity to see an automatically generated Thermostat Card.

Via click on "history" you can see the history of the "current temperature" and "target temperature".

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_history.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_history.png"></a>

