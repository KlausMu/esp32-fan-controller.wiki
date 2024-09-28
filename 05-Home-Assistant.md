# Integration in Home Assistant
<a href="https://www.home-assistant.io/">Home Assistant</a> is an open source home automation software.

The esp32 fan controller can automatically be detected via <a href="https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery">MQTT discovery</a>. So with almost no effort you have a nice looking integration into HA.

## Climate mode
In "climate mode", this is how the ESP32 fan controller looks like in the dashboard when the <a href="https://www.home-assistant.io/dashboards/thermostat/">Thermostat Card</a> is used.

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_card_small.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_card_small.png"></a> <a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_card_detail_small.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_card_detail_small.png"></a>

## Fan mode
In "fan mode", this is how the ESP32 fan controller looks like in the dashboard.

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_card_small.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_card_small.png"></a> <a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_card_detail_small.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_card_detail_small.png"></a>

# Requirements
* working Home Assistant installation
* working ESP32 fan controller with MQTT and Home Assistant discovery activated
* running MQTT broker (a standalone one like <a href="https://mosquitto.org/">Mosquitto</a> or the one from Home Assistant)
* working connection between Home Assistant and the MQTT broker. Working connection between ESP32 and the MQTT broker.

# Integration
In file "config.h" you have to uncomment
```
  #define useHomeassistantMQTTDiscovery
```
Please also set up everything in "config.h" and "config_override.h" according to your environment so that WiFi and MQTT are running.

After flashing and rebooting the ESP32, please wait some seconds, then you should see in Home Assistant the following entities and device ("Settings" - "Devices & services"):

## Climate mode
<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_entity.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_entity.png"></a>

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_device.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_climate_device.png"></a>

The new entity is a <a href="https://developers.home-assistant.io/docs/core/entity/climate/">Climate Entity</a>
You can simply click on the entity to see an automatically generated Thermostat Card.

Via click on "history" you can see the history of the "current temperature" and "target temperature".

## Fan mode
<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_entity.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_entity.png"></a>

<a href="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_device.png"><img src="https://github.com/KlausMu/esp32-fan-controller/wiki/images/HA_fan_device.png"></a>

# MQTT discovery
The ESP32 fan controller will automatically be integrated into your Home Assistant installation via <a href="https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery">MQTT discovery</a>.
Thanks a lot for the contribution from <a href="https://github.com/s4saken">s4saken</a> and <a href="https://github.com/nhangeland">Niklas</a>.

If you are interested, here is the discovery message for the climate, please also see
<a href="https://www.home-assistant.io/integrations/climate.mqtt/">here</a>.

<table>
<tr>
<th>Topic</th> <th>Payload</th>
</tr>
<tr>
<td>homeassistant/climate/<br>
esp32_fan_controller/config</td>
<td>
    
```json
{
  "name":null,
  "unique_id":"esp32_fan_controller",
  "object_id":"esp32_fan_controller",
  "~": "esp32_fan_controller",
  "icon":"mdi:fan",
  "min_temp":10,
  "max_temp":50,
  "temp_step":1.0,
  "precision":0.1,
  "current_humidity_topic":"~/tele/STATE1",
  "current_humidity_template":"{{value_json.hum | round(0)}}",
  "current_temperature_topic":"~/stat/ACTUALTEMP",
  "temperature_command_topic":"~/cmnd/TARGETTEMP",
  "temperature_state_topic":"~/stat/TARGETTEMP",
  "modes":["off", "fan_only"],
  "mode_command_topic":"~/cmnd/MODE",
  "mode_state_topic":"~/stat/MODE",
  "availability_topic":"~/stat/STATUS",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>
</table>

Here is the discovery message for the fan, please also see
<a href="https://www.home-assistant.io/integrations/fan.mqtt/">here</a>.
<table>
<tr>
<th>Topic</th> <th>Payload</th>
</tr>
<tr>
<td>homeassistant/fan/<br>
esp32_fan_controller/config</td>
<td>
    
```json
{
  "name":null,
  "unique_id":"esp32_fan_controller",
  "object_id":"esp32_fan_controller",
  "~": "esp32_fan_controller",
  "icon":"mdi:fan",
  "command_topic":"~/cmnd/MODE",
  "state_topic":"~/stat/MODE",
  "payload_on": "fan_only",
  "payload_off": "off",
  "percentage_state_topic": "~/stat/FANPWM",
  "percentage_command_topic": "~/cmnd/FANPWM",
  "speed_range_min": 1,
  "speed_range_max": 255,
  "availability_topic":"~/stat/STATUS",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr></table>

Here are the discovery messages for the sensors, please also see
<a href="https://www.home-assistant.io/integrations/sensor.mqtt/">here</a>.
<table>
<tr>
<th>Topic</th> <th>Payload</th>
</tr>
<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/humidity/config</td>
<td>
    
```json
{
  "name":"Humidity",
  "unique_id":"esp32_fan_controller_humidity",
  "object_id":"esp32_fan_controller_humidity",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE1",
  "value_template":"{{ value_json.hum | round(0) }}",
  "device_class":"humidity",
  "unit_of_measurement":"%",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/temperature/config</td>
<td>
    
```json
{
  "name":"Temperature",
  "unique_id":"esp32_fan_controller_temperature",
  "object_id":"esp32_fan_controller_temperature",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE1",
  "value_template":"{{ value_json.ActTemp | round(1) }}",
  "device_class":"temperature",
  "unit_of_measurement":"°C",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/pressure/config</td>
<td>
    
```json
{
  "name":"Pressure",
  "unique_id":"esp32_fan_controller_pressure",
  "object_id":"esp32_fan_controller_pressure",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE1",
  "value_template":"{{ value_json.pres | round(0) }}",
  "device_class":"atmospheric_pressure",
  "unit_of_measurement":"hPa",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/altitude/config</td>
<td>
    
```json
{
  "name":"Altitude",
  "unique_id":"esp32_fan_controller_altitude",
  "object_id":"esp32_fan_controller_altitude",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE1",
  "value_template":"{{ value_json.alt | round(1) }}",
  "device_class":"distance",
  "unit_of_measurement":"m",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/pwm/config</td>
<td>
    
```json
{
  "name":"PWM",
  "unique_id":"esp32_fan_controller_PWM",
  "object_id":"esp32_fan_controller_PWM",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE2",
  "value_template":"{{ value_json.pwm }}",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

<tr>
<td>homeassistant/sensor/<br>
esp32_fan_controller/rpm/config</td>
<td>
    
```json
{
  "name":"RPM",
  "unique_id":"esp32_fan_controller_RPM",
  "object_id":"esp32_fan_controller_RPM",
  "~": "esp32_fan_controller",
  "state_topic":"~/tele/STATE2",
  "value_template":"{{ value_json.rpm }}",
  "state_class":"measurement",
  "dev":{
      "name":"Fan Controller",
      "model":"esp32_fan_controller",
      "identifiers":["esp32_fan_controller"],
      "manufacturer":"KlausMu"}
}
```
</td>
</tr>

</table>

The following table shows how subscriptions and messages are used to control the esp32 fan controller with Home Assistant.

<table>
<tr>
<th style="width:20%">Topic</th> <th style="width:20%">Payload</th> <th style="width:45%">Remark</th> <th style="width:5%">sent when fan controller boots or reconnects to the MQTT broker</th> <th style="width:5%">sent when HA reports "online"</th> <th style="width:5%">Retain</th>
</tr>

<tr>
<td>homeassistant/status</td>
<td>{online,offline}<br>
means: either "online" or "offline" is used as payload</td>
<td>Home Assistant is sending its state in this topic. The fan controller subscribes to this topic. When "online" is received, the fan controller reacts accordingly, so that the device in HA gets available again. See below.</td>
<td></td><td></td><td></td>
</tr>

<tr>
<td>homeassistant/climate/<br>esp32_fan_controller/config<br>
homeassistant/fan/<br>esp32_fan_controller/config<br>
homeassistant/sensor/<br>esp32_fan_controller/humidity/config<br>
homeassistant/sensor/<br>esp32_fan_controller/temperature/config<br>
homeassistant/sensor/<br>esp32_fan_controller/pressure/config<br>
homeassistant/sensor/<br>esp32_fan_controller/altitude/config<br>
homeassistant/sensor/<br>esp32_fan_controller/rpm/config<br>
homeassistant/sensor/<br>esp32_fan_controller/pwm/config<br>
</td>
<td>
see table above
</td>
<td>these are the actual discovery messages for the climate/fan and sensors</td><td>x</td><td>x</td><td></td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
stat/STATUS</td>
<td>{online,offline}<br>
means: either "online" or "offline" is used as payload</td>
<td></td><td>x<br>(payload "online" is sent)</td><td>x<br>(payload "online" is sent)</td><td>"offline" will be sent as last will with retain flag set</td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
cmnd/MODE<br>
esp32_fan_controller/<br>
stat/MODE</td>
<td>{fan_only,off}<br>
means: either "fan_only" or "off" is used as payload</td>
<td>HA is sending the "cmnd" topic.<br>Must be confirmed by the fan controller with the same payload to the "stat" topic.</td>
<td></td><td></td><td></td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
cmnd/TARGETTEMP<br>
esp32_fan_controller/<br>
stat/TARGETTEMP</td>
<td>target temperature as floating point number<br>"." is used as decimal separator<br>example: 21.0</td>
<td>HA is sending the "cmnd" topic.<br>Must be confirmed by the fan controller with the same payload to the "stat" topic.</td>
<td>x<br>(topic "stat" is used)</td><td>x<br>(topic "stat" is used)</td><td></td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
stat/ACTUALTEMP</td>
<td>the fan controller is reporting the actual temperature as floating point<br>example: 25.43</td>
<td>Only sent by the fan controller. Whenever the temperature changes, at most once per second</td>
<td></td><td></td><td></td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
tele/STATE1</td>
<td>example:<br>{"ActTemp":21.46, "pres":998.14, "alt":115.50, "hum":67.65, "TargTemp":27.00}</td>
<td>Sent every 10 seconds. Values are used in the climate ("hum") and in the sensors.</td>
<td></td><td></td><td></td>
</tr>

<tr>
<td>esp32_fan_controller/<br>
tele/STATE2</td>
<td>example:<br>{"rpm":1200, "pwm":120}</td>
<td>Sent every 10 seconds. Values are used in the sensors.</td>
<td></td><td></td><td></td>
</tr>

</table>


