# Basics

First, install the following two packages: `hostapd udhcpd`

We need to find out the name of the wireless interface via `ifconfig`. The default is `wlan0` but based on kernel version and available network interfaces this may differ.

# DHCP daemon

Then configure the DHCP daemon via /etc/udhcpd.conf:

    start 192.168.0.2 # start of dhcp range. Pi is 192.168.0.1
    end   192.168.0.20 # 18 devices should be enough for a start
    interface wlan0 # use interface found out via ifconfig here
    opt subnet 255.255.255.0
    opt router 192.168.0.1 # the pi
    opt lease 86400 # one day lease time

Enable the daemon in /etc/default/udhcpd by setting 

    DHCPD_ENABLED="yes"

The Pi should have the static IP address 192.168.0.1. This should be set on boot. Edit the file /etc/network/interfaces and set the definition for the interface `wlan0` (or whatever ifconfig returned) to a static address:

    iface wlan0 inet static
      address 192.168.0.1
      netmask 255.255.255.0

Uncomment `allow-hotplug` and `wpa-conf` for this interface.

# hostapd configuration