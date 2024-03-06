## Server Setup

*Note*: The procedure below assumes that the NTP server node (`samrpi1`) can access the web, so it should be whitelisted to do so. It this is not possible, then another NTP server with web access should be set and then the NTP server on the `samrpi1` should point to it by setting it into the NTP config file (`/etc/ntpsec/ntp.conf`) via:
```sh
server <the web accessing machine> iburst
```


### Install the NTP Server software
```sh
sudo apt-get update
sudo apt-get install ntp
```

The server should already work without any particular configuration. In case you want to restrict the access only to the RPi 0 cluster edit the NTP configuration file (`/etc/ntpsec/ntp.conf`) and add the following line:
```sh
restrict 172.27.0.0 mask 255.255.255.0 nomodify notrap
```


### Start NTP Service

After making changes, start the NTP service to apply the configuration:
```sh
sudo service ntp start
```

Check the status of the NTP server to ensure it is running:
```sh
sudo service ntp status
```


### Set the Timezone, Date, and Time
```sh
sudo timedatectl set-timezone America/Phoenix
```
Run `timedatectl` and `date` to verify that both
the "Time zone" and the date/time are set correctly.


---------------------------------------


## Client setup

### Setup the NTP Client software

On the RPi 0 nodes, check the current status of `systemd-timesyncd`:
```sh
sudo systemctl status systemd-timesyncd
```

If `systemd-timesyncd` is active, edit its configuration file
(`/etc/systemd/timesyncd.conf`) and add the following lines:
```sh
[Time]
NTP=172.27.0.1
```
where `172.27.0.1` is the IP of the NTP server.

After making the changes, restart the `systemd-timesyncd` service:
```sh
sudo systemctl restart systemd-timesyncd
```
and verify the synchronization status:
```sh
timedatectl status
```


### Set the Timezone, Date, and Time
```sh
sudo timedatectl set-timezone America/Phoenix
```
Run `timedatectl` and `date` to verify that both
the "Time zone" and the date/time are set correctly.
