# body-kb-range

People keeping a body cap inside the gateway limit.

The cap is an integer from 1 to 1024.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/body-kb-range
```

Manual:

```bash
cp -r skills/body-kb-range ~/.claude/skills/body-kb-range
```

## Command

```bash
python skills/body-kb-range/scripts/check.py check skills/body-kb-range/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
