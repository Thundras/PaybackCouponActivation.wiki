# How It Works

## Overview

Each run follows this sequence:

```
Start
 └─ Acquire lock (prevents concurrent runs)
 └─ Open browser (minimized, persistent session)
 └─ Navigate to payback.de/coupons
 └─ Scroll to load all coupons (lazy loading)
 └─ Count inactive buttons
 └─ Activation loop
     └─ Click each inactive button
     └─ Verify activation by checking button count
     └─ Handle errors, dialogs, rate limits
 └─ Log summary
 └─ Release lock
```

## Lazy Loading

The coupon page loads coupons progressively as you scroll. The script scrolls to the bottom repeatedly until the page height is stable for 3 consecutive rounds, then scrolls back to the top.

## Activation Loop

The script locates buttons matching `button[data-testid$="-not_activated"]` and clicks them one by one. After each click it waits up to 6.5 seconds (2.5s + optional 4s) to confirm the button count decreased.

### Termination Conditions

The loop exits when one of these conditions is met:

| Condition | Description |
|---|---|
| Button count reaches 0 | All coupons activated |
| `noProgressStreak >= 5` | Button count unchanged for 5 consecutive iterations |
| `reloadAttemptsForSameState > 2` | 3 page reloads in a row produced no progress |
| `rateLimitStreak >= 3` → back-off | 3 clean failures → 90s pause, then continue |
| Service unavailable dialog | PAYBACK reports the service is down |
| Login page detected after reload | Session expired mid-run |
| `safetyCounter >= 500` | Hard limit as last-resort infinite-loop guard |
| Login page detected at `noProgressStreak` | Session expired mid-run — persistent toast shown |

### Rate Limit Detection

A "clean failure" is a click that executed without any exception or service dialog, but the button count did not decrease after both waits. Three consecutive clean failures are interpreted as PAYBACK-side rate limiting. The script backs off for 90 seconds and resets the streak counters before retrying.

### Recovery

When a click produces no progress (but no clear error), the script attempts a page reload (`recoverPage`). If the page loads correctly, the scroll pass runs again and the activation loop continues. After 3 failed recovery attempts the loop aborts.

## Concurrency Lock

On startup (AUTO mode only), the script writes its PID to `payback.lock`. If the file already exists when a new run starts, the new instance exits immediately. The lock is removed in the `finally` block.

> **Note:** If the process is killed abnormally (e.g. power loss), the lock file may remain. Delete it manually before the next run.

## Error Screenshots

Screenshots are taken in three error states:

| Trigger | File prefix |
|---|---|
| Not logged in at startup | `not-logged-in` |
| Coupon page failed to load | `coupon-page-not-ready` |
| Unhandled fatal exception | `fatal` |

Because the browser runs minimized, the window is briefly restored to normal state before the screenshot is captured and minimized again immediately after. This causes a brief visual flash — see [Known Issues](Troubleshooting#known-issues).

## Notifications

After each run, a Windows toast notification is shown via PowerShell WinRT — no extra dependencies required. The app registers itself under `HKCU\SOFTWARE\Classes\AppUserModelId\PaybackCouponActivation` on first run.

| Event | Type | Behaviour |
|---|---|---|
| Coupons activated | Auto-dismiss toast | Disappears after ~7s, stays in Action Center |
| No inactive coupons found | Auto-dismiss toast | Disappears after ~7s, stays in Action Center |
| Login required | Persistent alarm toast | Stays on screen with OK button until dismissed |
| Coupon page failed to load | Persistent alarm toast | Stays on screen with OK button until dismissed |
| Remaining coupons after loop | Persistent alarm toast | Stays on screen with OK button until dismissed |
| Fatal exception | Persistent alarm toast | Stays on screen with OK button until dismissed |
