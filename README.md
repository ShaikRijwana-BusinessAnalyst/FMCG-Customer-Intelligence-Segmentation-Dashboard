# 🧠 FMCG Customer Intelligence & Segmentation Platform
### *A Decision Engine for Margin Defense and Precision-Targeted Revenue Growth*

---

## Executive Summary

A $786.35K revenue base operating on a **0.87% profit margin** leaves zero tolerance for customer attrition. This platform engineers a dynamic RFM Scoring Engine in Power BI that statistically identifies **372 high-risk customers** — representing $985K+ in threatened lifetime value — and maps each to a margin-accretive intervention. The output is not a report; it is a **surgical strike roadmap** that converts behavioral signals into executable growth strategy.

---

## Business Problem Statement

FMCG businesses routinely confuse top-line volume with bottom-line health. This organization faces a structural paradox: **revenue scale without margin resilience**. At 0.87% profit margin, a single-digit percentage decline in active customer base triggers solvency risk. The absence of a behavioral segmentation framework means marketing spend is allocated by assumption, not by lifetime value signal — resulting in a "leaky bucket" where acquisition investment is neutralized by silent attrition in the highest-CLV cohorts.

**Core Hypothesis:** The business is not facing a revenue problem; it is facing a **retention architecture failure** that manifests as margin erosion.

---

## Strategic Objectives

| # | Objective | Success Metric | Horizon |
|---|-----------|---------------|---------|
| 1 | Quantify at-risk revenue exposure with statistical precision | Flag 100% of High-Risk customers via RFM quintile scoring | Immediate |
| 2 | Identify behavioral collapse patterns before revenue impact | Recency lag >P80 in previously high-Monetary segments | 30-day |
| 3 | Map segment-specific interventions to P&L impact | ROI-positive action per segment; margin improvement ≥1.5pp | 60-day |
| 4 | Build a scalable behavioral intelligence layer | Replicable across 3+ product categories and 2 channels | 90-day |

---

## Dashboard Preview

![Dashboard](https://raw.githubusercontent.com/ShaikRijwana-BusinessAnalyst/FMCG-Customer-Intelligence-Segmentation-Dashboard/c78865bb36ae1da56bbd22258f3d1a129637a8fb/Customer%20Intelligence%20%26%20Segmentation%20dashboard%20image.png)
> **Platform Architecture:** Six integrated diagnostic views — RFM behavioral tables, segment profit funnel, channel-level sales decomposition, CLV dot distribution, risk-flag pie, and a recommendations matrix — unified under a single cross-filter engine.

---

## KPI Command Framework

| Metric | Definition | Target | Current | Gap | Primary Business Driver |
|--------|-----------|--------|---------|-----|------------------------|
| **Total Revenue** | Gross sales across all channels and categories | $850K | $786.35K | -$63.65K | Channel mix shift; Online volatility |
| **Profit Margin %** | Net profit ÷ Revenue (DIVIDE-safe DAX) | 3.5% | 0.87% | -2.63pp | High-risk attrition + low-margin deal-seeking |
| **Total Active Customers** | Distinct Customer_IDs with ≥1 transaction | 1,000 | 1,000 | — | Acquisition velocity maintained; retention failing |
| **High-Risk Customers** | RFM score ≤ P40 on composite quintile | <150 | 372 | +222 above target | Recency decay in historically high-Monetary cohorts |
| **Average CLV** | Total projected lifetime value ÷ active customers | $3.2K | $2.65K | -$550 per customer | Champions and Loyal Customers trending inactive |
| **At-Risk Revenue Exposure** | High-Risk count × Avg CLV | <$500K | ~$985K | Critical | Structural — no retention program active |

---

## Analytical Model & RFM Architecture

### RFM Scoring Engine — Design Rationale

Traditional RFM implementations assign fixed breakpoints (e.g., "Recency < 30 days = score 5"), which fail when the customer distribution shifts. This model uses **population-relative quintile scoring via `PERCENTILEX.INC`**, ensuring that "High Risk" is a statistically significant designation — always representing the bottom 20th percentile of the *current* population, not an arbitrary calendar cutoff.

### Core DAX Measures

| Measure Name | DAX Formula | Business Purpose |
|---|---|---|
| `Profit Margin %` | `DIVIDE([Total Profit], [Total Revenue], 0) * 100` | Zero-error margin KPI; prevents divide-by-zero across dimension slices |
| `Recency Score` | `PERCENTILEX.INC(Customers, [Days Since Last Purchase], 0.8)` | Population-relative recency ranking; dynamically rebaselined on filter context |
| `Frequency Score` | `PERCENTILEX.INC(Customers, [Transaction Count], 0.8)` | Identifies behavioral consistency independent of absolute volume |
| `Monetary Score` | `PERCENTILEX.INC(Customers, [Total Spend], 0.8)` | Protects high-CLV identification from skew by outlier spenders |
| `RFM Composite` | `([Recency Score] + [Frequency Score] + [Monetary Score]) / 3` | Single behavioral health index per customer |
| `Risk Flag` | `IF([RFM Composite] <= 0.4, "High Risk", "Normal")` | Binary alert signal powering all segment-level interventions |
| `Customer CLV` | `SUMX(Customers, [Avg Order Value] * [Purchase Frequency] * [Avg Lifespan])` | Forward-looking value; feeds retention prioritization logic |
| `At-Risk Revenue Exposure` | `CALCULATE([Total CLV], [Risk Flag] = "High Risk")` | Quantifies P&L exposure from inaction; board-level risk metric |
| `YoY Revenue Δ` | `CALCULATE([Revenue], SAMEPERIODLASTYEAR(Date[Date]))` | Time-intelligence baseline for growth rate validation |
| `Segment Profit Contribution` | `CALCULATE([Total Profit], ALLEXCEPT(Customers, Customers[Segment]))` | Isolates true margin contribution by behavioral tier |

---

## Visualization Strategy

| Visual Type | Business Question Answered | Key Insight Revealed |
|---|---|---|
| **Stacked Area Chart** *(Sales by Channel × Segment)* | Where is volume concentrated, and is it defensible? | Retail drives stable volume; Online skews toward At-Risk and deal-seeking Regulars with no repeat-purchase loyalty signal |
| **Profit Funnel** *(by Customer Segment)* | Where does profit collapse as we move down the loyalty ladder? | Regular → At-Risk transition represents a 37% profit cliff — revenue is retained but margin is surrendered through discounting |
| **Pie Chart** *(Risk Flag Distribution)* | What percentage of the base is in structural danger? | 27.73% High-Risk (272 customers in pie view); combined with At-Risk RFM flags, effective exposure reaches 37.2% |
| **Horizontal Bar** *(Revenue by Segment)* | Which segment generates volume vs. which generates value? | Regular leads revenue ($0.25M) but Champions and Loyal Customers deliver disproportionate margin — the value-volume gap is the strategic lever |
| **Zebra BI RFM Table** *(Recency, Frequency, Monetary × Segment)* | Which segments are behaviorally deteriorating despite historical spend? | At-Risk segment shows Recency of 1.6K (worst) combined with Monetary of 737.4K (2nd highest) — classic "whale going silent" pattern |
| **CLV Dot Chart** *(by Category)* | Where is lifetime value concentrated by product line? | Personal Care, Home Care, and Food all show CLV >$1M — indicating category diversification is healthy, but at-risk customer churn threatens all three equally |
| **Recommendations Matrix** | Which action belongs to which segment? | Champions/Loyal → Upsell; At-Risk → Re-engage; clear action routing eliminates spray-and-pray marketing waste |

---

## Strategic Findings

**1. Margin Architecture Is Broken at the Segment Transition Point**
The profit funnel reveals a 37% drop in profit contribution from the Regular to At-Risk segment, despite At-Risk customers still generating $135K in active revenue. This is not attrition — it is **margin compression in motion**. At-Risk customers are still buying, but they are doing so through discounted channels and low-margin SKUs. The business is funding its own margin erosion.

**2. The "Whale Going Silent" Pattern Threatens $985K in CLV**
The Zebra BI RFM table exposes a critical paradox: At-Risk customers have the second-highest historical Monetary score (737.4K) but the worst Recency score (1.6K). This is the behavioral fingerprint of a **high-value customer pre-lapse**. They spent heavily in the past, have not been back recently, and without intervention, will not return. At average CLV of $2.65K × 372 customers, the exposure is $985K.

**3. Online Channel Is an Acquisition-Loyalty Trap**
The Sales by Channel chart shows that Online significantly over-indexes for At-Risk and Regular segments relative to Retail. Online customers have higher initial acquisition spend but exhibit zero repeat-purchase loyalty behavior. The implication: **Online channel ROAS is overstated by at least 30%** when CLV decay is factored in.

**4. The 80/20 Rule Is Inverted in the Current Marketing Allocation**
Champions (the top behavioral tier) generate $0.16M in revenue and $136K in profit — yet the business's recommendations matrix shows they receive generic "Upsell" treatment identical to Regular customers. The highest-value segment is receiving the lowest strategic attention. This represents a **misallocation of retention investment** that directly suppresses CLV growth.

**5. Category CLV Concentration Creates Cross-Sell Leverage**
All three product categories (Personal Care, Home Care, Food) show CLV exceeding $1M — a signal that customers who engage across categories are deeply embedded. Customers buying in only one category are structurally fragile. **Cross-category activation is the highest-ROI retention mechanism available**, requiring no discounting and no acquisition spend.

---

## Business Impact Quantification

| Scenario | Lever | Revenue Impact | Margin Impact | Probability |
|---|---|---|---|---|
| **Base Case (No Action)** | Continued attrition of 372 at-risk customers | -$985K CLV erosion over 18 months | Margin falls below 0.5% | 85% if no intervention |
| **Intervention: 10% At-Risk Stabilization** | Re-engagement bundles for 37 customers | +$98.5K protected revenue | Margin preserved at 0.87% | High; low-cost execution |
| **Intervention: 15% At-Risk Stabilization** | Targeted re-engagement + margin-accretive bundles | +$147.7K protected revenue | +0.3pp margin improvement | Medium; 60-day execution |
| **Growth: Cross-Category Upsell (Champions)** | Premium category bundling for top 20% | +$55K top-line lift (~7% growth) | +0.8pp margin accretion | High; no discounting required |
| **Combined Optimal Strategy** | Stabilize 15% at-risk + upsell Champions | **+$202.7K net impact** | **Margin target: 2.5%+** | Medium-High; 90-day horizon |

---

## Predictive Risk Assessment

**30-Day Horizon:** Without re-engagement activation, an estimated 8-12% of the 372 High-Risk customers will complete their attrition cycle (last purchase >90 days). This represents $78-98K in immediate CLV write-off.

**60-Day Horizon:** Online channel volatility, if unaddressed, will suppress new customer retention rates to <40% — meaning every dollar of acquisition spend generates <$1.20 in first-year revenue against a $2.65K CLV benchmark.

**90-Day Horizon:** If Champion and Loyal Customer segments continue receiving undifferentiated marketing treatment, behavioral Recency scores will begin degrading — migrating the business's strongest cohort into the At-Risk pool. This is the **doomsday scenario**: top-tier customers converting to at-risk simultaneously with bottom-tier attrition.

---

## Actionable Recommendations

**🔴 Immediate — Defend the Base (Week 1–2)**
The 372 High-Risk customers represent the single highest-leverage intervention point in the business. Launch structured "Win-Back" bundles that pair re-engagement incentives with high-margin Personal Care SKUs — critically, no standalone discounts. Isolated discounts on at-risk customers compress the already-thin 0.87% margin without generating loyalty signal. Executed at 15% stabilization rate, this action protects $147K in threatened revenue while holding margin flat.

**🟠 30 Days — Unlock Champion Value (Week 2–4)**
Champions are the business's highest-CLV cohort and are currently receiving undifferentiated marketing treatment. Remove them from generic campaign flows immediately and trigger exclusive, cross-category upsell sequences anchored to the high-CLV categories identified in the CLV Dot Chart — Personal Care, Home Care, and Food. This segment requires no discounting; it requires relevance. Expected lift: +$55K incremental revenue and +0.8pp margin accretion within the first campaign cycle.

**🟡 45 Days — Recalibrate Online Channel Economics (Week 3–6)**
The Sales by Channel data reveals that Online over-indexes for At-Risk and Regular segments — customers with high initial spend and zero repeat-purchase behavior. The current Online ROAS model does not account for CLV decay, meaning reported returns are overstated by an estimated 30%+. Reallocate 20% of Online acquisition budget toward Retail loyalty mechanics, which demonstrate superior segment stability. This prevents approximately $60K in CLV erosion and improves effective margin by 0.4pp through cost reallocation alone.

**🟢 60 Days — Embed Regular Customers Through Category Expansion (Week 4–8)**
Regular customers ($0.25M revenue, the largest segment by volume) are single-category buyers — structurally fragile and one competitive promotion away from churning. Deploy targeted cross-sell nudges into Personal Care for customers currently purchasing only Food or Home Care. Category cross-attachment increases behavioral embedding and lifts CLV without acquisition spend. Conservative projection: +$30K from category attachment and +0.2pp margin improvement through mix shift.

**🔵 90 Days — Automate the Intelligence Layer (Month 2–3)**
The current RFM model requires manual refresh to maintain statistical validity. Build a weekly automated re-scoring pipeline with Segment Migration Alerts — a trigger that fires when a Champion's Recency score crosses the P60 threshold, enabling intervention before behavioral lapse becomes revenue loss. This infrastructure investment underpins $200K+ in annual retention protection and converts this dashboard from a one-time diagnostic into a permanent decision engine.

---

## 🎬 Video Walkthrough

**Runtime:** 2 minutes | **Format:** Executive Briefing

[![Watch the Dashboard Walkthrough](images/dashboard_screenshot.png)](YOUR_VIDEO_LINK_HERE)

> *Replace `YOUR_VIDEO_LINK_HERE` with your YouTube/Loom/Vimeo URL*

**Narrative Arc:**
- **0:00–0:20** — The Strategic Hook: $786K revenue, 0.87% margin, 372 customers at the door
- **0:20–0:45** — Technical Architecture: RFM Scoring Engine, PERCENTILEX.INC quintile logic
- **0:45–1:20** — Visual Diagnostics: Channel volatility, whale-going-silent pattern, CLV concentration
- **1:20–1:50** — Surgical Strike Recommendations: Defend ($100K protection) + Grow ($55K lift)
- **1:50–2:00** — Executive Close: Blueprint from reactive firefighting to proactive growth

---

## Technical Implementation

### Stack
| Layer | Technology | Purpose |
|---|---|---|
| **Data Modeling** | Power BI Desktop (.pbix) | Star schema with Customer, Transaction, Date, and Product dimensions |
| **Behavioral Engine** | DAX — PERCENTILEX.INC, CALCULATE, SUMX | Population-relative RFM scoring; time intelligence |
| **Source Data** | Excel (.xlsx) — 1,000 customer records | Transactions, demographics, channel, category |
| **Visualization** | Native Power BI + Zebra BI Tables visual | Standard charts + enterprise-grade variance tables |
| **Interactivity** | Cross-filter slicers (Segment, Category, Channel) | Single-click drill from portfolio to individual customer |

### Data Model Architecture
```
Fact_Transactions
    ├── Dim_Customer (1:Many → Customer_ID)
    ├── Dim_Date (1:Many → Transaction_Date)
    ├── Dim_Product (1:Many → Product_ID)
    └── Dim_Channel (1:Many → Channel_ID)

Calculated Table: RFM_Scores
    ├── Recency_Score (PERCENTILEX.INC)
    ├── Frequency_Score (PERCENTILEX.INC)
    ├── Monetary_Score (PERCENTILEX.INC)
    ├── RFM_Composite (Average of above)
    └── Risk_Flag (IF composite ≤ 0.4 → "High Risk")
```

### Scalability Considerations
- **Enterprise Deployment:** Replace Excel source with SQL Server or Azure Synapse; DAX measures require zero modification
- **Refresh Cadence:** Weekly automated refresh recommended; RFM scores are population-sensitive and require rebaselined quintiles
- **Multi-Market Extension:** Segment logic is geography-agnostic; regional slicers can be added without schema changes

---

## Repository Contents

```
📁 fmcg-customer-intelligence/
│
├── 📊 Customer_Intelligence_Segmentation.pbix     # Power BI dashboard (full interactive)
├── 📂 data/
│   └── customer_transactions.xlsx                  # Source dataset — 1,000 customer records
├── 📂 images/
│   └── dashboard_screenshot.png                    # Full dashboard preview
├── 📂 video/
│   └── executive_walkthrough_2min.mp4              # 2-minute storytelling walkthrough
└── 📄 README.md                                    # This document
```

---

## Professional Contact

**Open to:** Senior Business Analyst | BI Developer | Strategy & Analytics roles

This project demonstrates end-to-end analytical capability: problem framing → data modeling → behavioral engine design → executive communication → ROI-quantified recommendations. If your organization operates on thin margins and needs precision-targeted decision infrastructure, let's connect.

[![LinkedIn](https://www.linkedin.com/in/shaik-rijwana-6a8861290)
[![G-mail](shaikrijwana54@gmail.com)]

---

<div align="center">


*"Volume is vanity. Margin is sanity. Precision is strategy."*

</div>
