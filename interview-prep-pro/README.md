# Interview Prep Pro - Agent Team 架构文档

## 概述

Interview Prep Pro 现在支持两种模式：

| 模式 | 触发方式 | 适用场景 | Token成本 |
|------|---------|---------|----------|
| **单体 Skill** | "分析这个JD" | 日常面试、快速准备 | 低 |
| **Agent Team** | "深度分析这个JD" | 重要面试、核心岗位 | 中 (~5x) |

---

## Agent Team 架构

```
┌─────────────────────────────────────────────────────────────┐
│                    Team Lead (协调者)                        │
│  - 统筹全局                                                  │
│  - 生成队友                                                  │
│  - 综合输出                                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ jd-analyst   │  │company-intel │  │competitor-   │      │
│  │              │  │              │  │researcher    │      │
│  │ 解析JD结构   │  │ 分析公司     │  │ 分析行业     │      │
│  │ 提取关键词   │  │ 业务/文化    │  │ 竞品/趋势    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         │                 │                 │              │
│         └─────────────────┼─────────────────┘              │
│                           ▼                                 │
│  ┌──────────────┐  ┌──────────────┐                       │
│  │interview-    │  │devils-       │                       │
│  │strategist    │  │advocate      │                       │
│  │              │  │              │                       │
│  │ 生成面试策略 │  │ 质疑发现     │                       │
│  │ HR/业务/高管 │  │ 挑战假设     │                       │
│  └──────────────┘  └──────────────┘                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 队友角色详解

### 1. Team Lead (team-lead.md)
**角色**: 协调者
**职责**:
- 接收用户输入
- 生成并管理队友
- 收集所有报告
- 综合生成最终输出

**输出**: 5 个最终 Markdown 文档 + 团队分析总结

### 2. JD Analyst (jd-analyst.md)
**角色**: JD分析专家
**职责**:
- 解析 JD 结构（10+ 种格式）
- 提取职责、要求、技能
- 按优先级分类（必需 vs 加分）
- 识别隐性要求

**输出**: JD Analysis Report

### 3. Company Intel (company-intel.md)
**角色**: 公司调研专家
**职责**:
- 分析公司背景
- 理解商业模式
- 识别技术栈
- 推断企业文化

**输出**: Company Intelligence Report

### 4. Competitor Researcher (competitor-researcher.md)
**角色**: 竞品/行业专家
**职责**:
- 分析行业趋势
- 绘制竞争格局
- 识别市场机会
- 提供战略话题

**输出**: Competitor & Industry Research Report

### 5. Interview Strategist (interview-strategist.md)
**角色**: 面试策略师
**职责**:
- 生成三轮面试策略
- 设计 STAR 故事
- 准备话题点
- 预测问题

**输出**: Interview Strategy Report

### 6. Devil's Advocate (devils-advocate.md)
**角色**: 挑战者/质量把关
**职责**:
- 质疑队友假设
- 发现分析盲点
- 压力测试策略
- 确保现实性

**输出**: Devil's Advocate Report（质量评估）

---

## 工作流程

```
用户输入 (JD + 公司 + 职位 + 年限)
         │
         ▼
1. Team Lead 验证输入
         │
         ▼
2. 并行生成 5 个队友
         │
    ┌────┼────────────────────────┐
    ▼    ▼                        ▼
3. JD  Company  Competitor      (并行分析)
 Analyst   Intel    Researcher
    │    │        │
    └────┼────────┘
         ▼
4. Interview Strategist 生成策略
         │
         ▼
5. Devil's Advocate 质疑与挑战
         │
    ┌────┼────────────────────────┐
    ▼    ▼                        ▼
  [辩论与修正循环]
    │    │        │
    └────┼────────┘
         ▼
6. Team Lead 综合所有输出
         │
         ▼
7. 生成 5 个最终文档 + 团队分析总结
```

---

## 使用方式

### 单体 Skill 模式（默认）

```bash
# 自然语言触发
分析这个JD并生成面试准备材料

公司：MiniMax
职位：B端大模型产品经理
年限：6年

JD：[JD内容]
```

### Agent Team 深度分析模式

```bash
# 触发关键词
深度分析这个JD
帮我做深度面试准备
这是重要面试，需要充分准备
用团队方式分析这个JD

公司：MiniMax
职位：B端大模型产品经理
年限：6年

JD：[JD内容]
```

---

## 文件结构

```
skills/
└── interview-prep-pro/
    ├── SKILL.md                 # 单体 Skill（默认）
    ├── README.md                # 本文档
    └── agents/
        ├── team-lead.md         # Team Lead
        ├── jd-analyst.md        # JD 分析专家
        ├── company-intel.md     # 公司调研专家
        ├── competitor-researcher.md  # 竞品/行业专家
        ├── interview-strategist.md   # 面试策略师
        └── devils-advocate.md  # 挑战者
```

---

## 队友间协作

### 信息流
```
JD Analyst ────┐
               ├──→ Interview Strategist ──→ Team Lead
Company Intel ─┤
               │
Competitor ────┘

Devil's Advocate ──→ [所有队友] ──→ Team Lead
```

### 协作机制
1. **并行分析**: JD Analyst、Company Intel、Competitor Researcher 同时工作
2. **策略生成**: Interview Strategist 等待前三者完成后再生成策略
3. **质量把关**: Devil's Advocate 最后质疑所有队友的发现
4. **辩论修正**: 队友可以回应质疑，达成共识
5. **综合输出**: Team Lead 汇总所有信息生成最终文档

---

## 预期输出

### 单体模式
```
## 00_job_description.md
[内容...]

## 01_company_research.md
[内容...]

## 02_resume_matching.md
[内容...]

## 03_icebreaker.md
[内容...]

## 04_interview_strategy.md
[内容...]
```

### Agent Team 模式
```
## Interview Prep Pro - 深度分析报告

### 📄 00_job_description.md
[综合 JD Analyst + Devil's Advocate 修正的内容...]

### 📦 01_company_research.md
[综合 Company Intel + Competitor Researcher 的内容...]

### 🔍 02_resume_matching.md
[综合所有队友的共识评分...]

### 💬 03_icebreaker.md
[综合 Interview Strategist + Company Intel 洞察的内容...]

### 📝 04_interview_strategy.md
[综合 Interview Strategist + 所有专业见解的内容...]

---
## 📊 Team Analysis Summary

### 多角度分析共识
[所有队友同意的结论...]

### 辩论与争议点
[Devil's Advocate 引起的辩论...]

### 最终建议
[基于团队共识的最终建议...]
```

---

## 启用 Agent Team

Agent Team 是实验性功能，需要先启用：

```bash
# 设置环境变量
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1

# 或在 settings.json 中添加
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

---

## 最佳实践

### 何时使用 Agent Team
✅ 重要面试（核心岗位、大厂）
✅ 复杂JD（要求多、隐性要求多）
✅ 需要多角度分析（公司背景复杂）
✅ 需要深度准备（高管轮、战略岗）

### 何时使用单体 Skill
✅ 日常面试准备
✅ 简单JD（要求清晰）
✅ 快速准备（时间紧迫）
✅ 初步筛选（先了解岗位）

---

## 成本对比

| 模式 | 队友数 | Token消耗 | 时间 |
|------|--------|----------|------|
| 单体 | 1 | ~5,000 | ~30秒 |
| Agent Team | 6 | ~25,000 | ~2分钟 |

---

## 故障排除

### 队友未生成
- 检查是否启用了 Agent Team 功能
- 确认使用了正确的触发关键词
- 查看是否有权限提示

### 队友卡住
- 检查队友的上下文
- 直接发送消息询问状态
- 必要时重新生成队友

### 输出不完整
- 等待所有队友完成
- 检查 Devil's Advocate 是否还有质疑
- 要求 Team Lead 重新综合

---

## 版本历史

- v1.0 (2025-02-16): 初始版本
  - 单体 Skill 模式
  - Agent Team 模式（方案一：多角度并行）

---

## 许可证

MIT License
