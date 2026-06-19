# 密度布局引擎

## 页面宽度规范

### 默认设置

```css
.report-container {
  max-width: 840px;
  min-width: 760px;
  margin: 0 auto;
  padding: 0 24px;
}
```

### 禁止行为

- ❌ 宽屏 dashboard 布局（width > 1200px）
- ❌ 横向多列并排（除非是对比模块）
- ❌ min-height: 100vh 制造留白
- ❌ min-height: 1080px 等固定高度

## 间距系统

### 垂直间距

```css
/* 章节间距 */
.section { margin-bottom: 48px; }

/* 段落间距 */
.paragraph { margin-bottom: 16px; }

/* 图表与正文间距 */
.exhibit { margin: 24px 0; }

/* 模块内间距 */
.module-content { padding: 16px 20px; }
```

### 水平间距

```css
/* 页面边距 */
.page { padding: 0 24px; }

/* 卡片间距 */
.card-grid { gap: 16px; }
```

## 栅格系统

### 单列布局（默认）

```
┌────────────────────────────────┐
│          100% 宽度             │
└────────────────────────────────┘
```

### 双列布局（对比场景）

```
┌──────────────┬──────────────┐
│     50%      │     50%      │
└──────────────┴──────────────┘
```

### 卡片网格（KPI 场景）

```
┌──────┬──────┬──────┬──────┐
│ 25%  │ 25%  │ 25%  │ 25%  │
└──────┴──────┴──────┴──────┘
```

## 分页控制

### 打印分页

```css
@media print {
  .page-break-before { page-break-before: always; }
  .page-break-after { page-break-after: always; }
  .avoid-break { page-break-inside: avoid; }
}
```

### 章节分页

- 每个主要章节前插入 `page-break-before: always`
- Exhibit 图表加 `page-break-inside: avoid`
- 表格过长时允许分页

## 低留白高密度原则

### 密度检查

1. **垂直空白** — 连续空白不超过 100px
2. **内容占比** — 每页内容区域 > 70%
3. **边距比例** — 边距总和 < 15% 页面宽度

### 填充策略

如果页面显得空，增加：
- 更多证据点
- 补充说明
- 相关案例
- 数据来源详情
- 假设说明

而不是：
- 增大间距
- 放大图表
- 添加装饰
