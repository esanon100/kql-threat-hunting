# Module 1: Foundations

## Logs, in one sentence
Logs are digital receipts of everything that happens on a system. Every log answers three questions: **what** happened, **when**, and **who or what** caused it.

| Question | DeviceLogonEvents column |
|---|---|
| When? | `Timestamp` / `TimeGenerated` |
| What? | `ActionType`, `FailureReason`, `LogonType` |
| Who / what? | `AccountName`, `RemoteIP`, `InitiatingProcessFileName` |
| Where? | `DeviceName` |

## How logs are stored
A **Log Analytics workspace** works like a huge cloud spreadsheet:

| Excel | Log Analytics |
|---|---|
| Workbook | Workspace |
| Sheet / tab | Table (DeviceLogonEvents, SigninLogs, …) |
| Row | One event (a record) |
| Column | A field (Timestamp, AccountName, …) |

The lab workspace keeps data for **730 days** (2 years). Data older than the retention period is gone.

## Why a query language, not a spreadsheet
- **Scale:** the lab's DeviceLogonEvents table held about 1.85 million rows in 90 days. Excel stops at 1,048,576.
- **Automation:** Sentinel runs saved queries on a schedule and creates alerts when they return rows.

## Queries

```kql
// What columns does a table have? (its schema)
DeviceLogonEvents
| getschema
```

```kql
// Sparse data: not every row fills every column
DeviceLogonEvents
| where TimeGenerated > ago(1d)
| summarize Total = count(), RowsWithRemoteIP = countif(isnotempty(RemoteIP))
```

**My result:** 20,418 logon events, of which 9,001 (about 44%) had a RemoteIP. The other ~56% are local and service logons, which have no remote address. A blank column isn't broken data. It just doesn't apply to that event.

## Mistake I made and fixed
I typed `Ago(1d)` and got *Unknown function: 'Ago'*. KQL functions are case-sensitive and lowercase: `ago(1d)`.
