# grc-skills

Governance, Risk, and Compliance skills for trade compliance review, revenue recognition checks, and state-owned enterprise GRC workflows.

## Included Skills

- `total-revenue-check`: 判断贸易业务收入确认应采用总额法还是净额法，重点分析企业是否为主要责任人、是否在转让前控制商品。
- `ten-prohibitions-check`: 基于国资委 74 号文“十不准”要求，对贸易业务进行虚假贸易、融资性贸易和异常交易风险核查。

## Installation

List available skills:

```bash
npx skills add git@github.com:trevanzhang/grc-skills.git --list
```

Install both skills:

```bash
npx skills add git@github.com:trevanzhang/grc-skills.git --skill total-revenue-check --skill ten-prohibitions-check
```

Install one skill:

```bash
npx skills add git@github.com:trevanzhang/grc-skills.git --skill total-revenue-check
npx skills add git@github.com:trevanzhang/grc-skills.git --skill ten-prohibitions-check
```

Install globally so the skills are available across projects:

```bash
npx skills add git@github.com:trevanzhang/grc-skills.git --skill total-revenue-check --skill ten-prohibitions-check -g
```

The public GitHub shorthand also works when HTTPS cloning is available:

```bash
npx skills add trevanzhang/grc-skills --list
```

If your skills registry or repository name is different, replace `git@github.com:trevanzhang/grc-skills.git` with the actual repository address.

## Usage

After installation, ask your agent to use the relevant skill:

```text
Use $total-revenue-check to judge whether this trade transaction should use gross or net revenue recognition.
```

```text
Use $ten-prohibitions-check to review this trade contract against SASAC ten prohibitions risk signals.
```

You can also trigger the skills naturally with Chinese prompts such as:

- “帮我判断这笔贸易业务收入确认应该用总额法还是净额法。”
- “请按国资委十不准帮我检查这份贸易合同有没有融资性贸易风险。”
- “这笔上下游指定供应商、固定价差的业务是否存在虚假贸易风险？”

## Useful Inputs

The checks are more reliable when you provide available evidence such as:

- 采购合同、销售合同、补充协议
- 交易背景、上下游主体信息、关联关系信息
- 物流单据、仓储单据、验收单、保险单
- 发票、会计凭证、银行回单、资金流水
- 内控流程、审批记录、业务台账

## Notes

These skills provide structured GRC review assistance, not final legal, accounting, or regulatory opinions. For high-impact findings, verify conclusions with current regulations and qualified professionals.

## Maintainer

Validate each publishable skill before publishing:

```bash
npx publish-skills validate .\skills\total-revenue-check
npx publish-skills validate .\skills\ten-prohibitions-check
```

Publish both skills as a batch:

```bash
npx publish-skills publish .\skills --all
```
