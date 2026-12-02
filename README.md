# api-sunset-window

People recording when an API version starts to sunset.

The sunset date is after the notice date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/api-sunset-window
```

Manual:

```bash
cp -r skills/api-sunset-window ~/.claude/skills/api-sunset-window
```

## Command

```bash
python skills/api-sunset-window/scripts/check.py check skills/api-sunset-window/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
