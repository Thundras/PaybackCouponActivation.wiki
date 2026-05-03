# Troubleshooting

## Common Problems

### Not logged in

**Symptom:** Log contains `Not logged in. Please run once with --login.`

**Fix:**
```bash
node payback.js --login
```
Log in manually in the browser that opens, then close it.

---

### Script hangs / never finishes

**Possible causes:**
- Browser got stuck in a loading state
- `payback.lock` left behind from a previous crashed run

**Fix:**
1. Kill the Node.js process (Task Manager or `taskkill /IM node.exe /F`)
2. Delete `payback.lock` if present
3. Run again

---

### Lock file blocks new runs

**Symptom:** Log contains `Another instance is already running (PID ...)` but no script is running.

**Fix:** Delete the lock file manually:
```cmd
del C:\Users\iphar\Documents\PaybackCouponActivation\payback.lock
```

---

### Fewer coupons activated than expected

**Possible causes:**
- PAYBACK rate-limited the session mid-run (the script backs off for 90s and retries automatically)
- The 13:00 run picked up the remainder from the 01:00 run — check both log files

---

### Session expired

**Symptom:** Log contains `Redirected to login page after reload. Session likely expired.`

**Fix:** Delete `user-data/` and log in again:
```cmd
rmdir /s /q user-data
node payback.js --login
```

---

### Task Scheduler run does nothing

**Check:**
- Is the machine awake at the scheduled time? (Task Scheduler cannot wake from sleep by default)
- Does the task run as the correct user?
- Is the path in the task action correct?

**Test manually:**
```cmd
schtasks /run /tn "PaybackCoupons_13"
```
Then check the log file.

---

## Known Issues

### Browser window briefly flashes during error screenshots

The browser runs minimized. Chromium cannot capture screenshots from a minimized window via the Chrome DevTools Protocol (CDP) — the OS suspends the rendering pipeline for minimized windows.

As a workaround, the window is temporarily restored to normal state before the screenshot and minimized again immediately after. This causes a brief visible flash.

Using `headless: true` would eliminate the flash but risks PAYBACK detecting the browser as a bot.
