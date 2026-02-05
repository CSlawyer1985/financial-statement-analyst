# 核心指标详解索引

## 使用说明

本目录包含30个核心财务指标的详细解释文件，按类别组织。

**动态加载**: 用户询问某个指标时，动态加载该指标的详解文件（约1,000-2,000 tokens）。

---

## 指标分类

### 一、盈利能力指标（6个）

| 指标 | 文件 | 核心内容 |
|------|------|---------|
| 毛利率 | [profitability/gross_margin.md](profitability/gross_margin.md) | 产品竞争力、定价能力 |
| 核心利润率 | [profitability/core_profit_margin.md](profitability/core_profit_margin.md) | 主业盈利能力 |
| 净利率 | [profitability/net_profit_margin.md](profitability/net_profit_margin.md) | 综合盈利能力 |
| ROE | [profitability/roe.md](profitability/roe.md) | 股东回报率（含杜邦分析） |
| ROA | [profitability/roa.md](profitability/roa.md) | 资产使用效率 |
| ROIC | [profitability/roic.md](profitability/roic.md) | 投入资本回报率（价值投资核心） |

### 二、营运能力指标（6个）

| 指标 | 文件 | 核心内容 |
|------|------|---------|
| 应收账款周转率 | [operation/receivables_turnover.md](operation/receivables_turnover.md) | 回款效率 |
| 存货周转率 | [operation/inventory_turnover.md](operation/inventory_turnover.md) | 存货管理效率 |
| 总资产周转率 | [operation/total_asset_turnover.md](operation/total_asset_turnover.md) | 资产使用效率 |
| 固定资产周转率 | [operation/fixed_asset_turnover.md](operation/fixed_asset_turnover.md) | 固定资产使用效率 |
| 净资产周转率 | [operation/net_asset_turnover.md](operation/net_asset_turnover.md) | 净资产使用效率 |
| 营运周期 | [operation/operating_cycle.md](operation/operating_cycle.md) | 资金占用时间 |

### 三、偿债能力指标（6个）

| 指标 | 文件 | 核心内容 | 状态 |
|------|------|---------|------|
| 流动比率 | [solvency/current_ratio.md](solvency/current_ratio.md) | 短期偿债能力 | ✅ 已深化（v1.4.0） |
| 速动比率 | [solvency/quick_ratio.md](solvency/quick_ratio.md) | 即时偿债能力 | ✅ 已深化（v1.4.0） |
| 资产负债率 | [solvency/debt_to_asset_ratio.md](solvency/debt_to_asset_ratio.md) | 财务杠杆 | ✅ 已深化（v1.4.0） |
| 利息保障倍数 | [solvency/interest_coverage.md](solvency/interest_coverage.md) | 利息支付能力 | ✅ 已深化（v1.4.0） |
| 现金比率 | [solvency/cash_ratio.md](solvency/cash_ratio.md) | 现金储备 | ✅ 已深化（v1.5.0） |
| 有息负债率 | [solvency/interest_bearing_debt_ratio.md](solvency/interest_bearing_debt_ratio.md) | 真实财务杠杆 | ✅ 已深化（v1.5.0） |

### 四、成长能力指标（4个）

| 指标 | 文件 | 核心内容 |
|------|------|---------|
| 营收增长率 | [growth/revenue_growth.md](growth/revenue_growth.md) | 收入增长速度 |
| 净利润增长率 | [growth/net_profit_growth.md](growth/net_profit_growth.md) | 利润增长速度 |
| 总资产增长率 | [growth/total_asset_growth.md](growth/total_asset_growth.md) | 规模扩张速度 |
| 核心利润增长率 | [growth/core_profit_growth.md](growth/core_profit_growth.md) | 主业利润增长速度 |

### 五、现金流指标（4个）

| 指标 | 文件 | 核心内容 | 状态 |
|------|------|---------|------|
| 经营现金流/净利润 | [cashflow/ocf_to_net_income.md](cashflow/ocf_to_net_income.md) | 盈利现金含量 | ✅ 已深化（v1.4.1） |
| 销售现金率 | [cashflow/sales_cash_ratio.md](cashflow/sales_cash_ratio.md) | 收入现金含量 | ✅ 已深化（v1.5.0） |
| 自由现金流 | [cashflow/free_cash_flow.md](cashflow/free_cash_flow.md) | 真实可支配现金 | ✅ 已深化（v1.4.1） |
| 资本性支出/折旧 | [cashflow/capex_to_depreciation.md](cashflow/capex_to_depreciation.md) | 投资扩张力度 | ✅ 已深化（v1.5.0） |

### 六、舞弊预警指标（4个）

| 指标 | 文件 | 核心内容 | 状态 |
|------|------|---------|------|
| 应收账款增长率偏离 | [fraud_warning/receivables_growth_deviation.md](fraud_warning/receivables_growth_deviation.md) | 虚假收入风险 | ✅ 已深化（v1.4.2） |
| 存货增长率偏离 | [fraud_warning/inventory_growth_deviation.md](fraud_warning/inventory_growth_deviation.md) | 成本操纵风险 | ✅ 已深化（v1.4.2） |
| 前五大客户占比 | [fraud_warning/top5_customers_ratio.md](fraud_warning/top5_customers_ratio.md) | 客户集中度风险 | 待深化 |
| 非经常性损益占比 | [fraud_warning/non_recurring_items_ratio.md](fraud_warning/non_recurring_items_ratio.md) | 盈利可持续性风险 | 待深化 |

---

## 指标间关联

### 杜邦分析体系
```
ROE = 净利率 × 总资产周转率 × 权益乘数
```

### 盈利质量链
```
毛利率 → 核心利润率 → 净利率 → 经营现金流/净利润 → 自由现金流
```

### 营运效率链
```
应收账款周转率 + 存货周转率 - 应付账款周转率 = 营运周期
```

### 价值创造链
```
ROIC vs WACC → 经济利润 → 企业价值
```

---

## 使用建议

1. **快速诊断**: 使用核心指标快速识别高风险企业
2. **深度分析**: 结合多个指标进行综合分析
3. **行业对标**: 必须与行业平均水平对比
4. **趋势分析**: 分析多年数据，识别趋势
5. **交叉验证**: 用不同指标交叉验证结论

---

## 更新日志

- **v1.5.0** (2026-02-04): 深化精选B级指标（6个）+ 投资分析补充
  - 有息负债率：68行 → 558行（+490行），新增行业对标（8个行业）、典型案例（茅台、恒大、长江电力）、指标联动
  - 核心利润增长率：64行 → 912行（+848行），新增行业对标（10个行业）、典型案例（特斯拉、海天、航空）、利润质量分析
  - 营运周期：128行 → 1046行（+918行），新增行业对标（15个行业）、典型案例（沃尔玛、制造、建筑、茅台）、营运效率预警
  - 资本支出/折旧：62行 → 795行（+733行），新增行业对标（12个行业）、典型案例（特斯拉、新能源、长江电力）、扩张风险预警
  - 销售现金率：59行 → 253行（+194行），新增行业对标（10个行业）、典型案例（茅台、建筑）、虚假收入识别
  - 现金比率：55行 → 249行（+194行），新增行业对标（9个行业）、典型案例（腾讯、恒大）、流动性危机预警
- **v1.4.2** (2026-02-04): 深化舞弊预警核心指标（应收账款增长偏离、存货增长偏离）
  - 应收账款增长偏离：75行 → 568行（+493行），新增行业对标、典型案例、舞弊识别（虚构销售）、实战应用
  - 存货增长偏离：75行 → 564行（+489行），新增行业对标、典型案例、舞弊识别（少转成本）、实战应用
- **v1.4.1** (2026-02-04): 深化现金流核心指标（自由现金流、经营现金流/净利润）
  - 自由现金流：89行 → 545行（+456行），新增行业对标、典型案例、指标联动、实战应用
  - 经营现金流/净利润：82行 → 554行（+472行），新增行业对标、典型案例、舞弊识别、实战应用
- **v1.4.0** (2026-02-04): 深化偿债能力（4个）和成长能力（2个）核心指标
  - 流动比率：87行 → 487行（+400行）
  - 速动比率：60行 → 497行（+437行）
  - 资产负债率：84行 → 478行（+394行）
  - 利息保障倍数：86行 → 485行（+399行）
  - 营收增长率：96行 → 483行（+387行）
  - 净利润增长率：63行 → 476行（+413行）
- **v1.3.0** (2026-02-04): 创建30个指标详解文件
