[README.md](https://github.com/user-attachments/files/36067830/README.md)
# KQL Threat Hunting

KQL queries and threat-hunting write-ups from hands-on SOC labs in **Microsoft Sentinel** and **Microsoft Defender for Endpoint**, run against live Azure VMs in The Cyber Range.

Every query is commented in plain English: what it looks for, why an analyst would run it, and what a suspicious result looks like.

## Progress

| Module | Focus | Status |
|---|---|---|
| [`01-foundations`](01-foundations/) | Logs, tables, the Log Analytics workspace, sparse data | ✅ Complete |
| [`02-kql-fundamentals`](02-kql-fundamentals/) | Filtering, time windows and UTC, sorting, aggregation, readable results | ✅ Complete |
| [`03-devicelogonevents`](03-devicelogonevents/) | Schema, LogonType, FailureReason, Protocol, AdditionalFields | ✅ Complete |
| `04-threat-hunting` | Brute force, password spray, external access, privilege escalation, lateral movement | 🔄 In progress |
| `05-advanced` | `join`, `let`, time-series analysis | ⏳ Up next |
| `06-investigations` | Full incident write-ups with timelines and IOCs | ⏳ Up next |

## Featured hunt

**[Failed logins by source IP](02-kql-fundamentals/hunt-failed-logins-by-ip.md):** turning thousands of raw logon events into a ranked list of attacking IPs, and telling brute force apart from password spraying.

```kql
// Top 10 external IPs by failed logons in the last 24 hours
DeviceLogonEvents
| where TimeGenerated > ago(24h)
| where ActionType == "LogonFailed" and RemoteIPType == "Public"
| summarize FailedCount = count() by RemoteIP
| top 10 by FailedCount desc
```

## What I'm practicing

- Filtering with `where`, `has` vs `contains`, `in`, and parentheses in `and`/`or` logic
- Time-bounded investigations with `ago()`, `between` and `datetime()`, converting Eastern time to UTC
- Turning events into patterns with `summarize`, `count()`, `dcount()`, `min()` and `max()`
- Making results readable with `project`, `extend` and `case()`
- Troubleshooting: `getschema`, `distinct`, and rebuilding a query one filter at a time

## Data handling

Environment-specific details (tenant, subscription and workspace IDs, internal hostnames, usernames) are replaced with placeholders such as `<target-vm>` and `<user>`. Public attacker IPs from internet brute-force traffic are kept as observed.

## Skills

KQL · Microsoft Sentinel · Defender for Endpoint · Log Analytics · threat hunting · incident documentation
