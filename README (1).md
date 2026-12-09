# Beep (Pehla Kadam) Founder's Office Task — Funnel Analysis & Experiment

## Overview
This repository/package documents the analysis and deliverables prepared for the **Beep Founder's Office** task round (`funnel_oct_2026.csv`), covering:
- Identification of the single biggest growth/revenue lever from 30 days of October 2026 funnel data (`2026-10-01` to `2026-10-30`).
- Weekly rupee (`₹/week`) impact sizing with transparent assumptions and sensitivity scenarios.
- Design of a 7-day experiment with primary metric, guardrail, and kill rule.
- Candid assessment of data integrity, red herrings, and analytical blind spots.

> **Submission Reminder:** Deadline is **Thursday, December 10, 2026, at 11:59 PM IST** via the Youform submission portal (`https://app.youform.com/forms/zp9defmm?track=fo`), for a full-time, in-person role in **Baner, Pune**. Ensure all linked resources/docs are set to public view access (`Anyone with the link can view`) and include AI prompts used in the submission form.

---

## Dataset Summary (`funnel_oct_2026.csv`)
- **Dimensions:** `3,240` rows × `10` columns across `30` days (`2026-10-01` to `2026-10-30`), with `0` missing values.
- **Granularity & Dimensions:** Daily records segmented by `date`, `course` (6 courses), `price_inr` (`1499` for `Data Analytics Pro`; `249` for `Excel for Jobs`, `Spoken English Pro`, `Digital Marketing Basics`, `Interview Ready`, and `Tally & GST`), `device` (`Android`, `iOS`, `Desktop`), and `state` (`Maharashtra`, `Uttar Pradesh`, `Bihar`, `Madhya Pradesh`, `Rajasthan`, `Karnataka`).
- **Overall 30-Day Totals:**
  - `landing_visits`: `99,573`
  - `checkout_starts`: `7,330` (`7.36%` of landing visits)
  - `payments_attempted`: `5,849` (`79.80%` of checkout starts)
  - `payments_successful`: `3,509` (`59.99%` of payment attempts; `3.52%` end-to-end)
  - `revenue_inr`: `₹1,206,241` (`₹281,456.23/week` baseline using `revenue_inr × 7 / 30`)

---

## Single Biggest Lever
**Raise `landing_visits -> checkout_starts` on `course = Data Analytics Pro` (`price_inr = 1499`), prioritizing `device = Android` traffic.**

- **High Traffic & Revenue Share:** `Data Analytics Pro` accounts for `23,974` landing visits (`24.1%` of total traffic; `~5,593.93` visits/week) and `₹398,734` in 30-day revenue (`33.1%` of total revenue).
- **Severe Top-of-Funnel Drop-Off:** Its `landing_visits -> checkout_starts` rate is only **`2.19%`** (`524` / `23,974`), roughly one-fourth of the **`9.00%`** combined rate across the five `₹249` courses.
- **Healthy Checkout-to-Paid Conversion:** Once users reach checkout on `Data Analytics Pro`, **`50.76%`** complete a paid order (`266` / `524`), generating `₹760.94` in expected revenue per checkout start.

---

## Weekly Rupee (`₹/week`) Impact Sizing

### Formula
$$\text{Incremental Weekly Revenue (₹/wk)} = \text{Weekly Landing Visits} \times (r_{\text{target}} - r_{\text{current}}) \times \left(\frac{\text{payments\_successful}}{\text{checkout\_starts}}\right) \times \text{price\_inr}$$

Where:
- $\text{Weekly Landing Visits} = 23,974 \times \frac{7}{30} \approx 5,593.93$
- $r_{\text{current}} = \frac{524}{23,974} \approx 2.19\%$
- $\frac{\text{payments\_successful}}{\text{checkout\_starts}} = \frac{266}{524} \approx 50.76\%$
- $\text{price\_inr} = ₹1,499$

### Scenarios
| Scenario | Target `L -> C` Rate | Added Checkouts / Wk | Added Paid Orders / Wk | Incremental Revenue / Wk |
| --- | ---: | ---: | ---: | ---: |
| Conservative (4.00% L->C) | 4.00% | +101.5 | +51.5 | **+₹77,229/wk** |
| Base / Expected (5.00% L->C) | 5.00% | +157.4 | +79.9 | **+₹119,795/wk** |
| Upside (7.00% L->C) | 7.00% | +269.3 | +136.7 | **+₹204,928/wk** |

---

## 7-Day Experiment Plan
- **What Changes:** Run a 50/50 split test on `Data Analytics Pro` landing traffic (prioritizing mobile/`device = Android` layouts) testing a job-outcome and syllabus-first landing page (role outcomes, sample analytics project preview, transparent `₹1,499` value, and an above-the-fold checkout CTA).
- **Primary Metric:** `Data Analytics Pro` landing-to-checkout conversion rate (`checkout_starts / landing_visits`).
- **Guardrail Metric:** `revenue_inr / landing_visits` (ensuring checkout gains do not dilute downstream payment completion or order quality).
- **Kill Rule:** Terminate the variant at **Day 7** (or once each arm reaches `≥ 2,500` landing visits) if `checkout_starts / landing_visits` is below control or stays under **`3.20%`** without improving `revenue_inr / landing_visits`.

---

## Secondary Finding, Sanity Checks & Data Limitations
- **Secondary Issue (`device = Android` Payment Success):** Across all courses, `payments_successful / payments_attempted` on `Android` is **`55.83%`** (`2,467` / `4,419`) compared to **`72.25%`** on `Desktop` and **`73.81%`** on `iOS`, warranting a follow-up mobile UPI/checkout payment audit.
- **Sanity Checks & Red Herrings:** All `3,240` rows pass monotonic funnel checks (`landing_visits >= checkout_starts >= payments_attempted >= payments_successful`) and exact revenue arithmetic (`revenue_inr = payments_successful × price_inr` with zero mismatches). Avoid over-interpreting minor state-level variance or assuming a `₹249` course's `9.00%` checkout rate transfers automatically to a `₹1,499` course.
- **What Could Not Be Determined from the CSV:** The dataset lacks user/session IDs, UTM/traffic-source tags, payment gateway error codes, and raw event timestamps—so exact payment failure reasons, multi-touch attribution, and live statistical confidence require instrumenting event and gateway logs during the test.

---

## Submission Checklist & Short Answers
- **Short Answer Summary:** Raising `landing_visits -> checkout_starts` on `Data Analytics Pro` (`price_inr = 1499`, `23,974` visits, `2.19%` conversion vs. `9.00%` on `₹249` courses, `50.76%` checkout-to-paid) yields `+₹77,229` / `+₹1,19,795` / `+₹2,04,928` per week at `4.00%` / `5.00%` / `7.00%` conversion via a 7-day `Android`-prioritized landing test governed by a `3.20%` / revenue-per-visit kill rule; `Android` payment success (`55.83%` vs. `72.25%` `Desktop` and `73.81%` `iOS`) is a secondary priority, while missing user IDs, UTMs, and gateway error codes in `funnel_oct_2026.csv` limit root-cause attribution.
- **Form Fields to Complete:** Short answers, public link to memo/answer sheet, prompts used, availability to join, commute plan to **Baner, Pune**, 12-month goal, and expected CTC.
