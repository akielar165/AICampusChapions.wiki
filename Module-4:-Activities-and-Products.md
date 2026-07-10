Module 4 : Critical Thinking About AI

# Task 1: Structured Case Study Analysis — Two Landmark Bias Cases
Purpose: Apply a systematic analytical framework to two landmark cases of AI bias, tracing each bias to its root causes and evaluating the adequacy of remediation efforts. This develops the diagnostic vocabulary needed to advise institutions on AI risk.

Case Analysis — Gender Shades (Buolamwini & Gebru, 2018) 
Case Analysis Forms:
 
**Section 1 — Bias Identified and How Measured (with magnitude)**
Bias identified: Commercial gender-classification systems (Microsoft, IBM, Face++) showed substantially higher error rates for darker-skinned individuals and for women, with the gap compounding sharply at the intersection of both.
How measured: The authors built a new benchmark — the Pilot Parliaments Benchmark (PPB) — of 1,270 images, roughly balanced by gender and by Fitzpatrick skin type, drawn from parliamentarians of three African nations and three Nordic nations selected for high female political representation. They ran all three commercial classifiers against PPB and disaggregated error rates into four intersectional subgroups (darker female, darker male, lighter female, lighter male), rather than reporting a single aggregate accuracy figure.

**Magnitude:** Aggregate accuracy across the three systems ranged from 87.9% to 93.7% — numbers that look like solid, deployable performance. Subgroup error rates told a very different story: from 0.0% (Microsoft, lighter-skinned males, best-performing group) up to 34.7% (IBM, darker-skinned females, worst-performing group) — a 34.4 percentage-point gap for IBM specifically, the largest of the three systems. Across all three systems, error rates for women were 8.1–20.6 percentage points higher than for men, and error rates for darker skin were 11.8–19.2 percentage points higher than for lighter skin. Darker-skinned females made up roughly 21.3% of the benchmark but accounted for 61–72.4% of total classification errors across the three systems.
 
Section 2 — Who Was Harmed and Through What Institutional Mechanism
Who was harmed: Darker-skinned women most severely; darker-skinned men and lighter-skinned women secondarily. The harm accrues to anyone subject to these or structurally similar systems in deployment — the paper's introduction explicitly motivates the audit by citing law enforcement/surveillance facial recognition, hiring and HR screening tools, and health-diagnostic applications as the real-world contexts where this kind of error has consequence.

Institutional mechanism: Biased classification components get embedded inside larger decision pipelines — identity verification, candidate screening, diagnostic support — where the underlying accuracy disparity becomes an unreviewable input to a consequential decision (a denied match, a screened-out application, a flagged individual). The critical second mechanism is opacity: none of the three companies disclosed training data composition or subgroup-level performance prior to this audit. That opacity is itself institutional — without an independent, adversarial audit like this one, neither the people harmed nor outside regulators had any visibility into differential performance affecting them. The harm was structurally invisible until someone went looking for it.

Section 3 — Root Cause Classification

