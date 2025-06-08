## Introduction

In order to update and sync the time on all the devices in the mesh network setup, we will need to:
* Configure all the RPi 0s in the mesh to get their time from the RPi 4;
* Configure the RPi 4 to get its time from the Internet, and run an NTP server for the RPi 0s.



## Server Setup (RPi 4)

On the RPi 4 we will run `chrony` as NTP server.  Make sure there are no other NTP services running (`systemd-timesyncd`, `ntp`, `ntpsec`, `ntpd`).  If there are, stop them and remove them, e.g.:
```sh
sudo systemctl stop ntpsec
sudo systemctl disable ntpsec
sudo apt remove ntpsec
```

Install `chrony`:
```sh
sudo apt install chrony
```

Edit `/etc/chrony/chrony.conf` to allow the RPi 0s to query the server:
```sh
sudo vim /etc/chrony/chrony.conf
```
and add this at the end:
```sh
# Allow hosts in the mesh network to query time
allow 172.27.0.0/24
```

Restart the `chrony` service and check that everything is working:
```sh
sudo systemctl restart chrony
chronyc sources
chronyc tracking
```

Verify the connected clients (will only show `localhost` now, but will show the RPi 0 later):
```sh
$ sudo chronyc clients
Hostname                      NTP   Drop Int IntL Last     Cmd   Drop Int  Last
===============================================================================
localhost                       0      0   -   -     -       5      0  -4    19
```

Set the timezone and use `date` and `timedatectl` to verify that both the `Time zone` and the date/time are set correctly:
```sh
$ sudo timedatectl set-timezone America/Phoenix
$ date
Sun Jun  8 15:37:26 MST 2025
$ timedatectl
               Local time: Sun 2025-06-08 15:37:33 MST
           Universal time: Sun 2025-06-08 22:37:33 UTC
                 RTC time: n/a
                Time zone: America/Phoenix (MST, -0700)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```



## Client setup

### Setup the NTP Client software

On the RPi 0 nodes, check the current status of `systemd-timesyncd` and enable it if it's disabled:
```sh
sudo systemctl status systemd-timesyncd
sudo systemctl enable systemd-timesyncd
```

If `systemd-timesyncd` is active, edit `/etc/systemd/timesyncd.conf`:
```sh
sudo vim /etc/systemd/timesyncd.conf
```
and add the following lines:
```sh
[Time]
# assume mesh setup and try to connect to the bridge first
NTP=172.27.0.101 sambridge1
# if there is no bridge, we might have direct Internet access, so use that
FallbackNTP=0.debian.pool.ntp.org 1.debian.pool.ntp.org 2.debian.pool.ntp.org 3.debian.pool.ntp.org
```
This will try to connect to the `sambridge` using its IP first and then hostname, and then fallback to public servers in case the RPi 0 is not in a mesh but directly connected to internet.

After making the changes, restart the `systemd-timesyncd` service:
```sh
sudo systemctl restart systemd-timesyncd
```

Set the timezone and use `date` and `timedatectl` to verify that both the `Time zone` and the date/time are set correctly:
If needed, set the timezone with
```sh
$ sudo timedatectl set-timezone America/Phoenix
$ date
Sun Jun  8 15:42:58 MST 2025
$ timedatectl 
               Local time: Sun 2025-06-08 15:42:59 MST
           Universal time: Sun 2025-06-08 22:42:59 UTC
                 RTC time: n/a
                Time zone: America/Phoenix (MST, -0700)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

You can also use `journalctl -u systemd-timesyncd` to check the logs.


## Final checks

Once all the RPi 0s are set up, check the list of clients on the RPi 4:
```sh
$ sudo chronyc clients
Hostname                      NTP   Drop Int IntL Last     Cmd   Drop Int  Last
===============================================================================
localhost                       0      0   -   -     -       7      0  10   21m
172.27.0.1                      8      0   8   -   919       0      0   -     -
172.27.0.2                      4      0   6   -   101       0      0   -     -
172.27.0.3                      3      0   6   -    14       0      0   -     -
172.27.0.4                      1      0   -   -    22       0      0   -     -
```

It should now show all four clients.

In addition, make sure that:
* you both (re)started and enabled `systemd-timesyncd` on the RPi 0s;
* the `Time zone` is set correctly on all the RPis;
* `System clock synchronized` shows `Yes` and `NTP service` shows `active` in `timedatectl` on all the RPis;
* there are no errors in the logs (`sudo systemctl status systemd-timesyncd` and `journalctl -u systemd-timesyncd`);
* no other NTP services are installed/running on the RPis.