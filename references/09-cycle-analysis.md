# Cycle Analysis: Identifying Where We Are in the Cycle

> When to read this file: When analyzing any company or industry, determining cycle position, adjusting valuation for cyclicality, or identifying leading indicators. **Mandatory for all deep analyses (Path B).**

---

## Core Principle: Cycles Are Inevitable, But Ignoring Them Is Fatal

> "You only find out who is swimming naked when the tide goes out." — 1992 Letter

Buffett's entire career is built on cycle awareness — buying when others are fearful (troughs), refusing to overpay when others are greedy (peaks). Cycle-blind analysis is the #1 source of "value traps" and overpayment.

**The fundamental error:** Valuing a cyclical company at peak earnings using a normal multiple. This makes the company look cheap when it is actually expensive.

---

## Three Cycle Layers

Every company sits at the intersection of three independent cycles. Each must be assessed separately.

### Layer 1: Macro / Credit Cycle

**What it is:** The overall economic environment — interest rates, credit availability, GDP growth, inflation.

**Why it matters for valuation:**
- Determines the discount rate (higher rates = lower present value)
- Drives overall market sentiment (affects all stocks)
- Changes the cost of capital for every business

**Key indicators:**

| Indicator | What to Watch | Where to Find |
|-----------|---------------|---------------|
| Central bank policy rate | Direction (rising/falling/flat) + magnitude | Federal Reserve, PBOC, ECB official announcements |
| Yield curve (10Y - 2Y) | Inverted = recession signal | Treasury.gov, professional financial terminals |
| Credit spreads (BAA - AAA) | Widening = risk-off, tightening = risk-on | Bloomberg, FRED |
| PMI (Purchasing Managers Index) | >50 = expansion, <50 = contraction | ISM, Caixin PMI |
| Unemployment rate | Direction and rate of change | Bureau of Labor Statistics, NBS |

**Buffett's macro principle:**
> "We don't forecast macro. We prepare for all macro scenarios." — Consistent across decades of letters.

He does not bet on macro direction — he ensures portfolio companies survive all scenarios.

### Layer 2: Industry Cycle

**What it is:** The supply-demand dynamics specific to an industry. Most industries have cycles; the length and amplitude vary.

**Typical cycle lengths by industry:**

| Industry | Cycle Length | Key Driver |
|----------|-------------|------------|
| Semiconductors | 3-4 years | Capacity buildout vs. demand |
| Oil & Gas | 5-8 years | Capex cycle, OPEC decisions |
| Banking | 7-10 years | Credit cycle, regulation |
| Airlines | 5-7 years | Capacity, fuel prices, demand shocks |
| Real estate | 10-15 years | Construction pipeline, interest rates |
| Consumer staples | Minimal cyclicality | Steady demand |
| Insurance (P&C) | 5-7 years | "Hard market" vs. "soft market" |
| Autos | 3-5 years | Replacement cycle, credit availability |

**How to identify industry cycle position:**

| Signal | Peak Indicator | Trough Indicator |
|--------|---------------|-----------------|
| Capacity utilization | >85% (tight) | <70% (slack) |
| Industry capex growth | Surging (building capacity) | Collapsed (no one investing) |
| Pricing trend | Rising across industry | Falling / price wars |
| M&A activity | High (empire-building) | Low / distressed sales |
| New entrants | Flooding in | Exiting / bankrupt |
| Margins (industry-wide) | Abnormally high | Depressed or negative |

**Buffett's industry cycle wisdom:**
The airline industry taught Buffett about cyclical traps. Despite decades of passenger growth, airlines collectively destroyed capital for 40+ years due to cyclicality:

> "If a farsighted capitalist had been present at Kitty Hawk, he would have done his successors a huge favor by shooting Orville down." — 2007 Letter

He later invested in airlines (2016) and exited entirely (2020) — the cycle lesson applied in real-time.

### Layer 3: Company-Specific Cycle

**What it is:** The individual company's position in its own earnings/product/investment cycle, independent of macro and industry.

**What to assess:**

| Dimension | Questions |
|-----------|-----------|
| Product cycle | Is the company between product launches? Post-launch surge? Pre-launch drought? |
| Margin cycle | Are margins at historical highs, lows, or mid-range? What is driving them? |
| Capex cycle | In heavy investment phase (depressing earnings) or harvesting phase (boosting earnings)? |
| Market share cycle | Gaining, stable, or losing? |

**Critical test:** Are current earnings representative of "normal" earning power, or are they temporarily inflated/depressed?

---

## A-Share Industry Valuation Cycle Tool: Shenwan (申万) Classification

### Data Source

**Primary tool for A-share industry cycle positioning:**

**乐咕乐股网 — 申万行业估值一览表**
URL: `https://legulegu.com/stockdata/sw-industry-overview`

Provides daily-updated:
- **静态市盈率 (Static PE)** + 历史百分位
- **TTM滚动市盈率 (Trailing PE)** + 历史百分位
- **市净率 (PB)** + 历史百分位
- **静态股息率 (Dividend Yield)** + 历史百分位
- Coverage: 申万1级 (31 industries), 申万2级 (~130), 申万3级 (~300+)

Each industry links to a detail page with full historical chart: `/stockdata/sw-industry-2021?industryCode={code}`

**Data authority level:** Medium-High. Data is computed from public market prices and company filings. Cross-reference with Wind/Choice terminals for critical decisions.

> ⚠️ This data is a SNAPSHOT. Always check the actual page for the latest date. Percentile ranges shift as history extends. Data below is illustrative — verify before use.

### How to Use Percentiles for Cycle Positioning

The **historical percentile** is the single most powerful quick-cycle indicator for A-share industries:

| Percentile Range | Cycle Position | Buffett Interpretation | Action |
|-----------------|---------------|----------------------|--------|
| **0–10%** | Deep trough | "Mr. Market is deeply depressed" | Strong buy signal IF moat intact + no structural decline |
| **10–20%** | Trough zone | "Quality merchandise marked down" | Favorable entry zone for quality companies |
| **20–40%** | Below average | "Reasonable value" | Selective buying with margin of safety |
| **40–60%** | Mid-range | "Fair price" | Hold / wait for better entry |
| **60–80%** | Above average | "Optimism rising" | Caution; reduce position sizing |
| **80–90%** | Peak zone | "Mr. Market is euphoric" | Avoid new buys; consider trimming |
| **90–100%** | Extreme peak | "Frothy — margin of safety gone" | Do NOT buy; existing holders review sell criteria |

### Cross-Metric Confirmation (Critical)

**Never rely on a single metric's percentile.** Always check at least 3 of the 4 metrics:

- **PE + TTM PE percentile** both high (>70%) → Earnings cycle peak confirmed
- **PB percentile low (<20%) but PE high** → Earnings collapsed (trough), but book value floor established → potential opportunity
- **Dividend yield percentile high (>80%)** → Either price has fallen (good) or special dividends (investigate)
- **PE low + PB low + Dividend yield high** → Classic trough signal — strongest buy zone

**Divergence signals:**
- PE percentile rising but PB percentile falling → Earnings recovering faster than asset values → early recovery phase
- PE percentile falling but PB stable → Earnings declining but balance sheet solid → potential value trap if structural

### 申万一级行业估值快照 (2026-04-24, illustrative)

> ⚠️ THIS IS A POINT-IN-TIME SNAPSHOT. Percentiles shift daily. Always check legulegu.com for current data before making decisions.

| 行业 | 静态PE | PE百分位 | TTM PE | TTM百分位 | PB | PB百分位 | 股息率 | 股息百分位 | 周期判断 |
|------|--------|---------|--------|----------|-----|---------|--------|-----------|---------|
| **非银金融** | 10.36 | **0.10%** | 10.19 | **0.30%** | 1.29 | 13.88% | 2.35% | 78.76% | ⬇️ **极度低估** |
| **食品饮料** | 19.56 | **9.20%** | 20.75 | 14.38% | 4.09 | 17.07% | 4.15% | 99.56% | ⬇️ **底部区间** |
| **家用电器** | 15.14 | 15.69% | 15.13 | 30.19% | 2.46 | 29.47% | 3.93% | 99.44% | ⬇️ **偏低估** |
| **医药生物** | 29.65 | 27.10% | 29.96 | 34.27% | 2.77 | 17.43% | 1.68% | 88.02% | ⬇️ PB偏低 |
| **美容护理** | 32.66 | 23.60% | 33.77 | 25.11% | 2.75 | 14.32% | 2.11% | 93.68% | ⬇️ PB偏低 |
| **交通运输** | 15.59 | 38.15% | 15.78 | 42.98% | 1.27 | 16.04% | 3.42% | 87.26% | ⬇️ PB偏低 |
| **房地产** | 34.63 | 89.27% | 35.94 | 91.11% | 0.91 | **8.12%** | 1.74% | 60.51% | ⚠️ PE高+PB极低=盈利坍塌 |
| **建筑材料** | 32.31 | 97.80% | 32.43 | **99.97%** | 1.82 | 46.44% | 2.67% | 69.34% | ⬆️ **PE极度过热** |
| **电子** | 68.12 | 91.71% | 65.14 | **96.98%** | 6.06 | **99.50%** | 0.52% | 16.80% | ⬆️ **全面极度过热** |
| **综合** | 108.8 | 96.33% | 101.2 | 95.73% | 3.25 | 86.30% | 0.57% | 31.21% | ⬆️ **极度过热** |
| **银行** | 7.05 | 81.22% | 7.02 | 83.86% | 0.68 | 32.89% | 5.39% | 79.64% | ⚠️ PE高位但绝对值低 |
| **煤炭** | 17.03 | 65.36% | 18.75 | 76.59% | 1.80 | 62.08% | 4.85% | 71.32% | 中性偏高 |
| **钢铁** | 25.44 | 71.76% | 23.84 | 80.65% | 1.23 | 63.90% | 2.03% | 32.47% | ⬆️ TTM偏高 |
| **机械设备** | 37.52 | 72.17% | 36.83 | 71.77% | 3.09 | 83.35% | 1.27% | 46.94% | ⬆️ PB偏高 |
| **汽车** | 25.45 | 66.80% | 25.70 | 72.48% | 2.48 | 65.86% | 1.65% | 43.26% | 中性偏高 |
| **基础化工** | 30.34 | 61.33% | 29.26 | 69.64% | 2.68 | 56.67% | 1.40% | 53.29% | 中性 |
| **国防军工** | 86.07 | 69.50% | 74.87 | 65.32% | 4.31 | 80.11% | 0.53% | 79.91% | ⬆️ PB偏高 |

> **Reading this table for cycle analysis:**
> - ⬇️ industries with low PE percentile + low PB percentile = likely near cycle trough → Buffett's "quality merchandise marked down"
> - ⬆️ industries with high PE + high PB percentile = likely near cycle peak → avoid or trim
> - ⚠️ anomalies (like 房地产: high PE + extremely low PB) require deeper investigation — earnings collapse makes PE misleading; PB floor may indicate structural not cyclical decline

### How to Apply in Analysis Workflow

**Step 1:** Before analyzing any A-share company, check legulegu.com for its Shenwan industry's current percentile ranking.

**Step 2:** Identify cycle position from the cross-metric confirmation table above.

**Step 3:** Apply the Valuation Adjustment Matrix (next section) based on the identified cycle position.

**Step 4:** For detail, click through to the industry's historical chart to see the full percentile range over time — confirm whether the current reading is a new normal or a genuine cycle extreme.

**Step 5:** Compare the industry's current percentile with its 10-year percentile range. If an industry consistently trades at 30-50th percentile, a reading of 15th is significant. If it ranges 50-90th, then 50th is actually "cheap for this industry."

### Industry Detail Pages

Each industry links to: `https://legulegu.com/stockdata/sw-industry-2021?industryCode={code}`

These detail pages show:
- Full historical PE/PB/dividend charts with percentile bands
- Current value vs. historical min/25th/50th/75th/max
- Useful for confirming whether a reading is a genuine cycle extreme or within normal range

---

## Cycle-Adjusted Valuation

### The #1 Rule

**Never use a single year's earnings to value a cyclical business.**

For cyclical companies (semiconductors, resources, banking, airlines, etc.):
- Use **7-10 year average earnings** (Method 3 from `06-valuation-capital.md`)
- Apply a **conservative multiple** (10-15x, not the peak multiple)
- Then apply margin of safety on top

### Valuation Adjustment Matrix

| Cycle Position | Earnings Used | Multiple | Margin of Safety |
|---------------|---------------|----------|-----------------|
| **Trough** | Average or trough+recovery estimate | Conservative (12-15x) | Standard |
| **Recovery** | Average earnings | Conservative (12-15x) | Standard |
| **Mid-cycle** | Current or average | Normal (15-20x for quality) | Standard |
| **Peak** | Average earnings (NOT current) | Conservative (10-12x) | **Increase by 10%+** |
| **Late-cycle** | Average earnings | Conservative (10-12x) | **Increase by 15%+** |

### Non-Cyclical Companies

For companies with stable, predictable earnings (consumer staples, utilities, subscription software):
- Cycle adjustment is minimal
- Current earnings are more representative
- Focus on structural moat quality, not cycle position

---

## Leading Indicators by Industry

Use these to anticipate cycle turns BEFORE they show up in earnings:

### General Leading Indicators (all industries)
1. **Order backlog trend** (rising = future revenue secured)
2. **Inventory build-up** (rising inventory + falling orders = warning)
3. **Pricing power changes** (discounting to move product = cycle turning)
4. **Management tone in conference calls** (cautious language shift = early warning)

### Industry-Specific Leading Indicators

| Industry | Leading Indicators |
|----------|-------------------|
| Semiconductors | Book-to-bill ratio, fab utilization, DRAM pricing |
| Banking | Loan growth, NPL trend, net interest margin, credit spreads |
| Insurance | Combined ratio trend, premium growth, catastrophe losses |
| Real estate | New housing starts, mortgage rates, vacancy rates |
| Oil & Gas | Rig count, inventory levels, forward curve |
| Retail | Same-store sales trend, inventory/sales ratio |
| Airlines | Load factor, fuel prices, booking trends |

---

## Buffett's Cycle-Related Wisdom

### Buying at Cycle Troughs

> "Whether we're talking about socks or stocks, I like buying quality merchandise when it is marked down." — 2008 Letter

Buffett's greatest returns came from deploying capital during crises:
- 1974: Bought stocks aggressively during the bear market
- 1990: Bought Wells Fargo during the banking crisis
- 2008: Invested in Goldman Sachs, GE, BofA during the financial crisis
- 2020: Reduced airline positions during COVID (the exception — structural change, not just cycle)

### Refusing to Buy at Cycle Peaks

> "The most common cause of low prices is pessimism — sometimes pervasive, sometimes specific to a company or industry. We want to do business in such an environment, not because we like pessimism but because we like the prices it produces." — 1990 Letter

He avoids buying when optimism is at its peak — not because he predicts the top, but because the margin of safety is insufficient.

### The Difference Between Cycle and Structural Change

**Critical distinction:** Not every downturn is a cycle. Some are permanent structural changes.

| Cycle (temporary) | Structural (permanent) |
|-------------------|----------------------|
| Banking crisis of 2008 | Newspaper classifieds → Craigslist/Google |
| Oil price crash of 2014-16 | Film photography → digital |
| Semiconductor downturn of 2019 | Department stores → e-commerce |
| COVID impact on dining | Landline phones → mobile |

**Buffett's test:** "Will this industry look fundamentally the same in 10 years?" If yes → cycle. If no → structural disruption.

> "When a management with a reputation for brilliance tackles a business with a reputation for bad economics, it is the reputation of the business that remains intact." — Textile lesson applies to cycle traps too.

### Leverage + Cycle = Disaster

> "A string of wonderful numbers multiplied by a single zero always equals zero." — 2022 Letter

Cyclical companies with high leverage are the most dangerous category. At cycle troughs:
- Earnings collapse
- Debt remains fixed
- Covenants may be breached
- Forced asset sales at the worst time

**Rule:** For cyclical companies, require even lower leverage than normal. Debt/EBITDA < 1.5x (not 2x) and interest coverage > 7x (not 5x).

---

## Industry Policy Analysis (Mandatory for A-Share Analysis)

> Buffett does not invest based on policy speculation. But ignoring policy in A-share markets is negligent — policy is the single largest non-market force affecting industry economics.

### Data Source Authority (Policy — STRICT)

**Policy information MUST come from these sources (priority order):**

| Priority | Source | What It Provides | Authority |
|----------|--------|------------------|-----------|
| 1 | **国务院公报 / 国务院 www.gov.cn** | 国家级产业政策、五年规划、重大法规 | **Gold standard** |
| 2 | **发改委 www.ndrc.gov.cn** | 产业指导目录、准入条件、产能政策 | **Gold standard** |
| 3 | **工信部 www.miit.gov.cn** | 行业准入、技术标准、产能置换、补贴细则 | **Gold standard** |
| 4 | **证监会 / 银保监会 / 央行** | 金融行业监管政策、资本要求 | **Gold standard** |
| 5 | **各部委联合发文（多部门政策）** | 跨行业协调政策、配套措施 | **Gold standard** |
| 6 | **新华社 / 人民日报政策解读** | 官方权威解读、政策意图阐明 | High |
| 7 | **Wind/Choice/Bloomberg 政策日历** | 政策时间线、历史政策数据库 | High |
| 8 | **行业协会官网（中汽协、中钢协等）** | 行业数据、政策反馈、标准制定 | Medium |
| 9 | **券商研报（中信/中金/国泰君安政策专题）** | 政策影响分析、受益标的梳理 | Medium — 必须cross-reference |
| 10 | 财经自媒体 / 股评 / 雪球帖子 | 非官方解读 | **FORBIDDEN as primary source** |

**Rule:** Any policy claim used in analysis MUST cite the original government document (发文字号 or 发布日期). No exceptions.

### Three Time Horizons for Policy Analysis

Every industry analysis must examine policy across three time horizons:

| Horizon | Time Range | What to Examine | Where to Look |
|---------|-----------|-----------------|---------------|
| **Latest Policy** (最新政策) | Last 3 months | 最新发布的产业政策、监管文件、补贴调整 | 各部委官网新闻发布、国务院政策例行吹风会 |
| **Recent Policy** (近期政策) | Last 1-2 years | 政策趋势演变、执行效果、调整方向 | 发改委/工信部年度工作要点、政府工作报告行业段落 |
| **Long-term Policy** (长远政策) | 5-10 year outlook | 五年规划、产业2035/2050远景、双碳等国家战略 | 十四五/十五五规划纲要、2035远景目标建议 |

### Five-Tier Policy Support Rating

After gathering policy information from authoritative sources, rate the industry's current policy support level:

---

#### Level 5: Strong National Support (强力扶持)
**国家战略级扶持，政策密集落地**

**Characteristics:**
- 写入五年规划重点发展章节或国家战略（如"新质生产力"、"双碳"、"自主可控"）
- 专项补贴、税收减免、财政直接支持
- 信贷倾斜（银行被指导增加对该行业贷款）
- 市场准入被鼓励（审批简化、牌照加速）
- 政府采购倾斜
- 多部委联合发文支持，配套政策密集

**Typical Industries (examples):**
- 半导体/芯片（国产替代国家战略）
- 新能源（双碳战略）
- 人工智能/算力基础设施（新质生产力）
- 高端装备制造（工业2025/自主可控）

**Buffett lens:** 政策扶持 ≠ 好投资。补贴可能扭曲竞争，造成产能过剩。检查：(1) 扶持是否强化了护城河还是鼓励了无序扩张？(2) 去掉补贴后企业是否仍能盈利？(3) 补贴退坡时间表是什么？

---

#### Level 4: Favorable Support (政策支持)
**明确政策支持，有实质性利好措施**

**Characteristics:**
- 在产业指导目录中列为"鼓励类"
- 有具体支持措施（税收优惠、研发补贴、用地优惠等）
- 监管环境友好，审批效率提升
- 行业标准制定有利于头部企业
- 地方政府出台配套落地政策

**Typical Industries (examples):**
- 医药创新（集采压力存在但创新药获支持）
- 消费升级相关（家电以旧换新、汽车下乡）
- 节能环保（绿色金融支持）
- 数字经济（数据要素政策框架）

**Buffett lens:** 支持方向明确，但需区分"政策红利"和"商业本质"。政策驱动的增长和护城河驱动的增长是两回事。

---

#### Level 3: Neutral (政策中性)
**无特殊支持也无打压，市场决定为主**

**Characteristics:**
- 产业指导目录中属"允许类"
- 无专项补贴也无特殊限制
- 监管框架稳定，无重大政策变化
- 行业主要靠自身竞争力发展
- 政策提及频率低

**Typical Industries (examples):**
- 食品饮料（部分子行业）
- 纺织服饰
- 轻工制造
- 一般零售

**Buffett lens:** 中性政策环境最有利于识别真正的商业竞争力。没有政策扭曲，好的商业模式和差的商业模式都靠自身证明。

---

#### Level 2: Regulated / Restrained (政策约束)
**有明确监管约束或限制性政策**

**Characteristics:**
- 在产业指导目录中列为"限制类"或部分受限
- 产能控制政策（产能置换、审批收紧）
- 环保/安全监管加强，合规成本上升
- 价格管控或利润率限制
- 行业准入门槛提高
- 补贴退坡或取消

**Typical Industries (examples):**
- 房地产（"房住不炒"、三道红线、融资限制）
- 传统煤炭（双碳目标下减量替代）
- 高耗能制造业（能耗双控）
- 教培（"双减"政策后）

**Buffett lens:** 约束政策不一定等于坏投资。产能控制可能利好行业龙头（护城河加宽）。但需判断约束是"暂时的"还是"结构性的"。"双减"是结构性变化——不可逆。

---

#### Level 1: Suppressed / High Risk (政策打压)
**政策明确打压或行业面临生存性政策风险**

**Characteristics:**
- 政策明文限制、禁止或淘汰
- 企业被迫关停、转型或退出
- 全行业融资被切断或极度收紧
- 监管处罚频发且加重
- 政策方向与行业利益根本对立
- 无政策缓和迹象

**Typical Industries (examples):**
- 教培K12学科培训（"双减"后行业根本性重构）
- P2P网贷（已基本清退）
- 虚拟货币挖矿（明令禁止）
- 高污染落后产能（淘汰类产业指导目录）

**Buffett lens:** **自动排除。** 不分析、不投资。无论估值多低，政策打压下的"便宜"是价值陷阱的极致体现。

---

### Policy Support Rating Template (Required Output)

Every industry analysis must include:

```
## Industry Policy Assessment   ← mandatory, cannot skip

### Policy Sources Consulted
- [Source 1: 发文机关 + 文号/日期 + 政策名称]
- [Source 2: ...]
- [Source 3: ...]

### Three-Horizon Policy Summary

**Latest Policy (近3个月):**
[具体政策 + 发布日期 + 核心内容1-2句]

**Recent Policy Trend (近1-2年):**
[政策方向演变 + 执行效果 + 调整信号]

**Long-term Policy Direction (5-10年):**
[五年规划定位 + 国家战略定位 + 远景预期]

### Policy Support Rating: Level [1-5]
[Level name] — [one-sentence justification]

### Policy Impact on Competitive Dynamics
- Does policy strengthen or weaken industry leaders? [Explain]
- Is policy encouraging overcapacity or consolidation? [Explain]
- What happens if policy support is removed/reduced? [Stress test]

### Key Policy Risks
- [Risk 1: specific policy change that could materially impact]
- [Risk 2: ...]
```

### Common Pitfalls in Policy Analysis

1. **Recency bias:** 最新政策不等于最终政策。跟踪政策从"征求意见稿"→"正式稿"→"实施细则"→"执行效果"的全链条。

2. **Confusing policy intent with policy impact:** 政策意图 ≠ 实际效果。2015年供给侧改革意图淘汰钢铁落后产能，实际效果是钢价大涨、全行业受益（包括本该被淘汰的企业）。

3. **Ignoring local implementation variance:** 中央政策在不同省份落地力度差异巨大。需关注目标公司主要经营区域的地方政策。

4. **Policy timing risk:** 政策转向可能突然且剧烈。"双减"从信号到落地不到6个月。房地产行业从鼓励到收紧政策转换快速。

5. **Subsidy dependency trap:** 依赖补贴的行业在补贴退坡时会遭遇戴维斯双杀（盈利下降 + 估值倍数下降）。新能源补贴退坡历史是经典案例。

---

## Cycle Analysis Checklist

Before completing any analysis, verify:

- [ ] Macro cycle position identified (expansion/peak/contraction/trough/recovery)
- [ ] Industry cycle position identified with supporting evidence
- [ ] Company-specific cycle position identified
- [ ] Current earnings assessed as peak/mid-cycle/trough
- [ ] Valuation uses cycle-appropriate earnings (not single-year for cyclicals)
- [ ] Leading indicators monitored for cycle turning signals
- [ ] Cycle-adjusted margin of safety applied
- [ ] Structural vs. cyclical decline distinguished
- [ ] Leverage appropriate for cycle position (stricter for cyclicals)
- [ ] Industry policy support rated (Level 1-5) with authoritative source citations
- [ ] Three policy horizons examined (latest / recent / long-term)
- [ ] Policy impact on competitive dynamics assessed
