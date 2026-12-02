---
name: single-cta
description: "The call to action appears once, and the page has one URL. Use when writing a landing page close, a campaign ask, or a button plus a link."
license: MIT
---

# Single call to action

The call to action phrase appears once. There is one URL.

This is for People who put three asks in one page. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the one action you want, as a phrase, and the one URL.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "cta": "Book a walkthrough",
  "page": "See the invoice gate on a real file. Book a walkthrough at https://example.com/walk."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the page. One ask.

Ask: Ship it, or change it?
