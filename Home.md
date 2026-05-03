# Payback Coupon Auto Activation — Wiki

Automated activation of all PAYBACK coupons using Playwright and Node.js. Runs silently in the background via Windows Task Scheduler.

## Pages

| Page | Description |
|---|---|
| [Setup](Setup) | Installation, prerequisites, first login |
| [Configuration](Configuration) | Task Scheduler, run modes, file paths |
| [How It Works](How-It-Works) | Script logic, termination conditions, error handling |
| [Troubleshooting](Troubleshooting) | Common problems and solutions |
| [Development](Development) | Code structure, versioning, change history |

## Quick Start

```bash
# 1. Install dependencies
npm install
npx playwright install chromium

# 2. Log in once
node payback.js --login

# 3. Run
node payback.js
```

## Current Version

**v1.7.0** — See [Development](Development) for full change history.
