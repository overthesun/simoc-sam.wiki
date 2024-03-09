## Server Setup

### Install the NTP Server software
```sh
sudo apt-get update
sudo apt-get install ntp
```

The raspberry cluster NTP server node (`sambridge1`) cannot access the web, so it use another NTP server (webmail) which have web access. The NTP server on the `sambridge1` can point to it into the NTP config file (`/etc/ntpsec/ntp.conf`) via:
```sh
server webmail.samb2.space iburst
```

In case you want to restrict the access only to the RPi 0 cluster edit the NTP configuration file (`/etc/ntpsec/ntp.conf`) and add the following line:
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
NTP=172.27.0.101
```
where `172.27.0.101` is the IP of the NTP server.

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
