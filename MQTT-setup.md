1. Install broker and client at raspberry
```
 $ sudo apt-get install mosquitto mosquitto-clients
 ```

2. Stop Mosquitto
```
 $ sudo /etc/init.d/mosquitto stop
 ```

3. Configure Mosquitto
```
 $ sudo nano /etc/mosquitto/mosquitto.conf
 ```

 And update file this way:
 ```
# Place your local configuration in /etc/mosquitto/conf.d/
#
# A full description of the configuration file is at
# /usr/share/doc/mosquitto/examples/mosquitto.conf.example

pid_file /var/run/mosquitto.pid

persistence true
persistence_location /var/lib/mosquitto/

log_dest topic

log_type error
log_type warning
log_type notice
log_type information

connection_messages true
log_timestamp true

include_dir /etc/mosquitto/conf.d
```
4. Start Mosquitto
```
 $ sudo /etc/init.d/mosquitto start
 ```

5. Test Mosquitto
 Open two terminals for one Raspberry.

 In one window type:
 ```
$ mosquitto_sub -d -t hello/world
```

 In second window type:
 ```
 mosquitto_pub -d -t hello/world -m "Hello from Terminal window 2!"
 ```

 In the first window you should see:
 ```
~ $ sudo mosquitto_sub -d -t hello/world
Client mosqsub/1837-LightSwarm sending CONNECT
Client mosqsub/1837-LightSwarm received CONNACK
Client mosqsub/1837-LightSwarm sending SUBSCRIBE (Mid: 1, Topic: hello/world, QoS: 0)
Client mosqsub/1837-LightSwarm received SUBACK
Subscribed (mid: 1): 0
Client mosqsub/1837-LightSwarm received PUBLISH (d0, q0, r0, m0, 'hello/world', ... (29 bytes))
Hello from Terminal window 2!
```

## IQRF MQTT daemon
When you need transfer IQRF->MQTT messages.

Follow README of https://github.com/iqrfsdk/iqrf-daemon. Use build-rpi.sh and install.sh. Adapt ./configuration/IqrfInterface.json to used interface, e.g: {"IqrfInterface": "/dev/ttyACM0"}, then try to invoke ./iqrf_startup ./configuration/config.json. The same procedure would work on any Linux machine. Let me known if it works
