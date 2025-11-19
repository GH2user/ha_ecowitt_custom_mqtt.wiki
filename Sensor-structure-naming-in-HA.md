Sample sensor structure below for a WH31 Temp/Hum sensor.

`sensor:`
 `# WH31-Ch1 Temperature (garage)`  
    `name: "Garage Temperature"`  
    `unique_id: "ecowittpws_wh31_ch1_temperature"`  
    `default_entity_id: sensor.ecowitt_wh31_ch1_temperature`  
    `state_topic: "ecowitt/devices"`  
    `unit_of_measurement: "°C"`  
    `suggested_display_precision: 1`  
    `device_class: "temperature"`  
    `state_class: "measurement"`  
    `value_template: <CODE REMOVED>`  
    `device:`  
      `identifiers: "wh31_ch1"`  
      `name: "Ecowitt"`  
      `model: "WH31 Temp/Hum sensor, ch1 Garage"`  
      `manufacturer: "Ecowitt"`  
      `sw_version: "see Gateway device"`  
      `via_device: "ecowitt_gateway2"`  
  



Each sensor has four unique entries to deduct the names.

name: "Temperature"
unique_id: "ecowittpws_wh31_ch3_temperature"
default_entity_id: sensor.ecowitt_wh31_ch3_temperature

The fourth one is derived from the device where the sensor are listed.
