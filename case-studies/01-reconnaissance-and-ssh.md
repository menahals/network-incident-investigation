# Case 01 — Network Reconnaissance and SSH Investigation

[Back to repository overview](../README.md)

## Objective

Investigate the progression from network discovery to attempted SSH authentication in an authorized, isolated environment, and determine how network and server evidence can support incident detection and response.

## Environment

| Component | Role |
| --- | --- |
| Kali Linux VM | Controlled traffic generation and packet capture |
| Ubuntu VM | Target host running OpenSSH |
| Host-only virtual network | Isolated lab connectivity |
| Nmap | Network and service discovery |
| Wireshark | Packet-level investigation |
| Linux SSH journal | Server-side authentication evidence |

## Analysis and findings

### 1. Network discovery and service identification

Nmap identified active hosts and an accessible SSH service on TCP port 22. ARP requests in the packet capture corroborated host discovery. Repeated TCP SYN packets directed at multiple destination ports corroborated the service scan.

![ARP requests captured during host discovery](../evidence/wireshark-arp-discovery.jpeg)

### 2. Authentication investigation

The captured TCP and SSH traffic showed connections to the exposed SSH service. Ubuntu's SSH journal recorded invalid-user and failed-password events originating from the same lab source.

![SSH traffic isolated using a Wireshark display filter](../evidence/wireshark-ssh-traffic.png)

![Repeated failed SSH authentication recorded in the Ubuntu journal](../evidence/ubuntu-ssh-authentication.jpeg)

The SSH connection was correlated across the packet capture and server logs using the source address, source port and adjusted timestamps. This established the progression from discovery to connection and failed authentication.

### 3. Reconstructed timeline

| Event | Supporting evidence |
| --- | --- |
| Host discovery | Nmap output and ARP requests |
| Service discovery | Nmap output and TCP SYN traffic across destination ports |
| Connection to exposed SSH service | TCP and SSH packet capture |
| Invalid-user and failed-password events | Ubuntu SSH journal and correlated connection metadata |
| Repeated authentication failures in an additional test | SSH journal entries |

A clock offset between the two virtual machines was accounted for when comparing network and server timestamps. The controlled authentication attempts were unsuccessful.

### 4. MITRE ATT&CK mapping

| Observed behavior | Technique |
| --- | --- |
| Network range scanning | [T1595.001 — Scanning IP Blocks](https://attack.mitre.org/techniques/T1595/001/) |
| Service discovery through port scanning | [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/) |
| Repeated incorrect SSH passwords | [T1110.001 — Password Guessing](https://attack.mitre.org/techniques/T1110/001/) |

### 5. Mitigation and validation

The team repeated the SSH connectivity test on an equivalent isolated network and applied a UFW firewall rule to deny SSH access from the test source.

| Validation | Before mitigation | After mitigation |
| --- | --- | --- |
| UFW status | Inactive | Active |
| SSH access from the test source | Password prompt reachable | Connection timed out |
| Exposure of TCP port 22 to the test source | Reachable | Blocked |

![SSH connectivity test after the firewall countermeasure](../evidence/ssh-mitigation-validation.jpeg)

## Security recommendations

- Restrict administrative services to trusted networks and authorized sources.
- Strengthen SSH authentication and monitor repeated failed login attempts.
- Correlate network-discovery indicators with authentication events when triaging suspicious activity.
- Synchronize system clocks to improve the reliability of forensic timelines.

## Technical resources

[Wireshark display filters](../detection/wireshark-filters.md)

## Project context

Collaborative coursework. My documented contribution included lab construction, evidence collection, attack reconstruction and MITRE ATT&CK mapping. Detection engineering and mitigation validation were completed as part of the team investigation.
