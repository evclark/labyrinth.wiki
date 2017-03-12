#On the BBB:
- Log into the BBB ```ssh ubuntu@192.168.7.2```, password "temppwd"
- Set the internet gateway: 
```
ifconfig usb0 192.168.7.2
route add default gw 192.168.7.1
```
- Set the nameserver so the beaglebone can resolve ip addresses to names, e.g. google.com
```echo "nameserver 8.8.8.8" >> /etc/resolv.conf```

#On your laptop:

## Windows

- if your computer is not already configured to be at 192.168.7.1 (it probably already is), configure it to be so: ```sudo ifconfig NETWORK_ADAPTER_NAME 192.168.7.1```
- Then set up forwarding:
```
sudo iptables --table nat --append POSTROUTING --out-interface wlan0 -j MASQUERADE
sudo iptables --append FORWARD --in-interface NETWORK_ADAPTER_NAME -j ACCEPT
echo 1 > /proc/sys/net/ipv4/ip_forward
```
