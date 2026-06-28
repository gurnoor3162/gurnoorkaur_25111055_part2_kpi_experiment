# KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding campaign to improve user activation and paid conversions. Users were divided into a Control group and a Treatment group to evaluate the effectiveness of the new onboarding experience.

---

## Dataset Description

The dataset contains user-level information including:

- User ID
- Experiment Group (Control/Treatment)
- Region
- Device Type
- Traffic Source
- Plan Type
- Landing Page Visit
- Trial Started
- Onboarding Completed
- Paid Conversion
- Revenue
- Support Tickets
- Refund Requests
- Engagement Score
- Days to Convert

---

## North Star Metric

**Paid Conversion Rate**

This metric measures the percentage of users who successfully convert into paying customers and directly reflects business growth.

---

## KPI Tree Summary

Primary Drivers:
- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate

Supporting Drivers:
- Device Type
- Traffic Source
- Trial Success
- Trial Duration
- Feature Usage
- User Activation

Guardrail Metrics:
- Refund Rate
- Support Ticket Rate
- Engagement Score

---

## Experiment Analysis

The treatment group performed better than the control group.

Key findings:

- Landing Page Visit Rate increased from **63.64%** to **72.59%**
- Trial Start Rate increased from **25.11%** to **29.09%**
- Onboarding Completion Rate increased from **15.58%** to **21.26%**
- Paid Conversion Rate increased from **3.17%** to **6.99%**
- Average Engagement Score improved
- Average Days to Convert decreased

---

## Hypothesis Test Summary

- Null Hypothesis: Treatment does not improve Paid Conversion Rate.
- Alternative Hypothesis: Treatment improves Paid Conversion Rate.
- Test Type: One-tailed Two-Proportion Test
- Significance Level: 0.05
- Decision: Reject Null Hypothesis

The analysis supports that the treatment campaign improves paid conversions.

---

## Guardrail Metrics

The following metrics were monitored:

- Refund Rate
- Support Ticket Rate
- Engagement Score
- Average Days to Convert

Although refund rate and support tickets increased slightly, engagement improved and conversion time decreased.

---

## Final Recommendation

**Launch the new onboarding campaign to all users.**

The treatment group demonstrated higher conversion rates, stronger engagement, and improved onboarding performance while maintaining acceptable guardrail metrics.

---

## Assumptions & Limitations

- Results are based on one experiment period.
- Long-term retention was not measured.
- Additional monitoring is recommended after rollout.

---

## Repository Structure

```
data/
analysis/
outputs/
screenshots/
README.md
```
