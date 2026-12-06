# 🤖 Week 1: AI-Assisted Regional Sales & Operations Analysis (Prompt Engineering)

**Program:** Job Ready Data Analyst Bootcamp — Brave Analytics (Week 1: Prompt Engineering Module)  
**AI Tool Used:** Google Gemini (Multi-Turn & Role-Based Prompting)  
**Skills Practiced:** Role Prompting, Task Decomposition, Data Limitation Discovery, Regional Tiering, Scenario Forecasting  
**Dataset:** Q1 2025 Global Consumer Electronics Performance Summary (6 Regions, $6.30M Revenue, 44,000 Units)

---

## 👋 About This Project (My Learning Context)

As an engineering professional transitioning into Data Analytics, this repository documents my **second Week 1 exercise** from the Brave Analytics Bootcamp.

Rather than pasting a table into an AI tool and asking for a one-shot summary, I treated this assignment as an exercise in **structured, multi-turn prompting**—bringing my own initial observations and engineering problem-solving instincts to each step, while using AI as a sounding board to test my thinking, uncover blind spots, and model Q2 scenario projections.

### Raw Input Dataset (Q1 2025 Performance Table)
<img width="908" height="451" alt="image" src="https://github.com/user-attachments/assets/c579de1c-8129-47dc-a8a4-7292c2a05749" />

---

## 💬 My 6-Step Prompt Engineering Workflow (Actual Prompts Used)

Rather than letting AI drive the analysis on its own, I decomposed the problem into six sequential prompts—stating my own reasoning first and asking AI to structure, challenge, or refine it:

### Step 1 — Plain-English Baseline Exploration (Audience Adaptation)
> *"Based on the sales performance table attached, can you give me an initial analysis—let's say I am not a sales analyst, just a regular person seeing the table. Please show me what obvious information the table is telling. Kindly make it simple and understandable even if I do not have a sales background."*
* **Why I asked this:** Before jumping into formulas or complex theories, I wanted to validate my own initial reading of the table—making sure I didn't miss obvious patterns and checking how clearly those patterns could be explained in plain language without sales jargon.

### Step 2 — Identifying Missing Stakeholder Data (Data Limitations First)
> *"As a sales analyst creating a strategy to boost sales, profitability, and customer satisfaction based on the current data, what other metrics or information should I gather or request from stakeholders that is currently not available in the table before I start creating the strategy? The purpose is to know the exclusions or limitations of the currently available data."*
* **Why I asked this:** Coming from 18 years in engineering, my instinct is never to propose a fix without checking what inputs are missing. I suspected a 6-row summary table couldn't explain *why* margins and satisfaction dropped in certain regions, so I asked AI to help me list the exact operational and financial blind spots (such as COGS, freight/customs costs, lead times, and defect rates) that I would need to verify first.

### Step 3 — Regional Trend Classification (Performing vs. Needs Improvement)
> *"As a sales analyst, please share your observations or insights regarding the sales and trends per region—which regions are performing well and which need improvement? Please make it sound educational and easily understood even by a non-salesperson."*
* **Why I asked this:** Looking at the numbers, I noticed that revenue, profit margin, and customer satisfaction all moved together from top to bottom. I used this prompt to test whether grouping the regions into clear performance tiers made sense and to refine how I articulated the gap between strong engines and lagging markets.

### Step 4 — Hypothesis-Driven Growth Levers (Explicitly Stating Assumptions)
> *"Act as a sales analyst and strategist. Can you propose ways to improve sales with price adjustments, marketing campaigns, or new distribution channels? I know the currently available data is on a macro-level of Q1 2025, so for the meantime let's make explicit working assumptions since root causes are not yet available from stakeholders."*
* **Why I asked this:** Because I don't come from a commercial sales background, I wanted to learn how analysts brainstorm practical levers (pricing, marketing, and logistics/distribution) when root-cause data isn't available yet—while keeping myself honest by explicitly labeling every idea as a working assumption rather than a proven fact.

### Step 5 — Multi-Turn Refinement: 3-Month Regional Action Plan
> *"Act as a sales strategist and analyst. Based on the proposed ways to boost sales trends and growth opportunities, please suggest a concrete 3-month strategy plan per region (grouped into tiers), keeping our working assumptions in mind."*
* **Why I asked this:** In my own thinking, fixing delivery or cost friction in struggling regions has to come *before* spending heavily on promotions. I used this follow-up prompt to organize those ideas into a logical, phased 90-day roadmap so each regional tier had realistic, step-by-step priorities.

### Step 6 — AI-Assisted Q2 2025 Forecast & Visual Summaries
> *"As a sales analyst, please prepare a Sales Forecast for Q2 2025 based on the trends and available data, considering our previous conversation regarding working assumptions, and support the recommendations with structured tables and visual summaries."*
* **Why I asked this:** Once the qualitative action plan was clear, I wanted to see how an analyst translates operational improvements into concrete next-quarter targets—comparing a "business-as-usual" baseline against an improvement scenario—and check how structured tables and summary matrices make those trade-offs easier for decision-makers to grasp.

---

## 📊 1. Key Insights & Supply Chain / Unit-Economics Findings

### Q1 2025 Regional Performance & Implied Unit Price/ Average Selling Price (`ASP`)

| Performance Tier | Region | Total Sales ($1,000s) | Units Sold | Implied Price / Unit (`ASP`) | Profit Margin (%) | CSAT (1–10) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 🥇 **#1 Leader** | **Asia** | $1,800 | 15,000 | **$120.00** | 28% | 8.5 |
| 🥈 **#2 Strong** | **North America** | $1,500 | 10,000 | **$150.00** | 25% | 8.2 |
| 🥉 **#3 Solid** | **Europe** | $1,200 | 8,500 | **$141.18** | 22% | 7.9 |
| 📉 **#4 Moderate** | **South America** | $800 | 5,000 | **$160.00** | 18% | 7.2 |
| 📉 **#5 Low** | **Middle East** | $600 | 3,500 | **$171.43** | 15% | 6.5 |
| ⚠️ **#6 Lowest** | **Africa** | $400 | 2,000 | **$200.00** | 12% | 5.9 |
| **Total / Avg** | **All Regions** | **$6,300** | **44,000** | **$143.18 (Avg)** | **22.6% (Weighted)** | **7.37 (Simple Avg)** |

### Diagnostic Takeaways (Operations & Commercial Lens)
1. **The Unit-Price vs. Margin Paradox (Logistics Friction Signal):**  
   Looking at Average Selling Price (`Sales / Units`) revealed a compelling operational pattern: **Africa ($200.00/unit)** and **Middle East ($171.43/unit)** pay the highest effective price per unit yet yield the lowest profit margins (**12%** and **15%**) and lowest customer satisfaction (**5.9** and **6.5**). Meanwhile, **Asia ($120.00/unit)** sells at the lowest unit price while earning the highest margin (**28%**) and highest CSAT (**8.5**). In consumer electronics, this points strongly toward **high cross-border freight costs, import duties, and long transit lead times** eroding margins in low-volume regions.
2. **Revenue & Volume Concentration:**  
   **71.4% of total Q1 revenue ($4.50M of $6.30M)** and **76.1% of unit volume (33,500 of 44,000 units)** come from the top three markets (Asia, North America, Europe).
3. **CSAT Tracks Profitability Step-for-Step:**  
   Customer satisfaction declines in lockstep with profit margin from Asia (`8.5` CSAT / `28%` margin) down to Africa (`5.9` CSAT / `12%` margin), showing that delivery speed and fulfillment reliability directly support pricing power.

---

## 🎯 2. Three-Tier 90-Day Action Plan (Operations + Commercial)

Rather than applying a one-size-fits-all playbook, regions were grouped into three operational tiers:

| Tier & Regions | Strategic Theme | Month 1 (Foundation) | Month 2 (Channel & Retention) | Month 3 (Growth & Value) | Target KPI |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Scale & Protect**<br>*(Asia, North America)* | Protect SLAs & prevent stockouts while expanding AOV | Align production & inventory buffers with demand forecasts | Launch VIP referral & loyalty rewards leveraging 8.2–8.5 CSAT | Introduce accessory/warranty value bundles | **98%** Order Fulfillment Rate; **+10%** AOV |
| **Tier 2: Optimize & Expand**<br>*(Europe)* | Strengthen B2B distribution & conversion | Audit regional distributor channel efficiency | Sign regional B2B wholesale distributor partnerships | Run targeted cross-sell bundles on mid-tier SKUs | **3** new B2B distributor contracts |
| **Tier 3: Repair & Pivot**<br>*(South America, Middle East, Africa)* | Fix fulfillment bottlenecks *before* scaling ad spend | Onboard local **3PL** fulfillment hubs to cut transit delays & import fees | Introduce localized entry-level tiers & local digital wallets / BNPL | Roll out money-back guarantees & local-language support | **-30%** shipping time; lift CSAT to **7.0+** |

---

## 📈 3. Illustrative Q2 2025 Forecast Scenario

Based on the Q1 2025 baseline (`$6.30M` revenue, `$1.425M` gross profit), the AI-assisted Q2 2025 scenario contrasts an **Organic Baseline (`+7.1%` revenue)** against a **Strategic Target (`+11.1%` revenue, `+16.7%` gross profit)** assuming 3PL fulfillment and bundling initiatives take hold:

| Region | Q1 Actual ($K) | Q1 Margin | Q2 Baseline ($K) | Q2 Target ($K) | Target Growth | Q2 Target Margin | Q2 Target Profit ($K) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Asia** | $1,800 | 28% | $1,980 | **$2,070** | +15.0% | 29% | $600.3 |
| **North America** | $1,500 | 25% | $1,620 | **$1,680** | +12.0% | 26% | $436.8 |
| **Europe** | $1,200 | 22% | $1,272 | **$1,320** | +10.0% | 23% | $303.6 |
| **South America** | $800 | 18% | $840 | **$864** | +8.0% | 19% | $164.2 |
| **Middle East** | $600 | 15% | $624 | **$642** | +7.0% | 16% | $102.7 |
| **Africa** | $400 | 12% | $412 | **$424** | +6.0% | 13% | $55.1 |
| **Total / Weighted** | **$6,300** | **22.6%** | **$6,748** | **$7,000** | **+11.1%** | **23.8%** | **$1,662.7** |

---

## ⚠️ 4. Data Limitations & Stakeholder Verification Checklist

A core takeaway from **Step 2** of my prompt workflow is documenting what the dataset *cannot* tell us before leadership commits budget:

1. **Missing Landed Cost & Tariff Breakdown:** Gross margin (`12%–28%`) does not separate manufacturing COGS from international freight, customs duties, or local warehousing expenses.
2. **Unconfirmed CSAT Root Causes:** Low CSAT in Africa (`5.9`) and Middle East (`6.5`) flags friction, but customer support tickets and delivery-delay logs are required to confirm whether transit times, product defects, or payment barriers are the primary driver.
3. **Single-Quarter Snapshot:** With only Q1 2025 data available, Q2 figures represent **illustrative working scenarios** rather than multi-year seasonal forecasts.

---

## 🎯 Key Takeaways from This Exercise

* **Prompting is an iterative diagnostic skill:** Bringing my own engineering instincts—asking *"what data is missing?"* before asking *"what strategy should we run?"*—prevented generic marketing advice and surfaced critical Third Party Logistics (3PL) and unit-price insights.
* **Human-in-the-loop critical thinking matters:** Explicitly separating working assumptions from verified facts—and documenting single-quarter data limits—keeps AI-assisted analysis grounded and trustworthy for decision-makers.
