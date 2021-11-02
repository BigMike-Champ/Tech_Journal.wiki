# Wireguard Lab

# AWS Console
 To setup the AWS instance use the following steps:

* Access the AWS console
* Select Launch an EC2 instance
* Select the t2.micro tier instance
* Select the ubuntu 20.04
* Add a custom tcp port to the security group allowing access to ICMP and 5900/UDP
* Create a custom key pair and download it

# Wire guard Installation

* Install run to get the wireguard package

```sudo apt-get install wireguard```

# Key Pair Creation

* Run on both Boxes
```
sudo -i 
cd /etc/wireguard
mask 077: wg genkey | tee privatekey | wg pubkey > publickey
```

# Setting up the Interface

## LAN

Run the following commands 

```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```

Then
```
wg set wg0 peer (AWS Machine public key) allowed-ips
10.0.101.1/32 endpoint [Amazon hostname]:51900
```

Run the following command to save the file
```
wg showconf wg0 | tee /etc/wireguard/wg0.con
```

Add the following lines to the wg0.conf file
```
Address = [Assigned IP]

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o eth160 -j MASQUERADE
```
Then run the following command to forward connections when wanted

```
sysctl -w net.ipv4.ip_forward=1
sysctl -p
```

## AWS

Run the following commands on the  AWS Box to setup the interface
 ```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```

The run the commands
```
wg set wg0 peer (xubuntu-lan public key) allowed-ips
10.0.101.2/32 endpoint 10.0.5.6:51900
```
Then run 
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
Add the following lines to the wg0.conf file
```
Address = [IP]

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

```

The restart the interface 
```
wg-quick down wg0
wg-quick up wg0
```



[Configs](https://github.com/BigMike-Champ/Tech_Journal/tree/master/Wireguard%20Confs)




# REFLECTION:
An interesting part of this lab was the ability to link a LAN box to a remote AWS deployment and how this required minimal steps for effective integration into the environment. I could see this being applied more widely as the remote period continues and as security is increased for cloud deployments. 