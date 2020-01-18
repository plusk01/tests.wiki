Robot Networking
================

```
+--------------+   eth0  +--------------+
| base station +---------+    router    |
+--------------+         +-----+--------+
                               |
+---------------------------------------+
|                              | wlan0  |
|   +-----------+  eth0 +------+----+   |
|   |     B     +-------+     A     |   |
|   +-----------+       +-----------+   |
+---------------------------------------+
```

Suppose you have two devices: `A` and `B`. Device `A` has two NICs (network interface cards): `nic0` and `nic1`. Device B is connected to A via `nic1`, and A is connected to an external network via `nic0`.

You would like device B to have access to the external network that device A is connected to via `nic0`. There are three methods that come to mind:
- **bridging**: Useful if you would like device B to be on the same subnet as the external network (i.e., there is only one network, really)
- **routing**: Essentially turns device A into a router and creates a separate, internal subnet for device B (two networks)
- **VPN**: Creates a tunnel---is often overkill.


### Bridging

- https://askubuntu.com/questions/62027/how-do-i-bridge-network-interfaces

##### Challenges with bridges with `wlan0`:
- brctl wlan0 4addr: https://serverfault.com/a/554663

### Routing

Also referred to as Internet Connection Sharing (ICS)

- Sharing: https://medium.com/@TarunChinmai/sharing-internet-connection-from-a-linux-machine-over-ethernet-a5cbbd775a4f

- static route for devices connected to external network: https://www.tp-link.com/us/support/faq/560/

- ROS: https://answers.ros.org/question/256435/connect-two-networks-with-one-roscore/
- ROS: https://risc.readthedocs.io/2-ros-network-wifi-ethernet.html

### VPN

- https://community.openvpn.net/openvpn/wiki/BridgingAndRouting

## NetworkManager

The goal of NetworkManager (which ships with Ubuntu) is to make network configuration dead easy, and it largely succeeds. However, it's trash for robots: for wifi devices, NetworkManager will periodically scan the network about every 2 minutes to find new networks. When investigated on one robotic system (VICON/ROS master on base station computer via ethernet, drone via wifi), a latency of about 3 seconds was measured during these scans. We recommend disabling NetworkManager and using `/etc/network/interfaces` to manage NICs, with `wpa_supplicant` to manage wireless authentication.

To turn off NetworkManager, use the following systemd command
```bash
$ sudo systemctl stop NetworkManager
```
Note that NetworkManager will still start again on the next reboot. To make this persistent, use
```bash
$ sudo systemctl disable NetworkManager
```

## wpa_supplicant

- p2p-dev-wlan0, `p2p_disabled=1` in `/etc/wpa_supplicant.conf`, and the fact that [it doesn't work until v2.5](https://bugs.launchpad.net/ubuntu/+source/wpa/+bug/1769231) (but it's not really a problem, just an inconvenience)

- stanza
- priority: attempts to connect to higher priority networks first.

- https://unix.stackexchange.com/a/344788

## Useful commands

### wifi

- `iw list` -- shows a bunch of information about your NIC, including capabilities and frequencies
- `iwlist` -- included in `wireless-tools` package; shows similar info (but you should favor `iw`)
- `iw dev wlan0 link` -- shows RSSI