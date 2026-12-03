# one-on-one-task

People leaving a one-on-one with a dated task.

Every task has an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/one-on-one-task
```

Manual:

```bash
cp -r skills/one-on-one-task ~/.claude/skills/one-on-one-task
```

## Command

```bash
python skills/one-on-one-task/scripts/check.py check skills/one-on-one-task/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
