# today-fluent-vocab

```yaml
skill: fluent-vocab
repo: https://github.com/AlibabaDamo888/today-fluent-vocab
for: Today (todayai.cn) local skill
category: learning
what: "Fluent 词汇闪卡：按间隔重复抽词、一题一答、每答即反馈（对/错、例句、下次复习时间），答完回写词汇库。是 Fluent 语言学习系统里的一环。"
use_when:
  - "「背单词」「闪卡找我问词」"
  - "每天 5–10 分钟词汇练习"
not_for:
  - "从零学新语言（用 fluent-learn 的上游做法）"
  - "语法课"
triggers:
  - "背单词"
  - "来一组闪卡"
  - "考我单词"
  - "词汇复习"
skill_path: ~/.today/skills/user/fluent-vocab/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-fluent-vocab.git ~/.today/skills/user/fluent-vocab
commands:
  - "读 references/upstream-skill.md 的完整流程（m98/fluent）"
input: "无（或作答）"
output: "闪卡题 + 逐题反馈 + 更新词库"
runtime: "纯提示词 + Python 脚本（scripts/read-db.py、update-db.py 等，读取本地 JSON）"
upstream: https://github.com/m98/fluent
upstream_stars: "536"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [m98/fluent](https://github.com/m98/fluent)（2026-12-28：536 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-fluent-vocab.git ~/.today/skills/user/fluent-vocab
```

说「来一组单词闪卡」。脚本在 `scripts/`，原始数据目录默认 ~/.claude/fluent-data。

## 实测（2026-12-28，Today Linux 沙箱）

`scripts/read-db.py` 实测可跑（输出词库 JSON，空库为空）；`update-db.py` 需传入 JSON。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/ensure_data_dir.py
scripts/fluent_paths.py
scripts/read-db.py
scripts/update-db.py
```

## 致谢

- 上游：[m98/fluent](https://github.com/m98/fluent)

## 许可证

MIT，见 `LICENSE`。
