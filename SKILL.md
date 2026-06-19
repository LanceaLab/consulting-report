---
name: consulting-report
description: Use when creating or revising vertical, self-contained HTML consulting reports with consulting-firm style structure, exhibit-driven analysis, source grading, and strict layout rules for cover pages, tables, competitor analysis cards, action titles, and PDF-ready browser output.
metadata:
  short-description: Create professional vertical HTML consulting reports
---

# Consulting Report

## Purpose

生成一份竖屏、纵向滚动、单文件自包含的专业 HTML 咨询报告。风格参考麦肯锡、BCG 等顶级咨询公司：内容分析有厚度，逻辑清晰，图表 Exhibit 化，适合浏览器阅读和打印成 PDF。

不要生成横屏 PPT、16:9 slide-like 页面、营销 landing page 或纯 dashboard，除非用户明确要求。

## 核心理念

本技能来自真实项目迭代经验（参考户外品牌跨境电商报告 11 轮迭代），核心教训：

1. **封面极简** — 只放标题、副标题、客户画像、日期。核心结论不放封面
2. **表格永不嵌套** — 这是红线
3. **竞品分析用卡片** — 不是表格
4. **只改用户指出的问题** — 不擅自动已确认的内容
5. **配色根据主题选** — 不是固定深蓝

## Required References

生成 HTML 前必须读取：

- **references/report-structure-rules.md**：**【最高优先级】** 封面设计、表格排版、竞品分析排版、配色、来源标注、版本迭代的强制规范。任何冲突以此文件为准
- references/page-density-standard.md：每页信息密度、证据密度和页面 QA 标准
- references/exhibit-library.md：Exhibit 模块选择与用法

以下可选参考（丰富报告结构时使用）：
- references/cover-art-direction.md：封面背景图的行业差异化
- references/density-layout-engine.md：版式宽度、间距、栅格控制
- references/page-archetypes.md：完整报告页打包方式
- references/evidence-transfer-protocol.md：从长 MD 迁移证据到 HTML

## Workflow

### Step 0：读取规范（必须）

**生成任何报告前，必须先读取 `references/report-structure-rules.md`**，确认封面、表格、竞品分析等强制规范。

### Step 1：理解内容

阅读用户提供的所有材料，判断：
- 报告主题、受众、使用场景、决策问题
- 核心结论是什么
- 有哪些支撑数据
- 竞品分析是否需要

### Step 2：选择配色

根据报告主题和行业选择配色（不默认深蓝）：
- 保持单色系设计：同一色系的深浅变化
- 选择 1 个主色 + 1 个辅助色 + 1 个强调色 + 中性色系统
- 功能色通用：橙=关键数据、红=风险、绿=正面

### Step 3：规划结构

根据调研主题定制报告结构（没有通用的"标准结构"），典型参考：
- 执行摘要
- 背景/必要性分析
- 市场/行业格局
- 细分选择/策略
- 竞品深度分析
- 预算/路线图
- 信息来源与可信度

### Step 4：选择 Exhibit

根据数据形态选择图表类型（参考 exhibit-library.md）：
- 普通报告 5-8 个 Exhibit
- 数据密集报告 8-12 个 Exhibit
- 遇到对比、趋势、排名、百分比、增速、份额时，优先图表化

### Step 5：设计封面

- 深色或与主题匹配的背景
- 简洁几何装饰线
- **只放**：标题、副标题、客户画像（1-2句话）、日期
- **不放**：核心结论、表格、两栏布局、数据网格

### Step 6：构建正文页

每页都是完整的咨询报告页，包含：
- **Action Title**：一句结论性标题（灰底 + 左边线）
- **分析正文**：说明结论、为什么成立、对受众意味着什么
- **主 Exhibit**：编号、结论式标题、清晰图例、来源说明
- **So What 模块**：灰底左边线，突出决策含义

### Step 7：竞品分析（如有）

使用卡片布局，不用表格：

```html
<div class="brand-section">
  <div class="brand-header">品牌名 · 定位标签</div>
  <div class="brand-content">
    <div class="data-grid"><!-- 四宫格数据卡片 --></div>
    <div class="insight-block"><!-- 洞察列表 --></div>
    <div class="lesson-grid"><!-- 借鉴/规避双栏对比 --></div>
  </div>
</div>
```

横向竞品对比使用独立 Exhibit 表格，不嵌套在卡片内。

### Step 8：信息来源（必须）

- 可信度分级标准表（A/B/C 三级）
- 完整来源列表表格（按类别分组）
- 不用「信息缺口」替代来源说明

### Step 9：输出前自查（必须）

逐项检查：
- [ ] 封面是否只有标题、副标题、客户画像、日期？
- [ ] 是否存在表格嵌套表格？
- [ ] 是否存在卡片内嵌表格？
- [ ] 竞品分析是否使用卡片布局？
- [ ] 每个章节内容是否完整？
- [ ] 信息来源是否完整？
- [ ] 配色是否克制专业？

### Step 10：输出

- 保存为自包含 `.html` 文件（CSS/SVG 内嵌，不依赖外部 CDN）
- 部署获得预览链接
- 交付链接给用户

## Non-Negotiables

### 封面强制规范
- **封面只允许**：标题、副标题、客户画像（1-2句话）、日期
- **封面禁止**：表格、两栏布局、数据网格、核心结论、KV 对
- 核心结论放在「执行摘要」章节

### 表格排版强制规范
- **绝对禁止表格嵌套表格**：任何 `<table>` 内部不得再出现 `<table>`
- **绝对禁止卡片内嵌表格**：`.brand-content`、`.brand-section` 等容器内不得直接放 `<table>`
- **绝对禁止 Exhibit 内嵌 Exhibit**
- 竞品/品牌分析使用 `.brand-section` + `.data-grid` + `.insight-block` + `.lesson-grid`
- 横向竞品对比使用独立 Exhibit 表格，不嵌套在卡片内
- 按子场景拆分行，有「场景」列，用 rowspan 合并同值单元格

### 配色规范
- **不默认深蓝**：根据报告主题、行业、受众选择配色
- 保持单色系设计：同一色系的深浅变化
- 禁止多彩配色、花哨渐变、3D 效果、装饰性阴影

### 内容完整性
- 每个章节包含完整内容，不简化、不合并
- 新增板块不挤占已有内容

### 版本迭代铁律
- **只改用户指出的问题，不擅自修改其他内容**
- 用户确认某版某板块「做得最好」时，后续版本不得改动
- 禁止在版本迭代中删减已有的详细内容

### 其他不可违反项
- 竖屏/portrait 报告页面，不是横屏幻灯片
- 默认页面宽度约 760-840px
- 封面必须有主题视觉背景（非纯色/渐变）
- 每页有足够信息密度（结论 + 证据 + 解释 + 图表）
- 每页都是完整咨询报告页（Action Title + 分析 + Exhibit + So What）
- 完整报告必须有独立目录页
- Exhibit 编号、结论式标题、清晰图例/轴线、来源说明
- 推断型图表标注 qualitative / directional / illustrative
- 不编造精确数据

## Output

最终保存为描述性 `.html` 文件，部署后交付预览链接。
