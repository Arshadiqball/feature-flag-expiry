# feature-flag-expiry

Teams that leave flags on forever.

Owner is on the roster. Expiry is after created. The name is lowercase words and hyphens.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/feature-flag-expiry
```

Manual:

```bash
cp -r skills/feature-flag-expiry ~/.claude/skills/feature-flag-expiry
```

## Command

```bash
python skills/feature-flag-expiry/scripts/check.py check skills/feature-flag-expiry/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
