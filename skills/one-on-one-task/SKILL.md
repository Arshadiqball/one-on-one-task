---
name: one-on-one-task
description: "Every task has an owner on the roster and a date on or after today. Use when writing one-on-one notes, a coaching task, or a private follow-up."
license: MIT
---

# One-on-one task

Every task has an owner on the roster and a date on or after today.

This is for People leaving a one-on-one with a dated task. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Write the task they accepted.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Review the failed export",
      "owner": "Sam",
      "due": "2026-04-03"
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the task.

Ask: Ship it, or change it?
