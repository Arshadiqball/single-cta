# single-cta

People who put three asks in one page.

The call to action phrase appears once. There is one URL.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/single-cta
```

Manual:

```bash
cp -r skills/single-cta ~/.claude/skills/single-cta
```

## Command

```bash
python skills/single-cta/scripts/check.py check skills/single-cta/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
