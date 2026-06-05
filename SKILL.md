# grc-skills

## Description

Governance, Risk, and Compliance skill collection focused on trade compliance, revenue recognition, false trade risk, financing trade risk, and audit-style control checks.

## Usage

This repository contains publishable skills under `skills/`.

- Use `skills/total-revenue-check` to assess whether a trade business should recognize revenue using the gross method or net method.
- Use `skills/ten-prohibitions-check` to review trade business compliance against SASAC Document No. 74 "ten prohibitions" requirements.

Each skill keeps concise operating instructions in `SKILL.md` and detailed checklists or examples in `references/manual.md`.

## Configuration

No runtime configuration is required. Users should provide contracts, transaction descriptions, logistics records, warehouse documents, bank receipts, invoices, and related-party information when available.

## Examples

- "帮我判断这笔贸易业务收入确认应该用总额法还是净额法。"
- "请按国资委十不准帮我检查这份贸易合同有没有融资性贸易风险。"
- "这笔上下游指定供应商、固定价差的业务是否存在虚假贸易风险？"

## Requirements

- Node.js 18.x or higher
- npm or yarn

## Publishing

Validate the publishable skills individually:

```bash
npx publish-skills validate .\skills\total-revenue-check
npx publish-skills validate .\skills\ten-prohibitions-check
```

Publish both skills:

```bash
npx publish-skills publish .\skills --all
```

## License

ISC
