Mosquitto MQTT Server is a message broker which works over MQTT protocol. MQTT is lightweight messaging protocol that is ISO standard for use on top of TCP/IP protocol.  It is mostly used for communicating with Internet of Things devices. We are going to install Mosquitto on a Ubuntu 17.10 server and we are going to send test messages from MQTT. Mosquitto is an Eclipse project and it is distributed under EDL license. So let's start.

## Create User and install Mosquitto MQTT server

To get mosquitto installed we need to do following steps. First, update sources list

`sudo apt-get update`

Add mosquitto user, because by default it runs as non-root.

`sudo adduser mosquitto`

For convenience we will ad sudo rights to this user, because we will do rest of install process as this user

`sudo usermod -aG sudo mosquitto`

Then we will log in as this user and cd to his home dir

`su mosquitto
cd`

Next, we will install Mosquitto

`sudo apt-get install mosquitto`
`sudo apt-get install mosquitto-cilent`

## Configuring Mosquitto MQTT Server

After install is done, we need to make password for new user.

`sudo mosquitto_passwd -c /etc/mosquitto/pwfile mqtt-youruser`

You will be prompted to make a password for new mqtt-youruser user that we will use to connect from the client. That is different that mosquito user, that is system user for running mosquitto server. We need to add permissions to this mosquitto user to all relevant directories

`sudo mkdir /var/lib/mosquitto/`

`sudo chown -R mosquitto:mosquitto /var/lib/mosquitto/`

We next need to make configuration file for Mosquitto MQTT Server, so let's use vim to make new file

`sudo vim /etc/mosquitto/mosquitto.conf`

There you can paste this

```
persistence true
persistence_location /var/lib/mosquitto/
persistence_file mosquitto.db
log_dest syslog
log_dest stdout
log_dest topic
log_type error
log_type warning
log_type notice
log_type information
connection_messages true
log_timestamp true
allow_anonymous false
password_file /etc/mosquitto/pwfile
```

Config seems long but we added more verbose logs and password file.

After the config is saved, we run ldconfig

`sudo ldconfig`

Let's add systemd unit file

`sudo vim /etc/systemd/system/mosquitto.service`

Paste this there:

```
[Unit]
Description=Insite MQTT Broker
[Service]
ExecStart=/usr/local/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf
Restart=always
[Install]
WantedBy=multi-user.target
```

Lets start the service

`sudo systemctl start mosquitto.service`

And check its status

`systemctl status mosquitto.service`

To make it start on boot do this command

`sudo systemctl enable mosquitto.service`

## Test
We can open terminal window on server and type following command

`mosquitto_sub -p yourport -t /# -u youruser -P yourpasswod`

in a second terminal

`mosquitto_pub -d -p yourport -t hello/world -m "Hello from MQTT" -u youruser -P yourpasswod`

you should see the Hello from MQTT appear in the first terminal window.


### Credit to:

* [DigitalOcean](https://www.digitalocean.com/community/questions/systemd-config-to-autostart-mosquitto-broker-on-ubuntu-16-04)
* [Linoxide.com - Mihajlo Milenovic](https://linoxide.com/tools/setup-mosquitto-mqtt-server-ubuntu-16-04/)