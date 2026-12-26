# Proposed Snort detection rule — excessive TCP SYN activity

[Case 02](../case-studies/02-siem-incident-investigation.md) · [Repository overview](../README.md)

The following proposed threshold-based detection rule was documented during the research-portal investigation in response to the excessive SYN-rate alert.

```text
alert tcp any any -> 10.20.1.20 443 (msg:"Possible excessive TCP SYN traffic to research portal"; flags:S; flow:stateless; detection_filter:track by_src,count 20,seconds 60; sid:1000001; rev:1;)
```

| Component | Purpose |
| --- | --- |
| Destination | Synthetic portal address and HTTPS port |
| TCP SYN flag | Inspect packets with the SYN flag set |
| Stateless inspection | Match activity without requiring an established session |
| Detection filter | Track matching packets per source over a defined interval |

This is a proposed rule, not a validated production detection. Tune thresholds using authorized baseline traffic and validate the rule in the chosen Snort version before deployment.
