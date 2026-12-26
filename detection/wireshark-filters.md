# Wireshark display filters

[Case 01](../case-studies/01-reconnaissance-and-ssh.md) · [Repository overview](../README.md)

These filters were used in the original isolated lab. The addresses refer only to virtual lab systems.

## Host discovery

```wireshark
arp
```

Inspect ARP requests and replies associated with the discovery stage.

## Initial TCP SYN packets

```wireshark
ip.src == 192.168.128.3 && ip.dst == 192.168.128.2 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```

View initial connection attempts from the controlled Kali VM to the Ubuntu VM. Examine the spread of destination ports and timing rather than treating a SYN packet by itself as evidence of a scan.

![Filtered TCP SYN traffic](../evidence/wireshark-syn-scan.jpeg)

## SSH communication

```wireshark
ip.addr == 192.168.128.3 && ip.addr == 192.168.128.2 && tcp.port == 22
```

Isolate SSH connections, then correlate the connection metadata with server authentication logs to determine the actual authentication outcome.

![Filtered SSH traffic](../evidence/wireshark-ssh-traffic.png)
