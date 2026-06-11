# 🧠 Distill Thinking Models

> 100个思维模型，助你做出更好的决策。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Distill Thinking Models** 是一个开源项目，收录认知偏差、决策框架、思维工具，帮助你识别思维陷阱、做出更理性的决策。

## ✨ 特性

- 📚 **系统化思维模型库** — 25+ 核心模型，持续扩展
- 🎯 **场景化索引** — 按决策类型快速查找
- 🤖 **Claude Code Skill** — `/decision` 决策助力，即装即用
- 📖 **深度解析** — 每个模型包含原理、步骤、案例、局限

## 🚀 快速开始

### 方式一：在 Claude Code 中使用

1. 将项目克隆到本地
2. 把 `.claude/commands/` 下的 skill 文件放入你的 Claude Code 项目
3. 重启 Claude Code，使用 `/decision` 或 `/distill` 命令

### 方式二：直接阅读

浏览 `thinking-models/` 目录，按需查阅各思维模型。

## 📂 目录结构

```
distill-thinking-models/
├── .claude/
│   └── commands/
│       ├── decision-aid.md      # 决策助力 skill
│       └── distill.md           # 思维蒸馏 skill
├── thinking-models/
│   ├── INDEX.md                 # 模型索引
│   ├── 01-opportunity-cost.md
│   ├── 02-sunk-cost.md
│   └── ...
├── docs/
│   ├── SKILL_GUIDE.md
│   └── CONTRIBUTION.md
└── README.md
```

## 🎯 核心模型一览

| 类别 | 模型 |
|------|------|
| 经济思维 | 机会成本、沉没成本、边际效益、比较优势 |
| 创新思维 | 第一性原理、重新框架 |
| 逻辑思维 | 逆向推理、奥卡姆剃刀 |
| 系统思维 | 二阶思维、极限情境分析 |
| 决策框架 | 概率思维、贝叶斯更新、期望值决策、10/10/10法则、拿破仑陷阱 |
| 认知偏差 | 锚定效应、确认偏误、损失厌恶、禀赋效应、幸存者偏差、事后归因谬误 |
| 风险管理 | 杠铃策略、反脆弱、林迪效应 |
| 认知边界 | 地图vs领土 |

## 💡 使用示例

```
/decision 我应该创业还是继续上班？
/decision 50万积蓄应该怎么配置？
/distill 塔勒布
/distill 第一性原理
```

## 🤝 贡献

欢迎贡献新的思维模型！请阅读 [CONTRIBUTION.md](docs/CONTRIBUTION.md) 了解格式要求。

## 📜 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。

---

> "重要的不是你知道什么，而是你如何思考。" — 查理·芒格