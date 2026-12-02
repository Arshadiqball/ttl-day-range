# ttl-day-range

People keeping a token lifetime inside the security cap.

The lifetime is an integer from 1 to 90.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/ttl-day-range
```

Manual:

```bash
cp -r skills/ttl-day-range ~/.claude/skills/ttl-day-range
```

## Command

```bash
python skills/ttl-day-range/scripts/check.py check skills/ttl-day-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
