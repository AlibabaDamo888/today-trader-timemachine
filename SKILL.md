---
name: trader-timemachine
description: "交易时光机：用该股最近 60 天的 5 分钟 K 线，把一笔计划（入场/止损/目标）回放 10,000 次并重演历史上每次同形态，给出先到目标、先到止损、收盘都没到的概率与平均 R。用户说「回放这笔交易」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# trader-timemachine（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「这笔的胜率大概多少」「帮我回放一下这个交易」「是不是抛硬币」
- **不用**：对未来收益的保证
- **不用**：没有计划（先走 trader-exit）
- **不用**：分钟线太短的次新股

## 怎么做

1. `python3 scripts/timemachine.py plan.json`（或 `TICKER`，看 `--help`）。
2. 输出：目标先到 % / 止损先到 % / 都没到 %、收盘分布、平均 R、历史同形态样本数与一句实话。
3. 把概率翻成「10 次里大约几次」，再说仓位该怎么配（交给 trader-budget）。

## 规则

- 概率不是承诺，每次都附一句「样本来自过去 60 天」。
- 样本太少就直说不足以下结论。
