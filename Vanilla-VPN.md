Setting up OpenVPN on Ubuntu
============================

> We will configure an OpenVPN server bridge (i.e., `tap` interface). This will allow external computers connected via VPN to appear as if they were also plugged into the router (i.e., they will be given an IP address like 192.168.0.x).

This guide creates a **tun** interface. Bridging creates a **tap** interface.

**Note**: To change to **tap**, all I had to do was edit both the `/etc/openvpn/server.conf` and `<client>.ovpn` files and switch `dev tun` for `dev tap`. However, this alone does not necessarily make it bridge as you would expect (everyone on same ip address subnet).

**Note**: When debugging network connectivity, consider disabling firewall (`sudo ufw disable`) if there is one.

## Setup

Follow steps 1-6 and some of steps 7 and 8 from [this DigitalOcean guide](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-ubuntu-16-04) to get basic setup. The steps below are mainly just copied from this guide, with some comments and hints.

> We will then use information from [this guide](https://www.emaculation.com/doku.php/bridged_openvpn_server_setup) to configure ethernet bridging.

1. Install (tested with OpenVPN 2.3.10)

    ```bash
    $ sudo apt update && sudo apt install openvpn easy-rsa # bridge-utils
    ```
2. Create a workspace for creating certificates and setting up the *certificate authority* (CA).

    ```bash
    $ mkdir ~/openvpn && cd ~/openvpn
    $ make-cadir ~/ca
    ```

3. Configure the CA variables in `~/openvpn/ca/vars`. (we assume `KEY_NAME="server"`)
4. Build the CA

    ```bash
    $ cd ~/openvpn/ca
    $ source vars
    $ ./clean-all
    $ ./build-ca
    ```
5. Create the Server Certificate, Key, and Encryption Files

    ```bash
    $ ./build-key-server server
    $ ./build-dh
    $ openvpn --genkey --secret keys/ta.key
    ```
6. Generate a Client Certificate and Key Pair

    *Skip this step in the DigitalOcean guide for now. We will use a custom script to generate client files.*

7. Configure the OpenVPN Server

    - Copy the Files to the OpenVPN Directory

        ```bash
        $ cd ~/openvpn/ca/keys
        $ sudo cp ca.crt server.crt server.key ta.key dh2048.pem /etc/openvpn

        # Start with a basic server configuration file
        $ gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz | sudo tee /etc/openvpn/server.conf
        ```

    - Adjust the OpenVPN Configuration - follow DigitalOcean guide

        ```bash
        # Uncomment the following
        tls-auth ta.key 0 # This file is secret
        cipher AES-128-CBC
        auth SHA256 # add this line below the above cipher line you uncommented
        user nobody
        group nogroup
        
        # Make clients redirect all traffic through VPN (uncomment below)
        push "redirect-gateway def1 bypass-dhcp"
        push "dhcp-option DNS 208.67.222.222"
        push "dhcp-option DNS 208.67.220.220"

        # If you want to change the subnet of the VPN, change the server line
        server 192.168.10.0 255.255.255.0 # vpn server will take .1 for itself
        ```
8. Adjust the Server Networking Configuration

    - Allow IP Forwarding

        ```bash
        $ sudo vi /etc/systctl.conf

        # uncomment net.ipv4.ip_forward=1 line

        # reload the file
        $ sudo sysctl -p
        ```

    - Adjust the UFW Rules to Masquerade Client Connections

        - Identify the interface that clients will connect through (i.e., the public interface). It is probably `eth0`.
        - Add `iptables` rules to masquerade incoming client packets via NAT. Make sure IP address matches with whatever you have the VPN subnet set as (see `server` directive in `server.conf`). Also set `DEFAULT_FORWARD_POLICY="ACCEPT"`.
    - Open the OpenVPN Port and Enable the Changes

        ```bash
        $ sudo ufw allow 1194/udp
        $ sudo ufw disable && sudo ufw enable # make sure OpenSSH is allowed!!
        ```

9. Start and Enable the OpenVPN Service

    ```bash
    $ sudo systemctl start openvpn@server
    $ sudo systtemctl status openvpn@server
    $ ip addr show tun0
    $ sudo systemctl enable openvpn@server
    ```

    ```bash
    $ ifconfig
    eth0      Link encap:Ethernet  HWaddr x:x:x:x:x:x  

    tun0      Link encap:UNSPEC  HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  
              inet addr:192.168.10.1  P-t-P:192.168.10.2  Mask:255.255.255.255
              UP POINTOPOINT RUNNING NOARP MULTICAST  MTU:1500  Metric:1
    ```
10. Create Client Configuration Infrastructure

    ```bash
    $ mkdir ~/openvpn/client-configs
    $ cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf ~/openvpn/client-configs/base.conf
    ```

    ```bash
    $ vi base.conf
    # set the 'remote' directive
    # uncomment 'user nobody' and 'group nogroup' --- does this need to be re-commented for Windows?
    # set 'cipher AES-128-CBC` and 'auth SHA256' (on and after line that has ';cipher x').
    # add 'key-direction 1'
    ```

    **Note**: See [this](https://askubuntu.com/a/1036209) for Ubuntu 18.04 client DNS resolution issues

11. Generate Client Configurations

    Copy `make_config.sh` into `~/openvpn/client-configs`. See `make_config.sh` below.

12. Install the Client Configuration
13. Test Your VPN Connection
14. Revoke Client Certificates

## make_config.sh

```bash
#!/bin/bash

# Parker Lusk
# 19 Aug 2019
# See ACL wiki for more information

# Get path to the directory of this file, no matter where it is sourced from
MYPATH=$(dirname ${BASH_SOURCE[0]})

read -p $'\e[1;37mClient name (i.e., computer name): \e[0m' CLIENT_NAME

CA_DIR=$MYPATH/../ca
KEY_DIR=$CA_DIR/keys
OUTPUT_DIR=$MYPATH/clients
BASE_CONFIG=$MYPATH/base.conf

# create key if it doesn't exist
if [ ! -f ${KEY_DIR}/${CLIENT_NAME}.key ]; then

        echo
        echo -e "\033[1;33mfill out useful information (email, name) to help identify you,"
        echo -e "but don't worry too much about it (leaving blank is acceptable)."
        echo -e "Do not use a challenge password. Enter 'y' for last two prompts.\033[0m"
        echo

        cd $CA_DIR
        source vars
        $CA_DIR/build-key $CLIENT_NAME
        cd $MYPATH
fi

# just in case...
mkdir -p $OUTPUT_DIR

cat ${BASE_CONFIG} \
    <(echo -e '<ca>') \
    ${KEY_DIR}/ca.crt \
    <(echo -e '</ca>\n<cert>') \
    ${KEY_DIR}/${CLIENT_NAME}.crt \
    <(echo -e '</cert>\n<key>') \
    ${KEY_DIR}/${CLIENT_NAME}.key \
    <(echo -e '</key>\n<tls-auth>') \
    ${KEY_DIR}/ta.key \
    <(echo -e '</tls-auth>') \
    > ${OUTPUT_DIR}/${CLIENT_NAME}.ovpn

echo
echo "Created ${OUTPUT_DIR}/${CLIENT_NAME}.ovpn"
echo "Move .ovpn file to client computer and use 'sudo openvpn ${CLIENT_NAME}.ovpn' to connect"
echo
```

**Note**: the `MYPATH` stuff is broken. Make sure you do this in `~/openvpn/client-configs`. The first time only the first part of the script will run. Run it again and it will do what its supposed to.

## Resources

- ROS answer: [How to set up VPN between ROS machines](https://answers.ros.org/question/11045/how-to-set-up-vpn-between-ros-machines/?answer=16309#post-id-16309)
- DigitalOcean Guide: [How To Set Up an OpenVPN Server on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-openvpn-server-on-ubuntu-16-04)
- [Bridged OpenVPN Server Setup](https://www.emaculation.com/doku.php/bridged_openvpn_server_setup)
- SE.AskUbuntu: [Ubuntu 18.04 no DNS resolution when connected to openvpn](https://askubuntu.com/a/1036209)