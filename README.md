# public-bucket

People writing a bucket note that must stay private.

The note does not contain public-read.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/public-bucket
```

Manual:

```bash
cp -r skills/public-bucket ~/.claude/skills/public-bucket
```

## Command

```bash
python skills/public-bucket/scripts/check.py check skills/public-bucket/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
