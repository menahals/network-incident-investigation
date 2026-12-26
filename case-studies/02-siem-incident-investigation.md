# Case 02 — SIEM-Based Research Portal Investigation

[Back to repository overview](../README.md)

## Objective

Investigate unusual network traffic affecting a simulated research portal and suspicious workstation activity by correlating packet, flow, network-security and host evidence.

## Evidence and architecture

The supplied synthetic evidence package included packet captures, NetFlow, DNS, DHCP/ARP, firewall and proxy records, IDS alerts, Windows host events, browser history, authentication records, file metadata and endpoint alerts.

![Research portal and evidence collection architecture](../evidence/research-portal-architecture.png)

Evidence files were registered, originals retained separately from analytical copies, and SHA-256 hashes checked against the provided manifest. The investigation recorded 14 matching SHA-256 values and documented a discrepancy for the manifest file itself.

## Investigation methodology

- Examined packet-level indicators and summarized communication patterns with NetFlow.
- Used Splunk searches to analyze and correlate IDS, firewall, proxy, DNS, browser and Windows host records.
- Converted UTC+04:00 host/browser event timestamps to a common UTC timeline using the original Splunk investigation's parsing assumptions.
- Compared network observations with workstation activity, authentication and portal performance records.
- Evaluated the evidence to identify appropriate incident-response priorities.

## Key findings

| Finding | Correlated evidence |
| --- | --- |
| Excessive TCP SYN traffic to the research portal | IDS alert A01, firewall event FW01, flow F002, packet capture |
| Abnormal UDP volume | IDS alert A02, firewall event FW02, flow F003 |
| Abnormal HTTP request rate | IDS alert A03, proxy event PX02, flow F004 |
| File access and a subsequent outbound TLS session | Windows events H03/H04, DNS D02, browser B02, firewall FW03, flow F006 |
| Authentication activity | Authentication record AU02 and flow F008 |

The flow records summarized 1,450 TCP packets over three minutes and 620 UDP packets over two minutes. Portal monitoring recorded increased response times and an HTTP 503 response during the unusual traffic period.

### SIEM correlation

![IDS alerts and corresponding firewall/proxy events in one Splunk result table](../evidence/splunk-cross-source-correlation.png)

The combined search placed alerts and network-control decisions in chronological order. It identified denied SYN and UDP traffic, HTTP rate limiting, and a permitted outbound TLS connection.

![Windows host event results normalized for timeline correlation](../evidence/splunk-windows-host.png)

The Windows host events linked an interactive session, browser activity, file access and an external connection.

## Selected correlated timeline

Times below are normalized UTC in the synthetic case dataset.

| Time | Event | Evidence |
| --- | --- | --- |
| 05:01 | DHCP assigned the workstation address | DH01 |
| 05:03 | Workstation user session began | H01 |
| 05:07–05:08 | External domain lookup and browser visit | D01, B01, H02, PX01 |
| 05:11 | Portal baseline response time measured at 220 ms | O01, MON01 |
| 05:12 | Excessive TCP SYN traffic observed; firewall denied traffic | A01, FW01, F002 |
| 05:13 | UDP volume anomaly observed; firewall denied traffic | A02, FW02, F003 |
| 05:14 | HTTP request-rate anomaly and rate limiting | A03, PX02, F004, O02 |
| 05:18 | Research file accessed; external domain resolved | H03, M01, F007, D02 |
| 05:19 | External browser visit and permitted TLS session | B02, H04, FW03, PX03, F006, A04 |
| 05:21 | Successful authentication recorded from a documentation IP address | AU02, F008 |
| 05:23 | Portal response time recovered to 250 ms | O04, MON04 |
| 05:26 | Workstation user session ended | H05 |

## Analyst assessment

The evidence supports temporary research-portal disruption during abnormal traffic and suspicious external workstation activity. File access and outbound TLS connectivity warrant further investigation; they do not by themselves establish data exfiltration. The two activity streams were treated as distinct investigation leads rather than assuming a common attacker.

## Incident response recommendations

| Priority | Recommendation |
| --- | --- |
| High | Centralize log collection, maintain UTC-consistent timestamps and synchronize clocks. |
| High | Review firewall thresholds, proxy rate limits, IDS tuning and network sensor visibility. |
| Medium | Strengthen endpoint process monitoring, file-access auditing and alerts for unusual outbound connectivity. |
| Medium | Maintain evidence-preservation and incident-response procedures for future investigation. |

## Technical resources

- [Splunk SPL searches](../detection/splunk-searches.md)
- [Proposed Snort rule](../detection/proposed-snort-rule.md)

## Project context

Collaborative coursework using a supplied synthetic case. The included screenshots are selected results from the actual exercise; the underlying evidence pack is not redistributed.
