# decision-trio（决策三件套）

三个技能、一把闭环。给非编程人员的自主决策基建：**原则、目标、实证**——积累够了，AI 就能按你的品味替你做决定。

| 技能 | 回答的问题 | 维护的文件 |
|---|---|---|
| `design-principles` | 取舍冲突时怎么裁？ | `PRINCIPLES.md` |
| `project-goals` | 怎么算做好了——整体和分项？ | `GOALS.md` |
| `empirical-research` | 这个新想法该不该做？便宜地证明它 | `research-note.md` 检验笔记 |

## 闭环

原则约束目标 → 目标裁判实证 → 实证的证据反过来修正原则与目标。

## 安装

把 `skills/` 下的三个目录拷进 `.claude/skills/`（Claude Code）或 `~/.workbuddy/skills/`（腾讯 WorkBuddy），重启生效。然后在项目根目录用各技能自带的模板建好 `PRINCIPLES.md` 与 `GOALS.md`，并告诉 AI：「任何产出先对照这两份文件自检」。

## 使用顺序

1. 新项目开工：先跑 `design-principles` 和 `project-goals`，把两份文件建起来（AI 帮挖草稿，人拍板确认）
2. 之后任何新想法：交给 `empirical-research`，拿两把尺子量，四态裁决（采纳 / 改良 / 否决 / 问人）
3. 季度回顾：修订两份文件

## 说明

- 思路来自「三件套」方法共识（原则 / 目标 / 实证），文本为原创中文实现
- 三个技能均为手动触发，装着不会自动干预
