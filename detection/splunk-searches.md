# Splunk SPL — Incident Investigation

[Case 02](../case-studies/02-siem-incident-investigation.md) · [Repository overview](../README.md)

The following searches are transcribed from the original Splunk screenshots. They use the coursework evidence filenames and the original `main` index. To repeat the exercise, use an authorized copy of the synthetic evidence, configure CSV field extraction and timestamps, and adapt the index and field names to your environment.

## Firewall and proxy decisions

```spl
index=main source="E04_firewall_proxy.csv"
| table _time id device src src_port dst dst_port protocol action detail
| sort _time
```

Review denied connections, rate limiting and permitted external sessions.

## IDS alerts

```spl
index=main source="E05_ids.csv"
| table _time alert_id sensor signature src_ip dst_ip severity evidence_ref
| sort _time
```

Examine alert signatures, severity, source/destination information and supporting evidence references.

![IDS alert search](../evidence/splunk-ids-alerts.jpeg)

## DNS activity

```spl
index=main source="E03_dns.csv"
| table _time id client query answer
| sort _time
```

Associate DNS lookups with workstation and external-connection evidence.

![DNS investigation](../evidence/splunk-dns.png)

## Browser history

```spl
index=main source="E07_browser_history.csv"
| eval normalized_utc=strftime(_time-14400,"%Y-%m-%d %H:%M:%S")
| table normalized_utc id extracted_host activity url
| sort normalized_utc
```

Compare browser activity with DNS, proxy and firewall events.

## Windows host events

```spl
index=main source="E06_windows_host.csv"
| rex field=_raw "^(?<event_id>H[0-9]+),"
| eval normalized_utc=strftime(_time-14400,"%Y-%m-%d %H:%M:%S")
| table normalized_utc event_id user process detail
| sort normalized_utc
```

Correlate the session, file access and external network activity.

![Windows host investigation](../evidence/splunk-windows-host.png)

**Timestamp handling:** The original exercise subtracted 14,400 seconds to align host and browser records with other records. This is specific to how timestamps were ingested in that exercise; if Splunk already parsed their UTC+04:00 offsets correctly, do not subtract the offset again. Validate ingestion and display time zones before correlating logs.

## Combined IDS and firewall/proxy search

```spl
index=main (source="E04_firewall_proxy.csv" OR source="E05_ids.csv")
| rex field=_raw "^(?<alert_id>A[0-9]+),"
| eval event_id=coalesce(alert_id,id)
| eval event_type=if(source="E05_ids.csv","IDS Alert","Firewall/Proxy")
| eval description=coalesce(signature,detail)
| table _time event_type event_id description src dst action severity
| sort _time
```

Align alert signatures and firewall/proxy decisions by event time. Fields such as `src` and `dst` in the original combined result may be empty on IDS rows due to the different source schemas; review the corresponding IDS-specific search for those values.

![Combined SIEM result](../evidence/splunk-cross-source-correlation.png)
