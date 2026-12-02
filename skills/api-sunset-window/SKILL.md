---
name: api-sunset-window
description: "Checks that the sunset date is after the notice date. Use when writing a deprecation header note."
license: MIT
---

# API sunset window

The sunset date is after the notice date, and both dates are in the note.

This is for People recording when an API version starts to sunset. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-05-01",
  "end": "2026-11-01",
  "note": "Notice 2026-05-01, sunset 2026-11-01."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
