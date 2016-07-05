1. Install broker and client at raspberry

<code>$ sudo apt-get install mosquitto mosquitto-clients</code>

2. Stop Mosquitto

<code>$ sudo /etc/init.d/mosquitto stop</code>

3. Configure Mosquitto

<code>$ sudo nano /etc/mosquitto/mosquitto.conf</code>

And update file this way:

 <code># Place your local configuration in /etc/mosquitto/conf.d/
#
# A full description of the configuration file is at
# /usr/share/doc/mosquitto/examples/mosquitto.conf.example
<code>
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
</code>