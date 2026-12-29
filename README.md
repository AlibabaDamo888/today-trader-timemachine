# today-trader-timemachine

```yaml
skill: trader-timemachine
repo: https://github.com/AlibabaDamo888/today-trader-timemachine
for: Today (todayai.cn) local skill
category: finance
what: "交易时光机：用该股最近 60 天的 5 分钟 K 线，把一笔计划（入场/止损/目标）回放 10,000 次并重演历史上每次同形态，给出先到目标、先到止损、收盘都没到的概率与平均 R。"
use_when:
  - "「这笔的胜率大概多少」「帮我回放一下这个交易」「是不是抛硬币」"
not_for:
  - "对未来收益的保证"
  - "没有计划（先走 trader-exit）"
  - "分钟线太短的次新股"
triggers:
  - "回放这笔交易"
  - "胜率多少"
  - "模拟一下"
  - "是不是靠运气"
  - "时光机"
skill_path: ~/.today/skills/user/trader-timemachine/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-trader-timemachine.git ~/.today/skills/user/trader-timemachine
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/day-trader-skill）"
input: "交易计划或股票代码"
output: "概率表、平均 R、一句结论"
runtime: "Python 3 标准库，需联网（Yahoo 5 分钟线）"
upstream: https://github.com/Jakeschincariol/day-trader-skill
upstream_stars: "13,616"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)（2026-12-28：13,616 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-trader-timemachine.git ~/.today/skills/user/trader-timemachine
```

定好止损止盈后说「运行时光机看看概率」。

## 实测（2026-12-28，Today Linux 沙箱）

`timemachine.py --help` 实测可用；10,000 次模拟为本地计算，取 K 线需联网。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/timemachine.py
```

## 致谢

- 上游：[Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)

## 许可证

MIT，见 `LICENSE`。
