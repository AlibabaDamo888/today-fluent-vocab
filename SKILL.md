---
name: fluent-vocab
description: "Fluent 词汇闪卡：按间隔重复抽词、一题一答、每答即反馈（对/错、例句、下次复习时间），答完回写词汇库。是 Fluent 语言学习系统里的一环。用户说「背单词」时用。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# fluent-vocab（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「背单词」「闪卡找我问词」
- **用**：每天 5–10 分钟词汇练习
- **不用**：从零学新语言（用 fluent-learn 的上游做法）
- **不用**：语法课

## 怎么做

1. 用 `python3 scripts/read-db.py` 看当前词库（无数据则从零开始，先积累）。
2. 一次一题：给词/例句挖空，等回答再判。
3. 判完给：对/错、释义、例句、下次复习时间；批量写入用 `scripts/update-db.py`。

## 规则

- 一次只问一个词，答完再下一个。
- 错了不嘲讽，给记忆钩子。
- 没有档案时别编「历史进度」。
