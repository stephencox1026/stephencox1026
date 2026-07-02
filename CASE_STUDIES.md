# Professional Case Studies — Stephen Cox

Short, sanitized write-ups of applied-AI and analytics work I led at TaxAct. Per data-privacy/tax regulations I don't share underlying data or source code; these describe the problem, approach, and outcome at a level appropriate for a portfolio. My public GitHub repos demonstrate the same technical patterns on public/synthetic data.

---

## 1. Natural-language data access with Snowflake Cortex AI
**Situation.** Business teams depended on analysts for routine data questions, creating a reporting bottleneck.
**Task.** Let non-technical stakeholders answer their own questions safely, without writing SQL.
**Action.** Designed Snowflake **semantic views/models** and wired them to **Cortex AI** so users could query governed data in plain English; established the patterns for which datasets to expose and how.
**Result.** Non-technical teams self-served common questions in plain language, reducing routine ad-hoc requests to the analytics team.
**Transfers to:** any org wanting a governed "chat with your data" layer or internal analytics copilots.

## 2. Customer churn / attrition prediction
**Situation.** Retention decisions were reactive and dashboard-driven.
**Task.** Move from descriptive reporting to prediction so the business could intervene earlier.
**Action.** Built and validated **ML churn/attrition models** (Python, SQL) on integrated multi-source data; fed scores into business workflows.
**Result.** Contributed to an approximately **5% reduction in customer attrition**.
**Transfers to:** churn, propensity, lead scoring, and any "predict-then-act" retention or growth problem.

## 3. AI-powered marketing campaign targeting (Salesforce Marketing Cloud)
**Situation.** Campaign targeting relied on manual segmentation and lagging reporting.
**Task.** Sharpen targeting to lift acquisition and engagement.
**Action.** Built an **AI-powered SFMC CRM analysis tool** that surfaced higher-value segments and campaign insights.
**Result.** Sharper targeting driving higher **customer acquisition, engagement, and revenue**.
**Transfers to:** marketing analytics, personalization, and revenue-focused segmentation.

## 4. Executive analytics driving revenue
**Situation.** Leadership needed trustworthy, decision-ready KPIs across the business.
**Task.** Build the analytics backbone that informs growth decisions.
**Action.** Designed the **C-suite KPI and dashboard suite** and the data models/pipelines feeding both BI and ML.
**Result.** Contributed to a **15% revenue increase over three years**.
**Transfers to:** executive reporting, KPI strategy, and analytics that drive P&L decisions.

---

*Public code demonstrating these patterns: [github.com/stephencox1026](https://github.com/stephencox1026) · Portfolio: [stephencox1026.github.io](https://stephencox1026.github.io)*
