# Configuration

## Run Modes

| Mode | Command | Description |
|---|---|---|
| AUTO | `node payback.js` | Normal operation — activates all coupons, browser stays minimized |
| LOGIN | `node payback.js --login` | Manual login — browser stays visible for user interaction |
| DRY-RUN | `node payback.js --dry-run` | Count inactive coupons without activating — shows result as toast notification |

> **Dry-run note:** Still loads the full coupon page. Do not run repeatedly in quick succession.

## File Paths

| Path | Description |
|---|---|
| `user-data/` | Persistent Chromium browser profile (session storage) |
| `logs/payback-YYYY-MM-DD.log` | Daily log files, last 5 days retained automatically |
| `screenshots/` | Error screenshots (only created when something goes wrong) |
| `payback.lock` | Runtime lock file — present only while a run is in progress |

## Background Execution

The script is launched silently (no visible console window) via `run_hidden.vbs`.
The launcher derives the project directory from its own file path — no hardcoded paths:

```vbscript
Set fso = CreateObject("Scripting.FileSystemObject")
Set shell = CreateObject("WScript.Shell")
projectDir = fso.GetParentFolderName(WScript.ScriptFullName)
shell.Run "cmd /c cd /d """ & projectDir & """ && node payback.js", 0, False
```

## Windows Task Scheduler

Run `setup.ps1` once from the project folder to create the scheduled task:

```powershell
.\setup.ps1
```

This creates one task (`PaybackCoupons`) with two daily triggers (01:00 and 13:00).
The working directory is set automatically — no manual path editing required.

**Trigger a manual test run:**
```cmd
schtasks /run /tn "PaybackCoupons"
```

## Why Twice Daily?

PAYBACK periodically adds large batches of new coupons (observed: up to 220 at once). Running at 01:00 and 13:00 ensures new coupons are picked up promptly while keeping the activation rate reasonable.
