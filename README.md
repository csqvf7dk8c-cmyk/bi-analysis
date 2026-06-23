# Bi-Analysis Skill

**Claude Code 商业数据指标异动归因分析技能**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)]()

## 简介

`bi-analysis` 是一个 Claude Code 技能，面向互联网商业数据分析场景。当业务核心指标（DAU/UV/GMV/ARPU/ROI/CAC/PAC/AV/AU 其余指标或公司内部指标可在文件中手动添加）出现异常波动时，该技能会引导 Claude 执行一套严密的归因分析流程。

## 核心能力

- **阈值校验**：基于指标字典判定波动是否触发异常阈值
- **MECE拆解**：公式贡献度拆解 + 多维度下钻切片（渠道、用户分层、设备等）
- **假设树构建**：技术/系统层、内部业务层、外部环境层三维归因
- **ICE优先级决策**：短期止血方案 → 中期排查验证 → 长期机制防范

## 安装

将 `SKILL.md` 放入用户或项目的 skills 目录：

```bash
# 用户级（所有项目可用）
mkdir -p ~/.claude/skills/bi-analysis
cp SKILL.md ~/.claude/skills/bi-analysis/

# 项目级（仅当前项目可用）
mkdir -p .claude/skills/bi-analysis
cp SKILL.md .claude/skills/bi-analysis/
```

## 使用触发

当你在对话中提到以下关键词时，Claude 会自动加载此技能：

- 指标异动、数据波动、业务指标变化
- DAU 下跌、GMV 异常、转化率下降
- 归因分析、根因分析

你也可以手动触发：

```
/bi-analysis
```

然后按模板提供异动数据，技能会引导完成完整分析流程。

## 内置指标字典

| 指标 | 代号 | 异常阈值 |
|------|------|----------|
| 日活跃用户数 | DAU | 单日环比超 ±5% |
| 活跃用户数(宽周期) | AU | 周期环比超 ±4% |
| 访问深度 | AV | 单日降幅超 -5% |
| 独立访客数 | UV | 单日涨跌幅超 ±7% |
| 单用户平均收入 | ARPU | 单日跌幅超 -6% |
| 投资回报率 | ROI | 跌破 1.0 持续 24h |
| 综合获客成本 | CAC | 单周涨幅超 +12% |
| 付费流单客成本 | PAC | 单日飙升超 +15% |
| 商品交易总额 | GMV | 单日环比跌幅超 ±6% |


## 手动修改处

在SKILL.md中'脱敏代号'，'免排查清单'，'指标字典'需要根据公司不同实际情况做出对应修改

## 目录结构

```
bi-analysis-skill/
├── SKILL.md              # 技能主文件（必需）
├── LICENSE               # MIT 许可证
├── README.md             # 项目说明
└── CHANGELOG.md          # 版本变更记录
```

## 协议

MIT License — 详见 [LICENSE](LICENSE)
