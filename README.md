# Snap to Sold

A Claude skill that starts with the question most selling tools skip: **should you sell this at all?**

Share a photo of a household item. The skill will:

1. Identify it, and say how confident it is
2. Ask whether it is still used, then suggest keep, sell, donate or recycle
3. Suggest a marketplace and a price, stating the evidence
4. Draft a listing that discloses known faults
5. Give you a follow-up schedule until the item is gone

## What it does not do

It does not post listings, change prices or message buyers. You do that yourself. Marketplaces restrict automation, so check their current terms. It cannot guarantee a sale or a price.

## Install

Copy the `snap-to-sold` folder into `~/.claude/skills/` for Claude Code. For the Claude app, zip that folder and upload it as a skill, if your plan and settings allow it.

## Use

Share a photo and say "Should I sell this?"

## Status

Early version. Test progress is in [tests/cases.md](tests/cases.md).

## Licence

[MIT](LICENSE)
