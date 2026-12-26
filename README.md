# Network Incident Investigation & Forensics

A cybersecurity case-study portfolio demonstrating network traffic analysis, SIEM-based investigation, evidence correlation, incident reconstruction and defensive mitigation.

**Tools:** Wireshark · Nmap · Splunk · NetFlow · Kali Linux · Ubuntu · CyberChef · MITRE ATT&CK

## Investigations

| Case | Objective | Technical outcome |
| --- | --- | --- |
| [01 — Network reconnaissance and SSH investigation](case-studies/01-reconnaissance-and-ssh.md) | Investigate suspicious activity in an isolated Kali/Ubuntu lab | Correlated ARP, TCP SYN and SSH traffic with server authentication logs; mapped behavior to ATT&CK and verified the effectiveness of a firewall countermeasure. |
| [02 — SIEM-based research portal investigation](case-studies/02-siem-incident-investigation.md) | Investigate unusual portal traffic and suspicious workstation activity using a synthetic evidence package | Correlated network, IDS, firewall, DNS and host evidence; normalized timestamps and reconstructed the incident timeline to support response decisions. |

## Investigation workflow

1. Establish the lab scope and register evidence sources.
2. Examine packet captures and network-flow records for suspicious patterns.
3. Correlate network events with authentication, firewall, IDS and endpoint logs.
4. Normalize timestamps and reconstruct the sequence of events.
5. Evaluate findings, map relevant behavior to MITRE ATT&CK and identify appropriate mitigations.

## Selected evidence

### Packet-level detection — Wireshark

![TCP SYN packets targeting multiple ports on the Ubuntu lab host](evidence/wireshark-syn-scan.jpeg)

Filtering initial TCP SYN packets exposed a pattern of repeated connection attempts across destination ports. Linux authentication logs supplied additional evidence of the subsequent failed SSH attempts.

### Cross-source security event correlation — Splunk

![Splunk search combining IDS alerts and firewall and proxy events](evidence/splunk-cross-source-correlation.png)

The combined search aligned IDS alerts with firewall and proxy decisions. This connected excessive SYN traffic, abnormal UDP volume and HTTP request-rate anomalies to the corresponding network controls.

## Detection engineering

- [Wireshark display filters](detection/wireshark-filters.md)
- [Splunk SPL searches](detection/splunk-searches.md)
- [Proposed Snort detection rule](detection/proposed-snort-rule.md)

## Security relevance

These investigations demonstrate practical skills applicable to SOC alert triage, network forensics and incident response: identifying suspicious patterns, building evidence-backed timelines, evaluating the significance of alerts and recommending controls that reduce exposure.

## Project context

Completed as collaborative Network Security and Forensics coursework (September–October 2026). Case 01 uses an authorized, isolated virtual lab; Case 02 uses a supplied synthetic incident dataset. Selected original evidence screenshots and documented queries are included; the original reports and raw evidence packages are not redistributed.

**Menahal Saghir Chaudhry** · [Portfolio](https://menahal.me) · [LinkedIn](https://www.linkedin.com/in/msc-menahal/)
