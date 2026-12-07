# Hunt: Failed logins by source IP

**Module:** 2 (capstone)   **Table:** DeviceLogonEvents   **Time range:** last 24 hours

## Hypothesis
Internet-facing lab VMs are receiving password-guessing attempts from external IPs.

## Query
```kql
// Last 24h → failed logons from the internet → count per IP → 10 worst
DeviceLogonEvents
| where TimeGenerated > ago(24h)
| where ActionType == "LogonFailed" and RemoteIPType == "Public"
| summarize FailedCount = count() by RemoteIP
| top 10 by FailedCount desc
```

`RemoteIPType == "Public"` keeps only internet sources, which also drops blank RemoteIPs (local logons) in one condition.

## Findings (lab run, Nov 27, 2026)
Adding `Accounts = dcount(AccountName)` to the `summarize` line shows **how** each IP attacked:

| RemoteIP | Failed logons | Different accounts | Pattern |
|---|---|---|---|
| 80.94.95.83 | 360 | 7 | Brute force (few accounts, many tries) |
| 109.160.32.174 | 176 | 62 | Password spraying (many accounts) |
| 185.146.212.243 | 99 | 3 | Brute force |
| 76.91.245.179 | 91 | 3 | Brute force |

Without the `Public` filter, the #2 result was a **blank** RemoteIP (203 failures): local logons grouped together, not an attacker.

## What I learned
- The jump from Module 2 to threat hunting is `summarize`. Without it, the query returns 10 individual events. With it, it returns 10 attackers.
- `dcount(AccountName)` separates brute force (one account hammered) from password spraying (many accounts, few tries each).
- Check for sparse data before trusting a "top" list.

## Next pivot
Did any of these IPs also have a `LogonSuccess`? That's the breakthrough check covered in Module 4.
