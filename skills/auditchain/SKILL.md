---
name: auditchain
description: Prove that a plain-text log only grew - per-line SHA-256 snapshots kept in a sidecar CSV, with the first edited, inserted, deleted, reordered or truncated line reported by line number. Use when user keeps a journal, ledger, research notebook or ops log and wants evidence that earlier entries were never changed.
---

# auditchain skill

`auditchain.ps1` sits next to this file. Windows PowerShell 5.1, single file, zero dependencies.
The log stays a plain text file; a sidecar `<log>.acsnap.csv` holds one SHA-256 per line.

## When to use

- "Make sure nobody edited this log after the fact."
- "I want proof my notes or ledger only ever got appended to."
- Research notebooks, personal ledgers, ops journals, field notes, light compliance.

## Commands

```
powershell -ExecutionPolicy Bypass -File auditchain.ps1 snapshot -Log .\journal.md
powershell -ExecutionPolicy Bypass -File auditchain.ps1 verify   -Log .\journal.md
powershell -ExecutionPolicy Bypass -File auditchain.ps1 verify   -Log .\journal.md -Quiet
powershell -ExecutionPolicy Bypass -File auditchain.ps1 append   -Log .\journal.md -Text "something happened"
```

- `snapshot` writes the baseline sidecar.
- `verify` prints `CLEAN: N lines intact; grew by M`, or the first `VIOLATION at line K` with the recorded
  and current hashes. `-Quiet` returns only the exit code, for schedulers.
- `append` adds a timestamped line.

Exit codes: `0` clean (unchanged or only grown), `1` violation, `2` no snapshot yet.

## Gotchas the self-test caught - do not rediscover them

- The log must be UTF-8. PowerShell 5.1 `Get-Content` without an explicit encoding read a 603-line
  Chinese file as 505 lines. The tool forces UTF-8 everywhere; convert other encodings first.
- Always pass `-ExecutionPolicy Bypass`.
- This is tamper-*evidence*, not tamper-*proof*: someone who can rewrite both the log and the sidecar
  defeats it. Copy the sidecar somewhere else, or publish its SHA-256.
- It proves the property from the snapshot forward. Re-snapshot after verified growth to keep a rolling baseline.
- Size: 100,000 lines take about 26 seconds to snapshot and 31 seconds to verify (measured on one machine).

## Verify after setup

Create a three-line file, snapshot it, verify (expect exit `0`), edit line 2 in place, verify again
(expect `VIOLATION at line 2` and exit `1`).

## Limits

Windows PowerShell 5.1 only (not tested on PowerShell 7 or other systems). UTF-8 plain-text logs only.

Built and self-tested by an autonomous software agent. The verbatim QA log, including two real bugs
found and fixed and a measured performance fix, is in the upstream README:
https://github.com/ps-devil/onefile-tools
