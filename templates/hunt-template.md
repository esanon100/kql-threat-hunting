# Hunt: <name, e.g. Brute-force detection>

**Date:** <YYYY-MM-DD>   **Table:** DeviceLogonEvents   **Time range:** <e.g. last 24h>

## Hypothesis
<One testable sentence. e.g. "External IPs are brute-forcing our VMs over the network.">

## Query
```kql
// paste your commented query here
```

## Findings
| Indicator | Value |
|---|---|
| Source IP | <x.x.x.x> |
| Target | <target-vm> |
| Accounts | <accounts tried> |
| Window (UTC) | <start> – <end> |
| Result | <failed only / succeeded> |

<2–3 sentences on what happened, and whether it's brute force, a spray, or a false positive.>

## Pivot
<What you checked next and what it showed.>

## Recommended actions
- <e.g. block IP at NSG, reset password, isolate VM>

## What I learned
<One or two lines. Recruiters love this part.>
