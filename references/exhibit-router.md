# Exhibit 路由器

## 数据形态 → Exhibit 类型映射

### 对比类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| A vs B 两项对比 | side-by-side-comparison |
| 多项指标对比 | grouped-bar-chart |
| 前后对比 | before-after-panel |
| 竞品对比 | competitive-matrix |

### 趋势类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| 单指标时间序列 | line-chart |
| 多指标时间序列 | multi-line-chart |
| 增长率趋势 | growth-waterfall |
| 里程碑演进 | timeline |

### 构成类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| 份额/占比 | pie-chart 或 stacked-bar |
| 层级结构 | treemap |
| 收入/成本构成 | waterfall-chart |
| 流程分解 | funnel-chart |

### 分布类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| 双维度散布 | scatter-plot |
| 四象限定位 | quadrant-matrix |
| 风险/机会矩阵 | risk-opportunity-matrix |
| 优先级排序 | bubble-chart |

### 关系类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| 组织/架构 | org-chart |
| 流程/路径 | flow-diagram |
| 因果/影响 | impact-chain |
| 生态/网络 | ecosystem-map |

### KPI 类
| 数据形态 | 推荐 Exhibit |
|---------|-------------|
| 核心指标一览 | kpi-dashboard |
| 单指标进度 | gauge-chart |
| 指标得分 | scorecard |
| 基准对照 | benchmark-bars |

## 选择决策树

```
1. 数据是否有时间维度？
   ├─ 是 → 趋势类 Exhibit
   └─ 否 → 继续
   
2. 数据是否涉及对比？
   ├─ 是 → 对比类 Exhibit
   └─ 否 → 继续
   
3. 数据是否表达构成/占比？
   ├─ 是 → 构成类 Exhibit
   └─ 否 → 继续
   
4. 数据是否需要多维定位？
   ├─ 是 → 分布类 Exhibit
   └─ 否 → 继续
   
5. 数据是否表达关系/结构？
   ├─ 是 → 关系类 Exhibit
   └─ 否 → KPI 类 Exhibit
```
