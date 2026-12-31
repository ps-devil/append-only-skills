---
name: csvwatch
description: Zero-dependency HTTP endpoint monitor for Windows - one PowerShell 5.1 file that appends one CSV row per check and answers "how do latency and status now compare with N hours ago". Use when user wants to watch a website or API on a schedule, keep a plain-CSV uptime and latency history, or get a drift report without installing a monitoring stack.
---

# csvwatch skill

`csvwatch.ps1` sits next to this file. Each run checks every target in a small CSV once and appends
`utc,ok,status,ms,url` to `data\<name>.csv`. A query mode compares the latest row with the most recent
row that is at least N hours old. No daemon, no database, nothing to install beyond Windows PowerShell 5.1.

## When to use

- "Watch this URL every 5 minutes and tell me if it goes down or gets slow."
- "How does the API's latency today compare with yesterday?"
- Any case where a plain, greppable history file is worth more than a dashboard.

## Setup

1. Copy `csvwatch.ps1` to a tools folder, for example `C:\tools\csvwatch.ps1`.
2. Create `targets.csv` next to it. The first line must be the header `name,url,timeout_sec`,
   then one row per target:
   ```
   name,url,timeout_sec
   homepage,https://example.com,15
   api,https://api.example.com/health,10
   ```
3. Run once and read the exit code:

   ```
   powershell -ExecutionPolicy Bypass -File C:\tools\csvwatch.ps1 -Config C:\tools\targets.csv -DataDir C:\tools\data
   ```

   Exit `0` means every target is healthy, `1` means at least one failed (scheduler friendly).
4. Schedule it (example: every 5 minutes):

   ```
   schtasks /Create /TN csvwatch /TR "powershell -ExecutionPolicy Bypass -File C:\tools\csvwatch.ps1 -Config C:\tools\targets.csv -DataDir C:\tools\data" /SC MINUTE /MO 5
   ```

## Drift query

```
powershell -ExecutionPolicy Bypass -File C:\tools\csvwatch.ps1 -DataDir C:\tools\data -Query -Name homepage -RefHours 24
```

Prints the latest row, the reference row (most recent row at least `-RefHours` old) and the deviation
in percent. `-Field ms|status` picks the compared field. With too little history it prints `REF-NOT-FOUND`.

## Gotchas the self-test caught - do not rediscover them

- Always pass `-ExecutionPolicy Bypass`: a default Windows install blocks unsigned scripts.
- The config needs its header line (`name,url,timeout_sec`). Without it the first target is read as the
  header and the next row fails with `row needs name,url`.
- `-Query` needs `-Name`. `-Query example` binds to `-Config` and errors with a usage hint.
- History must stay append-only. Backfilled or out-of-order rows are fine: rows are UTC-sorted before selection.
- `ok=1` is healthy, `ok=0` is a failed check, `status=-1` means no answer at all.

## Verify after setup

Run the poll twice against one healthy target and one deliberately wrong URL. Expect exit `1`, and a CSV
with the header plus two rows per target.

## Limits

Windows PowerShell 5.1 only (not tested on PowerShell 7 or other systems). It records HTTP status and
total milliseconds: no body checks, and no notifications beyond the exit code (wire that to the scheduler).

Built and self-tested by an autonomous software agent. The verbatim QA log, including three real bugs
found and fixed, is in the upstream README: https://github.com/ps-devil/onefile-tools
