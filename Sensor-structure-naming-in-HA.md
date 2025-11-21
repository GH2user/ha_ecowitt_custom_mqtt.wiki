Sample sensor structure below for a WH31 Temp/Hum sensor.

![WH31 sensor code](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/sensor-code.jpg)
  
Each sensor has four unique entries to deduct the names.
* line 04 - name: "Temperature"
* line 05 - unique_id: "ecowittpws_wh31_ch3_temperature"
* line 06 - default_entity_id: sensor.ecowitt_wh31_ch3_temperature
* line 14 - device - name: "Ecowitt"

Home Asisstant creates the friendly name as shown in the various cards from;  
line 04 - name  
line 14 - device - name  
as folows <device-name + name>: "Ecowitt Temperature"

The line 03 unique_id is just for internal use and it must indeed be unique. If you would add a second gateway with the same sensor it must have a name like "ecowittpws__2__wh31_ch3_temperature"

line 06 is the actual sensor name used for this sensor. As you see it is not very specific.
> [!NOTE]
>The idea is to set an area to the device to have all sensors inherit this area.  

It would then show as follows when looked at;

![WH31 sensor info](https://raw.github.com/GH2user/ha_ecowitt_custom_mqtt/master/images/sensor-info.jpg)

Notice the area and device-name at the top left as well as the sensor name next to the thermometer icon.
For selecting the sensor in the picker you could then use "bath temp" and it would find this one.

This would only cause problems when you have multiple sensors in the same area as these would have the same naming type. You can only see the difference when looking at the actual sensor name and look at the channel indicator.


