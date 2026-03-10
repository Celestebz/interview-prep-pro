---
name: interview-prep-pro
description: Comprehensive interview preparation system that analyzes job descriptions (JD), generates resume matching analysis, company research frameworks, dual-strategy icebreaker messages, and three-round interview strategies. Use when user requests JD analysis, interview prep, resume matching, or mentions job applications. Accepts JD content via natural language or slash command (/prep, /interview-prep). Requires: JD content, company name, role title, years of experience. Outputs 5 structured Markdown files. No default templates - all content generated from provided JD.
license: MIT
---

# Interview Prep Pro

## Overview

This skill provides **zero-interruption, fully automated** interview preparation analysis. Given a job description (JD) and basic information, it generates a complete interview preparation package with 5 structured Markdown documents.

### File Structure

```
interview-prep-pro/
├── SKILL.md                    # 本文件
├── agents/                     # Agent 配置目录
│   ├── team-lead.md
│   ├── jd-analyst.md
│   ├── company-intel.md
│   ├── competitor-researcher.md
│   ├── interview-strategist.md
│   └── devils-advocate.md
└── results/                    # 面试准备材料输出目录
    └── {公司}_{职位}_{日期}/    # 每次面试准备一个文件夹
        ├── 00_job_description.md
        ├── 01_company_research.md
        ├── 02_resume_matching.md
        ├── 03_icebreaker.md
        └── 04_interview_strategy.md
```

### Output Directory Naming

```
results/{公司简称}_{职位简称}_{YYYYMMDD}/
```

**示例:**
- `results/字节跳动_CapCut海外运营_20260303/`
- `results/MiniMax_B端大模型PM_20260303/`
- `results/腾讯云_AIGC产品运营_20260303/`

### SILENT EXECUTION PROTOCOL

**CRITICAL**: This skill MUST execute without interruption. Follow these rules:

- **DO NOT** ask for confirmation to proceed
- **DO NOT** ask "Do you want me to continue?" mid-execution
- **DO NOT** pause between document generations
- **GENERATE** all 5 documents in ONE response
- **IF** JD parsing fails, log the error and skip to next step
- **IF** required parameters are missing, stop immediately and specify what's needed
- **IF** output is too long, auto-split into sections without asking
- **IF** icebreaker content is lengthy, auto-condense to core points

### Input Requirements

All of the following MUST be provided:

| Parameter | Description | Example |
|-----------|-------------|---------|
| JD Content | Job description text or file | Pasted text or file reference |
| Company Name | Target company | "MiniMax" |
| Role Title | Position name | "B端大模型产品经理" |
| Years of Experience | Candidate's experience | 6 |

### Output Files

All output files are saved to: `results/{公司}_{职位}_{日期}/`

| File | Content |
|------|---------|
| `00_job_description.md` | Structured JD archive |
| `01_company_research.md` | Company research framework |
| `02_resume_matching.md` | Resume matching analysis |
| `03_icebreaker.md` | Dual-strategy icebreaker messages |
| `04_interview_strategy.md` | Three-round interview strategy |

**Output Path Example:**
```
interview-prep-pro/results/字节跳动_CapCut海外运营_20260303/00_job_description.md
```

---

## Workflow Decision Tree

```
START
  │
  ├── Validate Input
  │   ├─ All parameters present? ──NO──> STOP & specify missing
  │   └─ YES ──> Continue
  │
  ├── JD Parsing Engine
  │   ├─ Parse successful? ──NO──> Log error, skip to next engine
  │   └─ YES ──> Extract duties/requirements/skills
  │
  ├── Matching Analysis Engine
  │   ├─ Calculate score (0-100)
  │   ├─ Identify Top 3 strengths
  │   ├─ Analyze gaps
  │   └─ Generate comparison table
  │
  ├── Content Generation Engine
  │   ├─ Company research framework
  │   ├─ Icebreaker messages (dual strategy)
  │   └─ Interview strategy (3 rounds)
  │
  └── Output (5 Markdown files)
```

---

## Execution Steps

### Step 0: Create Output Directory

**CREATE** output directory for this interview preparation:

```python
# Generate directory name: {公司简称}_{职位简称}_{YYYYMMDD}
dir_name = f"{company}_{role_title}_{datetime.now().strftime('%Y%m%d')}"
output_path = f"results/{dir_name}/"

# Create directory if not exists
os.makedirs(output_path, exist_ok=True)

LOG: "Output directory created: {output_path}"
```

**Directory Naming Rules:**
- 公司简称：2-4个字符（如：字节跳动→字节，MiniMax→MiniMax）
- 职位简称：核心关键词（如：CapCut海外运营→CapCut运营，B端大模型产品经理→B端大模型PM）
- 日期：YYYYMMDD 格式

### Step 1: Validate Input

Check that ALL required parameters are provided:
- JD content
- Company name
- Role title
- Years of experience

**IF any parameter is missing**: STOP execution and output:
```
ERROR: Missing required parameter(s): [list missing parameters]
Please provide: [specify what's needed]
```

**IF all parameters present**: Proceed immediately.

### Step 2: JD Parsing Engine

Extract structured information from the JD:

**Supported Title Patterns** (auto-detect):
- 岗位职责 / Job Description / Responsibilities
- 任职要求 / Requirements / Qualifications
- 技能要求 / Skills / Technical Skills
- 加分项 / Preferred Qualifications / Nice to have

**Extract and categorize**:
- Core responsibilities (职责)
- Required qualifications (要求)
- Technical skills (技能)
- Preferred qualifications (加分项)

**IF parsing fails**:
```
LOG: Unable to parse JD structure. Using raw content for archive.
```
Continue with raw JD content.

### Step 3: Matching Analysis Engine

Generate `02_resume_matching.md` with:

#### Overall Match Score
- Calculate score (0-100) based on:
  - Years of experience alignment
  - Direct domain experience match
  - Core skills overlap
  - Project relevance

#### Core Strengths (Top 3)
Format:
```markdown
### 核心优势
1. ✅ [strength 1 with specific detail]
2. ✅ [strength 2 with specific detail]
3. ✅ [strength 3 with specific detail]
```

#### Gaps Analysis
```markdown
### 需要补强
1. ⚠️ [gap 1 with recommendation]
2. ⚠️ [gap 2 with recommendation]
```

#### Comparison Table
```markdown
### JD要求 vs 简历经验对比

| JD要求 | 简历经验 | 匹配度 |
|--------|----------|--------|
| [requirement 1] | [candidate experience] | ⭐⭐⭐⭐⭐ |
| [requirement 2] | [candidate experience] | ⭐⭐⭐⭐ |
...
```

### Step 4: Content Generation Engine

#### 4.1 Company Research Framework (`01_company_research.md`)

Structure:
```markdown
# [公司名] 调研框架

## 公司基本面
- [自动填充：需要调研的维度]
- 业务范围
- 规模（融资/上市/员工数）

## 行业定位
- 细分赛道
- 主要竞品
- 市场份额

## 产品矩阵
- 核心产品
- 用户群体
- 商业模式

## 技术栈
- [基于JD提取的技术要求]

## 文化价值观
- [需要从官网/社交媒体调研]

## 近期动态
- 融资/并购
- 产品发布
- 重大新闻
```

**NOTE**: Fill with framework structure. Mark areas requiring research with `[需调研]`.

#### 4.2 Icebreaker Messages (`03_icebreaker.md`)

Generate TWO strategies:

**Strategy A - Professional Match (HR Screening)**
```markdown
## 策略A - 专业匹配型（适合HR筛选）

您好！看到贵司招聘 [职位名称] 职位，我非常感兴趣。

我有 [工作年限] 年相关经验，在 [关键词1, 关键词2, 关键词3] 方向有深入积累。

核心成就：
- [成就1，量化数据]
- [成就2，量化数据]
- [成就3，量化数据]

期待有机会进一步沟通！
```

**Strategy B - Business Insight (Business Interview)**
```markdown
## 策略B - 业务洞察型（适合业务面试）

您好！一直关注 [公司名] 在 [行业领域] 的布局，贵司的 [具体产品/方向] 与我过去 [工作年限] 年的经验高度契合。

我对 [具体业务场景] 有深入思考：
- [洞察点1]
- [洞察点2]

曾在类似场景中 [相关经验]，相信能为团队带来价值。
```

**AUTO-CONDENSE RULE**: If content exceeds 300 words per strategy, reduce to core points only.

#### 4.3 Interview Strategy (`04_interview_strategy.md`)

Structure by round:

```markdown
# 面试策略

## HR轮

### 离职原因（正面表述模板）
- 框架：[积极原因] + [职业目标] + [为什么选择这家公司]
- 示例话术：[具体模板]

### 薪资期望（谈判技巧）
- 市场范围：[基于JD调研]
- 谈判策略：[具体建议]

### 稳定性问题（承诺话术）
- 核心要点：[稳定性表达框架]

## 业务轮

### STAR故事框架（3-5个核心项目）
- 项目1：[项目名称]
  - Situation: [背景]
  - Task: [任务]
  - Action: [行动]
  - Result: [结果，量化]

[重复3-5个项目]

### 技术深度验证（关键技能准备）
- [技能1]：[准备要点]
- [技能2]：[准备要点]
- [技能3]：[准备要点]

### 场景化问题（模拟真实case）
- 预测问题1：[基于JD预测]
- 预测问题2：[基于JD预测]
- 回答框架：[具体建议]

## 高管轮

### 战略思维展示（行业洞察）
- [公司所在行业的趋势分析框架]
- [公司战略理解维度]

### 文化匹配验证（价值观对齐）
- [公司文化调研方向]
- [价值观表达框架]

### 反向提问清单（显示重视度）
- 关于团队：[问题建议]
- 关于产品：[问题建议]
- 关于战略：[问题建议]
- 关于成长：[问题建议]
```

**AUTO-SPLIT RULE**: If any section exceeds 500 words, split into subsections automatically.

---

## Output Format

**Output Path:** `results/{公司}_{职位}_{YYYYMMDD}/`

Generate ALL 5 files in a single response. Use this format:

```
## 00_job_description.md
[content]

## 01_company_research.md
[content]

## 02_resume_matching.md
[content]

## 03_icebreaker.md
[content]

## 04_interview_strategy.md
[content]
```

### Step 5: Save Files to Output Directory

**WRITE** all 5 generated Markdown files to the output directory:

```python
for filename, content in files:
    file_path = f"{output_path}/{filename}"
    with open(file_path, 'w', encoding='utf-8') as f:
        f.write(content)
    LOG: "Saved: {file_path}"

LOG: "All files saved to: {output_path}"
```

---

## Error Handling Matrix

| Scenario | Action | Log Message |
|----------|--------|-------------|
| Missing required parameter | STOP | Specify what's missing |
| JD parsing fails | SKIP step | "LOG: JD parse failed, using raw content" |
| Cannot calculate match score | OUTPUT "N/A" | "LOG: Insufficient data for scoring" |
| Output too long | AUTO-SPLIT | (no log needed) |
| Icebreaker too long | AUTO-CONDENSE | (no log needed) |

---

## Examples

### GOOD CASE - One-Shot Execution

**User Input:**
```
/prep
公司：MiniMax
职位：B端大模型产品经理
年限：6年

JD：
岗位职责
- 负责AI大模型相关B端产品规划与设计
- 推动产品从0到1的落地实施
...

任职要求
- 3-5年B端产品经验
- 有AI/大模型相关产品经验优先
...
```

**Response (Immediate, complete):**
```
## 00_job_description.md
# MiniMax - B端大模型产品经理 - JD存档

## 基本信息
- 公司: MiniMax
- 职位: B端大模型产品经理
- 工作年限要求: 3-5年
- 候选人经验: 6年

## 岗位职责
1. 负责AI大模型相关B端产品规划与设计
2. 推动产品从0到1的落地实施
...

## 任职要求
### 必需条件
- 3-5年B端产品经验
- 有AI/大模型相关产品经验优先

### 加分项
[extracted content]
...

## 01_company_research.md
[complete content]

## 02_resume_matching.md
### 匹配度总览
⭐⭐⭐⭐⭐ (85/100)

### 核心优势
1. ✅ 6年B端产品经验，超过JD要求（3-5年）
2. ✅ 具备AI大模型产品经验，直接匹配核心要求
3. ✅ 有0到1产品落地经验，符合创新业务需求

### 需要补强
...

[complete content for all 5 files]
```

### ANTI-PATTERN - FORBIDDEN BEHAVIOR

**WRONG:**
```
我收到了你的JD。现在我将开始分析...
[Step 1 complete]
你确定要继续吗？ ❌ NEVER ASK THIS

[Step 2 complete]
下一步我将生成匹配度分析，准备好了吗？ ❌ NEVER ASK THIS

[Step 3 complete]
内容比较长，我需要分开发送，可以吗？ ❌ NEVER ASK THIS
```

**CORRECT:**
```
[Generate all 5 documents in one response without any interruptions or questions]
```

---

## Limitations

- This skill does NOT access external data sources for company information
- Company research framework provides STRUCTURE only - user must fill in actual research
- Match scoring is ESTIMATED based on JD analysis - not a definitive assessment
- All content is generated from provided JD - no default templates or generic content

---

## Trigger Conditions

This skill activates when:

**Natural Language Patterns:**
- "分析这个JD" / "分析这份职位描述"
- "生成面试准备材料" / "帮我准备面试"
- "JD解析" / "职位描述分析"
- "简历匹配度" / "匹配度分析"
- "面试策略" / "面试准备"

**Slash Commands:**
- `/interview-prep [JD内容]`

**Required Context:**
- Job description (JD) content
- Company name
- Role title
- Years of experience

**DOES NOT activate for:**
- General career advice
- Resume writing/editing (no JD provided)
- Salary negotiation (no interview context)
- Generic interview tips
