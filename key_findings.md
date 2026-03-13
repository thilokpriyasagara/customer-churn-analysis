# 📋 Key Findings — Customer Churn Analysis

## Executive Summary

Analysis of 440,833 customer records reveals a **46.51% churn rate**, representing significant revenue risk of approximately **$31.8M** (churned customers' total spend). Immediate retention intervention is recommended for Monthly contract holders and the 35–44 age segment.

---

## 📊 Finding 1: Contract Length is the Strongest Churn Driver

| Contract Type | Churned | Active | Churn Rate |
|---------------|---------|--------|------------|
| Monthly | High | Low | ~65%+ |
| Quarterly | Medium | Medium | ~50% |
| Annual | Low | High | ~30% |

**Action:** Offer incentives to migrate Monthly customers to Annual contracts (e.g., 2 months free).

---

## 👥 Finding 2: Age Group 35–44 Has Highest Churn Volume

- This group represents the largest customer segment overall
- Both churned and active numbers are high, but churn proportion is notable
- Age groups 55–64 show lower absolute churn but similar rates

**Action:** Design loyalty programs specifically targeting the 35–44 demographic.

---

## 📦 Finding 3: Subscription Type Does Not Differentiate Churn

- Standard, Premium, and Basic plans show very similar churn rates
- Churn is **not** driven by plan value perception
- Suggests the issue is **service experience**, not pricing

**Action:** Investigate support quality, onboarding experience, and product engagement rather than pricing strategy.

---

## ⏱️ Finding 4: Churn Persists Across All Tenure Levels

- The Churn by Tenure line chart shows no significant decline over time
- Customers do not "settle in" — they churn at consistent rates even after 40–60 months
- This is a systemic issue, not an onboarding-only problem

**Action:** Implement continuous engagement programs, not just onboarding flows.

---

## 🎯 Finding 5: Gender Has Minimal Impact on Churn

- Male and Female customers show similar churn patterns across all visuals
- Gender-based segmentation alone is not a useful targeting strategy

**Action:** Focus retention resources on behavioral signals (support calls, payment delays) rather than demographic ones.

---

## 💰 Revenue Impact Summary

| Metric | Value |
|--------|-------|
| Total Revenue | $68.54M |
| Churned Customer Revenue | ~$31.8M (est.) |
| Active Customer Revenue | ~$36.7M (est.) |
| ARPU | $650.14 |
| Revenue at Risk (if churn continues) | $31.8M+ annually |

---

## 🔮 Recommended Next Steps

1. **Immediate:** Target Monthly contract customers with upgrade offers
2. **Short-term:** Build a Churn Risk Score using Support Calls + Payment Delay + Last Interaction
3. **Medium-term:** Launch age-segment-specific retention campaigns for 35–44 group
4. **Long-term:** Build a predictive ML model to flag at-risk customers proactively

---

*Analysis conducted using Power BI | Dataset: 440,833 records*
