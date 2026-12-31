---
name: fxhistory
description: Build your own price or exchange-rate history from any free JSON endpoint on Windows - one PowerShell 5.1 file, append-only CSV, and a drift query with an alert threshold. Use the user wants to track a number from a public API (crypto or FX prices, indexes, anything JSON) on a schedule they control, without accounts or API keys.
---

# fxhistory skill

`fxhistory.ps1` sits next to this file. Each run fetches every series in a small CSV, appends
`utc,value` to `data\<name>.csv`, and a query mode reports how far the latest reading moved since
N hours ago, optionally alerting past a threshold. Windows PowerShell 5.1, no accounts, no keys.

## When to use

- "Keep a daily history of this price / rate / number from a public API."
- "Alert me if BTC moves more than 5% in 24 hours."

## Setup

1. Copy `fxhistory.ps1` to a tools folder, for example `C:\tools\fxhistory.ps1`.
2. Create `series.csv` next to it. The first line must be the header `name,url,path,timeout_sec`;
   then one row per series, where `path` is a dotted lookup into the JSON. Two working no-key
   sources ship in `series.example.csv`:
   ```
   name,url,path,timeout_sec
   btcusd,https://api.coinbase.com/v2/prices/BTC-USD/spot,data.amount,15
   usdcny,https://open.er-api.com/v6/latest/USD,rates.CNY,15
   ```
3. Poll once:

   ```
   powershell -ExecutionPolicy Bypass -File C:\tools\fxhistory.ps1 -Config C:\tools\series.csv -DataDir C:\tools\data
   ```

4. Schedule it with `schtasks` (see the csvwatch skill for the pattern).

## Drift query with alert

```
powershell -ExecutionPolicy Bypass -File C:\tools\fxhistory.ps1 -DataDir C:\tools\data -Query -Name btcusd -RefHours 24 -AlertPct 5
```

Prints the latest and reference rows and the deviation in percent. `[ALERT]` is printed and the exit
code is `3` when the absolute deviation exceeds `-AlertPct`.

Exit codes: `0` ok, `1` fetch failure (or any uncaught error - read the output), `3` query alert tripped.

## Gotchas the self-test caught - do not rediscover them

- A fresh series reports `Insufficient history`; a window not yet covered reports `REF-NOT-FOUND`. Let history build first.
- Sources are free public APIs: they can change, rate-limit or drift. The tool records what it got and
  does not pretend to be an exchange feed. Check each source's terms.
- The config needs its header line (`name,url,path,timeout_sec`). Without it the first series is read as
  the header and the next row fails with `series.csv row needs name,url,path`.
- Always pass `-ExecutionPolicy Bypass`.

## Verify after setup

Poll once with the example series (expect two values and exit `0`). Query immediately (expect
`Insufficient history`). Change a URL to a wrong port and poll again (expect `FETCH-FAIL` and exit `1`).

## Limits

Windows PowerShell 5.1 only (not tested on PowerShell 7 or other systems). JSON endpoints only.

Built and self-tested by an autonomous software agent. The verbatim QA log is in the upstream README:
https://github.com/ps-devil/onefile-tools
