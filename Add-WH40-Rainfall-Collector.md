![GW2000 MQTT device list](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40.jpg)
### Setup
The WH40 Rainfall Collector requires a Gateway to be added already!

As mentioned earlier there are two versions of each device available, one with the standard mdi-icons and one with some update ecowitt icons the ewi-icons. Locate the proper folder in the repository, 'devices using MDI' or 'devices using EWI' and download the WH40 file for your device (wh40.yaml).

The WH40 file requires no further changes, you can follow the process as described in section 3 to get the file into Home Assistant.

***

### Started
After Home Assistant has restarted you can go to the MQTT Device list: Settings - Integrations - MQTT  
It should show an entry named Ecowitt and the GWx000 Gateway device with 11 entities.  
![GW2000 MQTT device list](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-mqtt-list.jpg)


Clicking on this entry will take you to the device page.
![GW2000 MQTT device page](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-mqtt-page.jpg)

- In the 'Device Info' section the blue coloured 'Ecowitt' which will take you to the Gateway device.
- The 'Sensors' section shows the available sensors and the calculated 'Rain Status (Slow)'. This sensor is not standard available as it only starts when a full bucket of rain is measured. You can activate by clicking on it and go the setting, click ENABLED and UPDATE. It will show up after a while  ![HW40 enabled rain status](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-rain-status-enabled.jpg)
- The 'Diagnostic' section shows the battery sensor with the voltage. I also included a binary on/off sensor which will go to LOW battery at 40%. The batteries drain very quick from 100% to 20% (1.5days for me last week, in november) hence an earlier warning. 


### Settings applied
- except the 'rain status (slow)' all sensors available from the WH40 are shown
- the signal strength sensor is not in the MQTT payload so can not be shown
- all sensors have a sensible setting for number of decimals (I think) but this can be changed if needed by adjusting the display precision in the settings of the sensor
- No area is set. You can set the area for all sensors in this device at once by clicking on the edit-pencil in the MQTT device list


### Dashboard
I prefer smaller buttons with an icon which represents the value shown in relation to a heading text if needed as it takes up less space. Below are samples of using the button-card, entities-card and tiles-card.  


![Dashboard using buttons](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-dash-buttons.jpg)

***

![Dashboard using entities](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-dash-entities.jpg)

***
 
![Dashboard using tiles](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/wh40-dash-tiles.jpg)   
  
Note that the sensor names are shown with the Ecowitt prefix, this can be easily changed in the settings of the card but needs to be done for each sensor.