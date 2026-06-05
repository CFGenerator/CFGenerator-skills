---
name: my-skill-name
description: |
  Replace this with what the skill does and when to trigger. Include
  both English and Chinese keywords so the mavis agent picks it up
  reliably.

  Use when the user asks to "do X", "do Y", or mentions "keyword 1",
  "中文关键词 1", "中文关键词 2". Do NOT use for [out-of-scope
  situation].
license: MIT
compatibility: Python 3.10+, <list deps>
metadata:
  author: CFGenerator
  version: "0.1.0"
---

# My Skill Name

> One-line summary of what this skill does.

## Inputs to collect
- **Input 1** (required). What it is. Format constraints. Example.
- **Input 2** (optional). Default behavior.

## Setup
```bash
pip install <deps>
```

## Procedure

### 1. Validate the input is in scope
This skill is for X. If Y, stop and tell the user.

### 2. Run the entry script
```bash
python scripts/<main>.py <input> [output]
```

### 3. Verify the output
What to check, what to surface to the user.

## Output contract
- A file at the given path
- A JSON summary on stdout with these fields:
  - `field_1`: ...
  - `field_2`: ...

## Failure handling
- **Dep not installed**: tell user to `pip install ...`
- **Input format wrong**: show expected format
- **Output empty**: surface the issue, do not invent data

## File map
- `scripts/<main>.py` — entry point
- `scripts/<loader>.py` — data loader
- `references/<topic>.md` — ...

## Notes
- Sign conventions
- Edge cases
