This page includes notes about setting up, testing, and using MQTT.

## Test setup instructions

Mosquitto can be installed with the following commands:
```sh
sudo apt install mosquitto  # installs the broker
sudo apt install mosquitto-clients  # client support -- useful for testing
```
This will install and run a background service for the `mosquitto` broker.  In order to see the broker logs (useful for debugging), the service can be stopped and relaunched manually:
```sh
service mosquitto status
sudo service mosquitto stop
mosquitto -v
```
A test subscriber (listening client) can be created with:
```console
$ mosquitto_sub -v -h localhost -t 'sam/#'
```
This will keep the process running waiting for incoming message on the `sam/` topic.  From a different shell we can send a message using a test publisher:
```console
$ mosquitto_pub -h localhost -t 'sam/humidity/greenhouse' -m 80
```
and `sam/humidity/greenhouse 80` will appear in the shell where `mosquitto_sub` is running.

Note that in order to establish connections from different hosts, the following lines should be added at the end of `/etc/mosquitto/mosquitto.conf` on the machine where the broker is running (this might be a bit too open though -- see different [authentication methods](https://mosquitto.org/documentation/authentication-methods/)):
```
listener 1883
allow_anonymous true
```


The same can be achieved with Python and `paho-mqtt`.  First create a `venv`, install `paho-mqtt` and start Python:
```console
$ python3 -m venv mqtt-test
$ source mqtt-test/bin/activate
$ pip install paho-mqtt
...
$ python3
```

Then create a subscriber (equivalent to the `mosquitto_sub` above):
```py
>>> import paho.mqtt.client as mqtt
>>> client = mqtt.Client()
>>> client.on_connect = lambda client, userdata, flags, rc: client.subscribe("sam/#")
>>> client.on_message = lambda client, userdata, msg: print(f'{msg.topic}: {msg.payload}')
>>> client.connect("localhost", 1883, 60)
0
>>> client.loop_forever()
```
This will loop forever waiting for messages on the `sam/` topic and print them once they are received.

To create a simple publisher (this needs to be updated to handle disconnections):
```py
>>> import paho.mqtt.client as mqtt
>>> client = mqtt.Client()
>>> client.connect("localhost", 1883, 60)
0
>>> client.publish('sam/greenhouse/temperature', 20)
<paho.mqtt.client.MQTTMessageInfo object at 0x7fe4f565df30>
>>> 
```
After publishing this message, the Python subscriber will print `sam/greenhouse/temperature: b'20'` and the `mosquitto_sub` will print `sam/greenhouse/temperature 20`.