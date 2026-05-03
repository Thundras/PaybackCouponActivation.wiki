# Configuration

## Run Modes

| Mode | Command | Description |
|---|---|---|
| AUTO | `node payback.js` | Normal operation — activates all coupons, browser stays minimized |
| LOGIN | `node payback.js --login` | Manual login — browser stays visible for user interaction |

## File Paths

| Path | Description |
|---|---|
| `user-data/` | Persistent Chromium browser profile (session storage) |
| `logs/payback-YYYY-MM-DD.log` | Daily log files, last 5 days retained automatically |
| `screenshots/` | Error screenshots (only created when something goes wrong) |
| `payback.lock` | Runtime lock file — present only while a run is in progress |

## Background Execution

The script is launched silently (no visible console window) via `run_hidden.vbs`:

```vbscript
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "cmd /c cd /d C:\Users\iphar\Documents\PaybackCouponActivation && ""C:\Program Files\nodejs\node.exe"" payback.js", 0, False
```

The `0` parameter hides the window. `False` means the launcher does not wait for the script to finish.

## Windows Task Scheduler

The recommended setup runs the script twice daily. Create the tasks once from an elevated command prompt:

**01:00**
```cmd
schtasks /create ^
 /tn "PaybackCoupons_01" ^
 /tr "wscript.exe \"C:\Users\iphar\Documents\PaybackCouponActivation\run_hidden.vbs\"" ^
 /sc daily ^
 /st 01:00 ^
 /ru "%USERNAME%" ^
 /f
```

**13:00**
```cmd
schtasks /create ^
 /tn "PaybackCoupons_13" ^
 /tr "wscript.exe \"C:\Users\iphar\Documents\PaybackCouponActivation\run_hidden.vbs\"" ^
 /sc daily ^
 /st 13:00 ^
 /ru "%USERNAME%" ^
 /f
```

**Trigger a manual test run:**
```cmd
schtasks /run /tn "PaybackCoupons_13"
```

## Why Twice Daily?

PAYBACK periodically adds large batches of new coupons (observed: up to 220 at once). Running at 01:00 and 13:00 ensures new coupons are picked up promptly while keeping the activation rate reasonable.
