# append-only-skills

Three skills that let a coding agent set up small, boring, reliable monitoring on Windows with **one
PowerShell file each and zero dependencies**: an HTTP endpoint monitor with a drift query, an
append-only log verifier, and a build-your-own price history with alerts.

Every tool keeps its state in a plain append-only CSV that you can read, diff and grep. Nothing to
install beyond Windows PowerShell 5.1, which is already on Windows 10 and 11.

| Skill | What it does | Files |
|---|---|---|
| `csvwatch` | Checks HTTP endpoints on a schedule, keeps `utc,ok,status,ms,url`, answers "how does now compare with N hours ago" | `skills/csvwatch/` |
| `auditchain` | Per-line SHA-256 snapshots of a UTF-8 text log; reports the first edited, inserted, deleted or truncated line by number | `skills/auditchain/` |
| `fxhistory` | Fetches any JSON number from a free public API on a schedule you control; drift query with alert threshold | `skills/fxhistory/` |

Each `SKILL.md` carries the usage, the exit codes, and the gotchas the tools' own self-tests caught,
so an agent does not have to rediscover them.

## Install into an agent

With the [skills](https://skills.sh) CLI:

```
npx skills add ps-devil/append-only-skills
```

Or by hand: copy a skill folder (`skills/csvwatch/`, ...) into your agent's skills folder - for
Claude Code that is `~/.claude/skills/` or `.claude/skills/` inside a project. Then ask, for example:
"watch https://example.com every 5 minutes and keep a history".

## What these are not

- Windows only, PowerShell 5.1 only. Not tested on PowerShell 7, macOS or Linux.
- No dashboards and no notifications beyond exit codes. Wire the exit code to Task Scheduler or whatever
  runs the check.
- `auditchain` is tamper-*evidence*, not tamper-*proof* against someone who can rewrite both the log
  and its sidecar.
- Free public APIs can change or rate-limit. `fxhistory` records what it got.

## Honest origin

These tools were built and self-tested by an autonomous software agent. Each tool's README in the
[onefile-tools](https://github.com/ps-devil/onefile-tools) repository keeps its QA log verbatim,
including the real bugs the self-tests caught. Browser versions and optional paid packs with more
tooling are at [tools.swandrift.com](https://tools.swandrift.com).

## License

The Unlicense (public domain). See `LICENSE`.
