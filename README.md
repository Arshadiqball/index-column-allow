# index-column-allow

People adding an index from columns that exist.

Every index column exists on the table.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/index-column-allow
```

Manual:

```bash
cp -r skills/index-column-allow ~/.claude/skills/index-column-allow
```

## Command

```bash
python skills/index-column-allow/scripts/check.py check skills/index-column-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
