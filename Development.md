# Development

## Code Structure

All logic lives in a single file `payback.js` as one async IIFE. Functions are grouped by concern:

| Function | Purpose |
|---|---|
| `ensureDirectoryExists` | Creates required directories on first run |
| `cleanupOldLogs` | Deletes log files older than 5 days |
| `acquireLock` / `releaseLock` | Process lock to prevent concurrent runs |
| `log` | Timestamped console + file logging |
| `setWindowState` / `minimizeWindow` | CDP-based window management |
| `takeScreenshot` | Error screenshots (restores window, captures, minimizes) |
| `isOnLoginPage` | Detects login redirect by URL or password field |
| `isCouponPageLoaded` | Detects whether the coupon page rendered correctly |
| `getInactiveCouponCount` | Reads count from headline element |
| `getInactiveButtonCount` | Counts `button[data-testid$="-not_activated"]` in DOM |
| `scrollToLoadAllCoupons` | Scroll loop until page height stabilises |
| `isServiceUnavailableDialogOpen` | Detects PAYBACK service error dialog |
| `closeServiceUnavailableDialog` | Closes the dialog by clicking the close button |
| `recoverPage` | Reloads the page and re-runs the scroll pass |
| `activateAllCoupons` | Main activation loop |
| `showWindowsToast` | Windows toast notification via PowerShell WinRT (auto-dismiss or persistent alarm) |

## Windows Toast Notifications — Implementation Notes

Toast notifications are implemented via PowerShell WinRT (`Windows.UI.Notifications`), called from Node.js using `execFileSync`. Several non-obvious Windows constraints shaped this implementation:

### Why not `spawn` with `detached: true`?

Node.js's `spawn({ detached: true, stdio: 'ignore' })` + `proc.unref()` is the standard pattern for fire-and-forget child processes. On Windows, this does **not** work reliably for short-lived scripts: the spawned process is killed when the parent Node.js process exits before the child has fully started up. Tests confirmed the child process never completed.

`cmd /c start /b powershell ...` (Windows `start` command) was also tested — same result when the parent exits immediately.

**Fix:** `execFileSync` — runs PowerShell synchronously and blocks Node for ~500ms. Since the notification is always called just before the script finishes, this delay is acceptable.

### Why not `windowsHide: true` or `-WindowStyle Hidden`?

Both flags set `CREATE_NO_WINDOW` at the Windows process level. This prevents the spawned process from accessing WinRT notification infrastructure — the toast is silently dropped. Confirmed by testing: with either flag set, the notification never appears.

**Fix:** Neither flag is used. The PowerShell console window appears briefly (~200ms) but is imperceptible in practice.

### Why a custom AUMID?

WinRT `ToastNotificationManager.CreateToastNotifier(appId)` requires a registered Application User Model ID (AUMID) for `scenario="alarm"` to work correctly (persistent toast that stays until dismissed). Unregistered IDs cause the `alarm` scenario to be silently downgraded to `default` (auto-dismiss).

The script self-registers `PaybackCouponActivation` under `HKCU\SOFTWARE\Classes\AppUserModelId\PaybackCouponActivation` on first run. Subsequent runs detect the key and skip registration.

**Tested alternatives that did not produce persistent toasts:** using the PowerShell AUMID (`{1AC14E77-...}\powershell.exe`), `scenario="reminder"`, unregistered custom ID.

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `playwright` | `1.58.2` | Browser automation |

Playwright bundles its own Chromium — no separate browser installation required beyond `npx playwright install chromium`.

## Logging

Logs are written to `logs/payback-YYYY-MM-DD.log` (UTF-8, one entry per line). The last 5 days are retained. Format:

```
[2026-05-03T01:00:02.123Z] Start (AUTO)
[2026-05-03T01:00:14.456Z] Activatable buttons at start: 12
[2026-05-03T01:00:17.789Z] Coupon activated: 1 (buttons 12 -> 11)
...
[2026-05-03T01:01:05.321Z] Total activated: 12
[2026-05-03T01:01:06.654Z] Done
[2026-05-03T01:01:06.655Z] ------------------------------------------------------
```

## Versioning

This project uses [Semantic Versioning](https://semver.org/):

- **PATCH** (`1.x.N`) — bug fix
- **MINOR** (`1.N.0`) — new feature, backwards-compatible
- **MAJOR** (`N.0.0`) — breaking change

Version is tracked in `package.json` and documented in the README Change History.

## Change History

### v1.8.0 — 2026-05-03
- `feature` CCD refactoring: `checkAndHandleServiceUnavailable`, `attemptButtonClick`, `recordActivation` closure; `activateAllCoupons` −75 lines

### v1.7.0 — 2026-05-03
- `feature` All magic numbers and strings extracted as named constants (~30 constants)

### v1.6.0 — 2026-05-03
- `feature` `run_hidden.vbs` path-independent via `WScript.ScriptFullName`
- `feature` `setup.ps1` creates Task Scheduler tasks without hardcoded paths

### v1.5.0 — 2026-05-03
- `feature` Dry-run mode (`--dry-run`) — counts inactive coupons, shows toast, no activation
- `feature` Playwright version pinned to `1.58.2`

### v1.4.0 — 2026-05-03
- `feature` Mid-run session expiry detection — login page check at `noProgressStreak` and recovery failure, triggers persistent toast
- `feature` Scroll timeout — `scrollToLoadAllCoupons` aborts after 90s

### v1.3.0 — 2026-05-03
- `feature` Windows toast notifications — success/no coupons: auto-dismiss; errors: persistent alarm toast with OK button (stays until dismissed)

### v1.2.0 — 2026-05-03
- `feature` Lock file (`payback.lock`) to prevent concurrent AUTO instances
- `feature` Rate-limit detection — 3 consecutive clean failures trigger a 90s back-off
- `feature` All log messages translated to English

### v1.1.1 — 2026-05-03
- `bugfix` Screenshot fix: restore window before capture (CDP limitation with minimized windows)

### v1.1.0 — 2026-05-03
- `feature` Daily log rotation — `logs/payback-YYYY-MM-DD.log`, last 5 days retained
- `feature` Safety limit raised from 150 to 500 iterations

### v1.0.0 — 2026-03-20
- `feature` Initial implementation
