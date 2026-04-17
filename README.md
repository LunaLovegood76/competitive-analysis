# 竞品分析模拟器 | Competitive Analysis Simulator

<details>
<summary>🌐 Read in English</summary>

### Introduction

A Claude Skill for product managers that conducts structured competitive analysis. Compatible with **Claude Code, OpenClaw**, and other agent platforms that support the Claude Skill protocol. Analyzes competitors across 5 dimensions: market positioning, core features, user experience, business model, and growth strategy — then surfaces actionable differentiation opportunities.

### Features

- **5-Dimension Framework** — Market positioning / Features comparison / UX teardown / Business model / Growth strategy
- **Differentiation Opportunities** — Automatically identifies competitor weaknesses as your product opportunities
- **Structured Report** — Ready-to-present competitive analysis with action items
- **Interactive Analysis** — Discuss findings and dive deep into specific opportunities

### Installation

**Claude Code**
```bash
~/.claude/skills/competitive-analysis/SKILL.md
```

### Usage

```bash
# Interactive analysis
/competitive-analysis

# Direct input
/competitive-analysis Notion
/competitive-analysis 飞书文档
```

</details>

---

## 简介

一个为产品经理设计的 Claude Skill，用于快速进行结构化竞品分析。兼容 **Claude Code、OpenClaw** 等支持 Claude Skill 协议的 Agent 平台。从**市场定位、核心功能、用户体验、商业模式、增长策略**五个维度拆解竞品，最终提炼可执行的差异化机会点。

## 功能特性

- **5维分析框架** — 市场定位 / 功能对比 / 体验拆解 / 商业模式 / 增长策略
- **差异化机会点** — 自动将竞品弱点转化为产品机会
- **结构化报告** — 可直接用于汇报的竞品分析报告 + 行动建议
- **交互式探讨** — 对感兴趣的方向深入展开

## 安装

**Claude Code**
```bash
# 全局安装
~/.claude/skills/competitive-analysis/SKILL.md
```

**OpenClaw 及其他平台**

参考各平台文档，将 `SKILL.md` 放入对应的 Skill 加载目录。

## 使用方式

```bash
# 启动交互式分析
/competitive-analysis

# 直接指定竞品
/competitive-analysis Notion
/competitive-analysis 飞书文档
```

## 分析流程

```
Phase 0  确认分析对象   → 竞品名称 / 产品描述 / 参考资料
Phase 1  竞品速览       → 速览卡 + 分析维度选择
Phase 2  五维度分析     → 市场定位 → 功能对比 → 体验拆解 → 商业模式 → 增长策略
Phase 3  机会点提炼     → 3个差异化机会点假设 + 深入展开
Phase 4  报告生成       → 结构化竞品分析报告
Phase 5  收尾           → 保存 / 多竞品对比 / 机会点落地
```

## 系统要求

- 支持 Claude Skill 协议的 Agent 平台（Claude Code、OpenClaw 等）
- 不依赖任何外部工具或 MCP

## License

MIT
