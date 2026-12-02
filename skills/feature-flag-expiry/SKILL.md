---
name: feature-flag-expiry
description: "The flag has an owner on the roster, a created date, and an expiry after that date. Use when adding a feature flag or auditing one."
license: MIT
---

# Feature flag expiry

Owner is on the roster. Expiry is after created. The name is lowercase words and hyphens.

This is for Teams that leave flags on forever. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the flag, the owner, and both dates.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam"
  ],
  "name": "checkout-receipt",
  "owner": "Sam",
  "created": "2026-04-01",
  "expiry": "2026-06-01"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the flag and when it expires.

Ask: Ship it, or change it?
