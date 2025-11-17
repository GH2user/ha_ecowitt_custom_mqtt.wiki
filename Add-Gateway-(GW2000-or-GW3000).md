![GW2000 MQTT device list](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gateway-icons-L.jpg)
### Setup
Adding the Gateway should be the first device added when using the custom MQTT-server.
All other devices you have are routed through the gateway, so if this doesn't work the others won't work either.

As mentioned earlier there are two versions of each device available, one with the standard mdi-icons and one with some update ecowitt icons the ewi-icons. Locate the proper folder in the repository, 'devices using MDI' or 'devices using EWI' and download the gateway file for your device (gw2000.yaml or gw3000.yaml).

Each gateway has an IP-address and if you add this it it possible to open the gateway-device settings page directly from the MQTT-device page in Home Assistant. Therefore you need to open the file in a text editor and change the IP-address near line 60;  
`configuration_url: "http://192.168.178.36/"`

After this is done you can follow the process as described in section 3 to get the file into Home Assistant.

***

### Started
After Home Assistant has restarted you can go to the MQTT Device list: Settings - Integrations - MQTT
It should show an entry named Ecowitt and the GWx000 Gateway device with 14 entities.  
![GW2000 MQTT device list](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gw2000-mqtt-list.jpg)


Clicking on this entry will take you to the device page.
![GW2000 MQTT device page](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gw2000-mqtt-page.jpg)

- In the 'Device Info' section the blue coloured 'Cogwheel Visit link' which will take you to the actual Ecowitt device settings directly.
- The 'Sensors' section shows the available sensors and the calculated 'Indoor Dewpoint'.
- The 'Diagnostic' section shows all available sensors here. 


### Settings applied
- all sensors available from the Gateway are available, non are hidden
- all sensors have a sensible setting for number of decimals (I think) but this can be changed if needed by adjusting the display precision in the settings of the sensor
- the Dewpoint is calculated according the Magnus formula
- No area is set as this can be anywhere in the house. You can set the area for all sensors in this device at once by clicking on the edit-pencil in the MQTT device list


### Dashboard
I prefer smaller buttons with an icon which represents the value shown in relation to a heading text if needed as it takes up less space. Below are samples of using the button-card, entities-card and tiles-card.  


![Dashboard using buttons](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gw2000-dash-buttons.jpg)

***

![Dashboard using entities](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gw2000-dash-entities.jpg)

***
 
![Dashboard using tiles](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/gw2000-dash-tiles.jpg)   
  
Note that the sensor names are shown with the Ecowitt prefix, this can now be easily changed in the settings of the card but needs to be done for each sensor.
