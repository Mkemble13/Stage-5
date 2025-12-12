# **Treasury Risk Management Memo**

**To:** CFO, U.S. Tech Services Inc.  
 **From:** MacKenna Kemble — Treasury Analyst  
 **Subject:** FX Hedge Evaluation for €12.5MM Receivable  
 **Date:** December 12, 2025

---

## **Executive Summary**

U.S. Tech Services Inc. expects to receive **€12,500,000 in 12 months**. At current market conditions (spot **1.0850 USD/EUR**), this exposure creates material volatility in USD cash flows and affects revenue recognition, budgeting accuracy, and liquidity forecasting.

I evaluated four hedge strategies using a Stage-3/Stage-4 validated FX hedge model:

1. **Forward Contract**

2. **Money Market (MM) Hedge**

3. **EUR Put Option**

4. **No Hedge / Unhedged Sensitivity**

Based on the results, the **Money Market hedge delivers the highest certain USD outcome ($13.76MM)** with no premium cost, while the **Put option provides downside protection with upside participation**, and the **Forward contract provides budget certainty at $13.64MM**.

My final recommendation is to implement the **Money Market hedge**, supported by quantitative strength, risk profile alignment, and liquidity considerations.

---

## **A. Exposure Summary**

U.S. Tech Services is scheduled to receive a **€12.5MM payment in one year** from a European enterprise client.

### **Risks Identified**

* EUR depreciation reduces the USD value of the receivable.

* A 5% drop in EUR/USD would reduce unhedged USD proceeds by **over $1.35MM**.

* This exposure directly impacts revenue reporting, cash flow planning, and treasury liquidity management.

A hedging strategy is required to ensure predictability and protect budgeted cash flows.

---

## **B. Summary of Hedge Outcomes**

Your Stage 3/4 model produced the following USD outcomes:

### **1\. Forward Hedge**

* **USD Proceeds:** **$13,637,500**

* Eliminates FX uncertainty and requires no upfront cash.

* Locks in value slightly *below* MM hedge.

### **2\. Money Market Hedge**

* **USD Proceeds:** **$13,759,533.90**

* Highest guaranteed cash flow among all strategies.

* Utilizes interest rate differentials (EUR \< USD).

* No premium payment and no FX rate dependency at maturity.

### **3\. Put Option Hedge (Net of Premium)**

* **Base Case (Sₜ \= 1.0910):** $13,425,000

* **Low EUR Scenario (Sₜ \= 1.03075):** $13,062,500

* **High EUR Scenario (Sₜ \= 1.13925):** $14,028,125

**Insight:**  
 The put option **protects downside**, but the **premium cost reduces guaranteed cash flows**, making it less attractive than the Forward or MM hedge from a certainty standpoint.  
 However, it uniquely allows upside if the EUR strengthens.

---

## **C. Sensitivity Interpretation**

### **If EUR depreciates**

* **Unhedged proceeds fall sharply** (down to $12.88MM).

* **Put option** protects value but at reduced certainty due to premium drag.

* **Forward and MM hedges remain stable**, with MM hedge outperforming forward by \~$122K.

### **If EUR appreciates**

* Unhedged strategy delivers the highest upside (but with unacceptable risk).

* **Put option provides upside participation** and can outperform both Forward and MM hedges.

* **Forward/MM hedges do not benefit from appreciation**, but MM hedge still locks in the highest guaranteed base return.

### **Stability Ranking**

1. **Money Market Hedge (Most Stable & Highest Floor)**

2. **Forward Hedge (Stable but lower return)**

3. **Put Option (Stable floor, upside potential)**

4. **Unhedged (High volatility, unacceptable risk)**

---

## **D. Strategic Recommendation**

### **Recommended Strategy: Money Market Hedge**

Based on quantitative analysis and strategic considerations, the **Money Market hedge** is the optimal choice for U.S. Tech Services’ upcoming EUR receivable.

**Justification:**

* Produces the **highest certain USD outcome ($13.76MM)**.

* No option premium or liquidity drain.

* Capitalizes on favorable interest rate differentials (USD \> EUR).

* Fully eliminates FX risk at maturity.

* Meets corporate priorities for cash flow reliability and revenue predictability.

### **Second-Best Option: Forward Hedge**

Suitable if operational simplicity or accounting treatment is prioritized.  
 Locks in **$13.64MM** with no cash outlay.

### **Optional Upside Strategy: EUR Put Option**

Ideal if management prefers **flexibility**, though at lower guaranteed value due to premiums.

---

## **E. Executive-Level Justification**

Treasury management objectives include:

* **Cash flow stability:** MM hedge provides the highest locked-in USD value.

* **Budgeting certainty:** Ensures predictable fiscal-year revenue reporting.

* **Liquidity management:** No upfront premium required; supports working capital planning.

* **Risk governance:** Avoids the volatility of unhedged exposures.

* **Optionality trade-offs:** Put option offers strategic flexibility but is suboptimal given premium drag relative to forward/MM outcomes.

This recommendation aligns with treasury best practices used across multinational corporate finance groups.

---

# **Extra Credit: Areas for Further Study & Improvement**

## **1\. Claude Skills — Automation & Live Data Integration**

A Claude Skill can:

* Pull live EUR/USD spot rates and interest curves

* Rebuild the Stage 4 spreadsheet automatically

* Refresh hedge valuations daily

* Generate automated risk dashboards and alerts

This reduces manual work and improves real-time exposure management.

---

## **2\. OpenAI Codex / Code Interpreter**

Codex could fully automate hedge valuation by:

* Regenerating the Excel model from pseudocode

* Running Monte Carlo simulations across thousands of EUR/USD paths

* Performing stress tests in seconds

* Validating formulas to eliminate human error

This dramatically improves operational control and reduces spreadsheet risk.

---

## **3\. Claude Multi-File Reasoning**

Claude can read and update:

* Excel files

* Markdown spec files

* CSV risk data

This enables a fully versioned workflow where specs → models → memos remain consistent and traceable.

---

## **4\. GitHub Automation & Version Control**

GitHub ensures:

* Every model revision is versioned and auditable

* Errors can be traced and reversed

* Treasury documentation meets internal audit standards

* PR reviews catch formula inconsistencies

* GitHub Actions could automatically validate hedge models nightly

Using GitHub across Stages 2–4 enables consistent, repeatable model generation — a core requirement in modern treasury governance.

---

# **Career Insight**

This project mirrors real workflows used in:

* **Corporate Treasury**: hedge structuring, exposure analysis

* **Investment Banking**: cross-border valuation adjustments

* **FP\&A**: scenario modeling and budget protection

* **Audit**: hedge documentation and effectiveness testing

* **Fintech & AI roles**: automated model generation and governance

By completing this multistage pipeline, you have demonstrated skills directly aligned with treasury analyst, risk analyst, corporate finance, and fintech AI modeling roles.

