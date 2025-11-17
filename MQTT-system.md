### info
MQTT is a messaging protocol designed for devices with limited bandwidth/resources such as IoT.
It consists of a message broker and any number of clients. The broker is the one receiving all messages from any client and distributing them to (other) clients. A broker saves the last message from any client and distributes this to the client subscribed to the topic.

There is only one broker but many clients can publish data and request data as well.
Below is a short description but installation is covered on another page.

***

### broker
There are many brokers (software) but the most easiest in our case is Mosquito which exists as an add-on in Home Assistant. This means it will be installed on the same device Home Assistant is running.

[documentation link](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md)

***

### client
For Home Assistant this is the MQTT integration which collects all messages required.

[documentation link](https://www.home-assistant.io/integrations/mqtt/)

***

### ecowitt output
On my GW2000A Gateway with a WS90 (Wittboy) / WH40 / WH57 / WH30 / WH31 multiple the output received is as shown below;  
  
`PASSKEY=37EF41FBDBE3F56774D0&stationtype=GW2000A_V3.2.7&runtime=187350&heap=133460&dateutc=2025-11-17%2015%3A36%3A43&dns_err_cnt=0&cdnflg=0&tempinf=70.52&humidityin=48&baromrelin=30.050&baromabsin=30.050&tempf=42.26&humidity=81&vpd=0.051&winddir=49&winddir_avg10m=131&windspeedmph=2.24&windgustmph=3.80&maxdailygust=11.41&solarradiation=4.97&uv=0&rainratein=0.000&eventrainin=0.079&hourlyrainin=0.000&last24hrainin=0.098&dailyrainin=0.098&weeklyrainin=0.098&monthlyrainin=1.087&yearlyrainin=15.209&rrain_piezo=0.000&erain_piezo=0.075&hrain_piezo=0.000&last24hrain_piezo=0.098&drain_piezo=0.098&wrain_piezo=0.098&mrain_piezo=0.705&yrain_piezo=17.740&srain_piezo=0&ws90cap_volt=2.5&ws90_ver=143&temp1f=54.86&humidity1=66&temp2f=51.26&humidity2=62&temp3f=60.98&humidity3=61&temp4f=59.54&humidity4=69&temp8f=63.68&lightning_num=0&lightning=17&lightning_time=1759588211&wh40batt=1.7&batt1=0&batt2=0&batt3=0&batt4=0&batt8=0&wh57batt=5&wh90batt=3.28&freq=868M&model=GW2000A&interval=0`
  
Note that I shortened the PASSKEY entry in case it does matter!

***

### troubleshooting
The easiest to use on any PC (linux, windows, mac) is 'MQTT explorer', no need to install just run it from the location it is stored.

[documentation+download link](https://mqtt-explorer.com/)

This will show you if/what your Ecowitt Gateway is publishing to the MQTT broker. It also allows you to save that information and deduct what is send out by the various devices.






