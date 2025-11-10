### info
MQTT is a messaging protocol designed for devices with limited bandwidth/resources such as IoT.
It consists of a message broker and any number of clients. The broker is the one receiving all messages from any client and distributing them to (other) clients. A broker saves the last message from any client and distributes this to the client subscribed to the topic.

There is only one broker but many clients can publish data and request data as well.
Below is a short description but installation is covered on another page.


### broker
There are many brokers (software) but the most easiest in our case is Mosquito which exists as an add-on in Home Assistant. This means it will be installed on the same device Home Assistant is running.

[documentation link](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md)


### client
For Home Assistant this is the MQTT integration which collects all messages required.

[documentation link](https://www.home-assistant.io/integrations/mqtt/)


### troubleshooting
The easiest to use on any PC (linux, windows, mac) is 'MQTT explorer', no need to install just run it from the location it is stored.

[documentation+download link](https://mqtt-explorer.com/)

This will show you if/what your Ecowitt Gateway is publishing to the MQTT broker. It also allows you to save that information and deduct what is send out by the various devices.






