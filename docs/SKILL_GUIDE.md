# Skill 使用指南

## 概述

Distill Thinking Models 项目包含两个 Claude Code skills：

1. **`/decision`** — 决策助力：根据你的决策情境，推荐合适的思维模型
2. **`/distill`** — 思维蒸馏：从一本书或思想家著作中提炼核心思维框架

## 安装

### 自动安装

将项目中的 `.claude/commands/` 目录复制到你的 Claude Code 项目根目录：

```bash
# 在项目根目录执行
cp -r distill-thinking-models/.claude/commands .claude/
```

### 手动安装

将 `decision-aid.md` 和 `distill.md` 的内容分别保存为 `.claude/commands/` 下的文件。

## /decision — 决策助力

### 功能

当你面对一个决策困境时，`/decision` 能帮助你：

1. **诊断问题类型** — 判断是战略/投资/人际/认知/创新/风险管理哪类问题
2. **匹配思维模型** — 从知识库中找到最相关的模型
3. **结构化分析** — 用模型框架拆解问题
4. **揭示认知盲点** — 识别潜在的认知偏差

### 使用方式

```
/decision 我应该创业还是继续上班？
/decision 50万积蓄应该怎么配置？
/decision 要不要和这个合伙人合作？
/decision 这个创业点子靠谱吗？
```

### 输出示例

```
## 🎯 问题诊断
**类型：** 战略类
**核心问题：** 职业方向选择

## 🧠 相关思维模型

### 模型一：机会成本
- **为什么相关：** 选择创业意味着放弃工资收入和其他机会
- **应用步骤：** ...
```

## /distill — 思维蒸馏

### 功能

从一本书或思想家的著作中提炼：

1. **核心问题意识** — 这个作者在回答什么根本问题？
2. **核心概念/理论框架** — 关键概念及关系
3. **关键论证结构** — 核心论点、证据、逻辑类型
4. **思维方式/方法论** — 可迁移的思维工具
5. **边界与局限** — 适用范围、批评、未解问题

### 使用方式

```
/distill 思考，快与慢
/distill 马克思
/distill 康德
/distill 创新者的窘境
```

### 输出示例

```
## 🎯 核心问题意识
**核心问题：** 为什么人类在面对不确定性时系统性地犯错？

## 🧠 核心概念框架
### 锚定效应
- **定义：** ...
- **作用：** ...
```

## 思维模型索引

所有模型文件位于 `thinking-models/` 目录：

| 文件 | 模型 |
|------|------|
| 01-opportunity-cost.md | 机会成本 |
| 02-sunk-cost.md | 沉没成本 |
| 03-marginal-utility.md | 边际效益 |
| 04-comparative-advantage.md | 比较优势 |
| 05-first-principles.md | 第一性原理 |
| 06-reframing.md | 重新框架 |
| 07-reverse-reasoning.md | 逆向推理 |
| 08-occams-razor.md | 奥卡姆剃刀 |
| 09-second-order-thinking.md | 二阶思维 |
| 10-premortem.md | 极限情境分析 |
| 11-probabilistic-thinking.md | 概率思维 |
| 12-bayesian-updating.md | 贝叶斯更新 |
| 13-expected-value.md | 期望值决策 |
| 14-10-10-10.md | 10/10/10法则 |
| 15-napoleon-trap.md | 拿破仑陷阱 |
| 16-anchoring.md | 锚定效应 |
| 17-confirmation-bias.md | 确认偏误 |
| 18-loss-aversion.md | 损失厌恶 |
| 19-endowment-effect.md | 禀赋效应 |
| 20-survivorship-bias.md | 幸存者偏差 |
| 21-hindsight-bias.md | 事后归因谬误 |
| 22-barbell-strategy.md | 杠铃策略 |
| 23-antifragile.md | 反脆弱 |
| 24-lindy-effect.md | 林迪效应 |
| 25-map-territory.md | 地图vs领土 |

## 自定义

如需扩展模型库，只需在 `thinking-models/` 目录下创建新的 `.md` 文件，遵循 `INDEX.md` 中的格式要求。