### Welcome to the ha_ecowitt_custom_mqtt wiki!

# What is it?
A set of files to parse the MQTT-output from an Ecowitt Gateway into Home Assistant compatible format and generating all sensors available and a few that are calculated from these.


# Why is it?
The HA-core Ecowitt integration adds all devices into the Gateway device and thus all sensors get the same area, this set of files creates a separate MQTT-device for each device attached to the Ecowitt Gateway. 


# Who can use it?
If you have an Ecowitt Gateway 2000 or 3000 you can use the custom server to generate MQTT-output.
I have only tested on the Gateway 2000 but according Ecowitt-discord they both output the same MQTT-data.


# How to use it?
There are a few steps required to use this involving;
* appropriate setting for your gateway
* using packages in Home Assistant
* selecting the devices required for your setup
* get your device specific files into Home Assistant
Each of these will be described in a further section on the wiki.
Please follow the steps and don't skip ... !

# Bonus features
I also created a number of dedicated icons for use with the sensors. Therefore two sets of files excist, one with the icons and one without. Refer to the seperate custom_ecowitt_icons repository.



