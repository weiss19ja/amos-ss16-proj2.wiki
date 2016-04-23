# Driver Installation

First, install the following two packages: `hostapd udhcpd`

We need to find out the name of the wireless interface via `ifconfig`. The default is `wlan0` but based on kernel version and available network interfaces this may differ.

Second, we need a driver that supports access point mode for the Edimax Wireless stick. Use the `lsusb` command to check the chipset of the dongle. If it's RTL8188CUS, you've found the right manual!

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

For now we will create a secured network. We can later change this to allow everyone access to the rover. Edit /etc/hostapd/hostapd.conf:

    interface=wlan0
    driver=nl80211
    ssid=ROVER
    hw_mode=g
    channel=6
    macaddr_acl=0
    auth_algs=1
    ignore_broadcast_ssid=0
    wpa=2
    wpa_passphrase="n0t 53cur3"
    wpa_key_mgmt=WPA-PSK
    wpa_pairwise=TKIP
    rsn_pairwise=CCMP

Remember not to use the actual `wpa_passphrase` from above, use your own password!
    
As a next step, the hostap daemon should be enabled in /etc/default/hostapd:

    DAEMON_CONF="/etc/hostapd/hostapd.conf"

# Starting the services