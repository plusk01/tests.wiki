Networking
==========

## VPN

## Bridge vs ICS/routing

- https://askubuntu.com/questions/62027/how-do-i-bridge-network-interfaces
- brctl wlan0 4addr: https://serverfault.com/a/554663

- ROS: https://answers.ros.org/question/256435/connect-two-networks-with-one-roscore/
- ROS: https://risc.readthedocs.io/2-ros-network-wifi-ethernet.html

- Sharing: https://medium.com/@TarunChinmai/sharing-internet-connection-from-a-linux-machine-over-ethernet-a5cbbd775a4f

## NetworkManager

How to turn off:

```bash
sudo systemctl disable NetworkManager
sudo systemctl stop NetworkManager
```

## wpa_supplicant

- p2p-dev-wlan0, `p2p_disabled=1` in `/etc/wpa_supplicant.conf`, and the fact that [it doesn't work until v2.5](https://bugs.launchpad.net/ubuntu/+source/wpa/+bug/1769231) (but it's not really a problem, just an inconvenience)

- stanza
- priority

- https://unix.stackexchange.com/a/344788

## Useful commands

### wifi

- `iw list` -- shows a bunch of information about your NIC, including capabilities and frequencies
- `iwlist` -- shows similar info
- `iw dev wlan0 link` -- shows RSSI