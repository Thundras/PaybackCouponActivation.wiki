# Setup

## Prerequisites

- **Node.js** — https://nodejs.org/ (any current LTS version)
- **Playwright** with Chromium browser

```bash
npm install
npx playwright install chromium
```

## First Login

The script uses a persistent browser session stored in `user-data/`. This session needs to be created once by logging in manually.

```bash
node payback.js --login
```

**Steps:**
1. A browser window opens and navigates to `payback.de/coupons`
2. Log in to your PAYBACK account manually
3. Close the browser window

The session is saved in `user-data/` and reused on all subsequent runs. You will not need to log in again unless the session expires.

## Verify the Setup

Run the script once manually to confirm everything works:

```bash
node payback.js
```

Expected output in the log:
```
[...] Start (AUTO)
[...] Browser minimized.
[...] Navigating to coupon page...
[...] Headline count at start: N
[...] Activatable buttons at start: N
[...] Coupon activated: 1 (buttons N -> N-1)
...
[...] Total activated: N
[...] Done
```

## Session Expiry

PAYBACK sessions can expire over time. If the script logs `Not logged in. Please run once with --login.`, repeat the login step:

```bash
node payback.js --login
```

If login fails repeatedly, delete `user-data/` and start fresh:

```bash
# Delete the browser profile
rmdir /s /q user-data

# Log in again
node payback.js --login
```
