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
| Category                    | Applicable? | One-sentence evidence                                                                                                                                                                                                                                                 |
| --------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Historical bias             | Partial     | Not directly measured by the study, but implied—existing societal patterns of who is represented in public, professional, and online imagery predate and shape whatever data these systems were trained on.                                                           |
| Representation bias         | ✓ Yes       | The two existing benchmarks the authors examined (IJB-A, Audience) were 79.6% and 86.2% lighter-skinned respectively, strongly suggesting the commercial systems' training data carried a comparable skew.                                                            |
| Measurement bias            | ✓ Yes       | Binary gender labels and the Fitzpatrick scale itself (originally built for UV-sensitivity dosing, with less validated resolution at its darker end) are imperfect proxy instruments for the constructs the study—and the classifiers—are actually trying to capture. |
| Aggregation bias            | ✓ Yes       | The core finding of the paper: a single reported accuracy figure (87.9–93.7%) treated performance as uniform across a population where it was not, masking a subgroup-specific failure rate up to 35%.                                                                |
| Evaluation / benchmark bias | ✓ Yes       | Existing academic benchmarks used to validate these systems' accuracy never adequately tested performance on darker-skinned subgroups in the first place, so "high accuracy" claims were never actually verified for that population.                                 |
| Deployment bias             | Partial     | The paper motivates the study by naming deployment contexts (policing, hiring, healthcare) where this disparity would cause real harm, but does not itself audit a live deployed system in those settings—the risk is argued, not directly measured.                  |


**Section 4 — Remediation Proposed/Implemented — Was It Sufficient?**
Proposed by the authors: Mandatory intersectional, disaggregated subgroup performance reporting as a professional and regulatory norm for any commercial system making demographic classifications — analogous to disclosure requirements in other regulated domains — rather than relying on companies to voluntarily test and report this themselves.


What was actually implemented: A formal follow-up audit (Raji & Buolamwini, 2019, "Actionable Auditing") re-tested all three companies roughly seven months later and found real improvement — 17–30% relative error reduction on the worst-performing subgroup (darker-skinned females), with both IBM and Microsoft explicitly referencing the original findings in their product update documentation. Longer-term: IBM exited the general-purpose facial recognition business entirely by 2020, citing concerns about mass surveillance and racial profiling.

Was it sufficient? No — partial and narrowly bounded, for three specific reasons:
1.	The disparity narrowed but did not close. Darker-skinned females remained the worst-performing subgroup relative to others on all three platforms even after remediation — the gap shrank, the ranking pattern didn't change.

2.	Remediation was confined almost entirely to the companies that were publicly named. The same 2019 follow-up tested companies not included in the original audit (Amazon, Kairos) and found comparable or worse disparities with no evidence of correction — meaning the fix was a response to reputational and public pressure on specific named actors, not evidence of an industry-wide structural correction.

3.	The authors' actual proposed remedy — mandatory, standardized disaggregated reporting as a norm — was never adopted industry-wide. What occurred instead was ad hoc, voluntary, audit-triggered correction by a subset of companies. Amazon's initial public response was to contest the methodology rather than remediate, and correction there only followed sustained additional external pressure (including a 2018 ACLU test of its Recognition system).

_The net picture: real, measurable technical improvement occurred, but it was contingent on adversarial public exposure rather than institutionalized accountability — which is itself evidence for, rather than against, the paper's underlying argument that voluntary self-regulation is insufficient without independent, sustained external audit._

**Case 2: Obermeyer et al. (2019) — racial bias in healthcare cost-prediction algorithms. Science, 366, 447–453.**

Case Analysis Form:
Based on the provided source, here are the answers to your questions regarding the racial bias identified in a commercial health risk-prediction algorithm:

Section 1: Bias identified and how measured (include specific magnitude):
•	Bias Identified: The researchers identified a significant racial bias in a widely used health risk-prediction algorithm. At any given risk score, Black patients were considerably sicker than White patients, yet they were less likely identified for specialized care than white patients. While the tool is designed to identify high-risk individuals for specialized care, it relies on historical healthcare costs as a proxy for illness rather than actual medical indicators. Because systemic barriers and unequal access lead to lower spending on Black patients, the algorithm incorrectly assumes they are healthier than White patients with identical chronic conditions. The algorithm effectively underestimated the health needs of Black patients because it was designed to predict health care costs rather than actual illness.
•	How Measured: Researchers assessed the algorithm’s calibration by comparing its risk scores to patients' realized health outcomes. Health was measured using "comorbidity scores" (the total number of active chronic conditions) and biomarkers that index the severity of chronic illnesses, such as blood sugar (HbA1c) for diabetes and blood pressure for hypertension.

•	Specific Magnitude: 
o	At the 97th percentile threshold—where patients are automatically identified for extra care—Black patients had 26.3% more chronic illnesses than White patients (4.8 vs. 3.8 conditions).
o	Remedying this disparity would increase the proportion of Black patients receiving extra help from 17.7% to 46.5%.
o	Biomarker gaps were also large: at equivalent risk scores, Black patients had higher systolic blood pressure (5.7 mmHg difference) and higher HbA1c (0.6% difference), which are associated with significantly higher all-cause mortality.

Section 2 — Who was harmed and through what institutional mechanism:
•	Who was harmed: Black patients with complex health needs were systematically denied access to additional care resources.
•	Institutional Mechanism: The harm occurred through a nationwide commercial algorithm used by large health systems to target patients for "high-risk care management" programs. These programs are designed to help patients with complex needs through dedicated nurses and extra primary care slots. Because the algorithm gave Black patients lower risk scores than White patients with similar health needs, sicker Black patients were less likely to be referred to these life-improving interventions.

Section 3 — Root cause classification:
1.	Problem Formulation / Label Choice Bias: The algorithm was trained to predict total medical expenditures (costs) as a proxy for health needs, but for the same level of illness, Black patients generate lower costs than White patients.
2.	Structural/Systemic Inequality: Systemic factors—such as barriers to access (transportation, childcare), lower trust in the medical system due to historical abuses, and physician perceptions—lead to lower medical spending on Black patients even when they have the same clinical needs.
3.	Sample Bias: The source does not attribute the bias to a non-representative sample; rather, it emphasizes that the bias arose from the standard industry practice of using cost as the primary outcome variable.

Section 4 — Remediation proposed/implemented — and was it sufficient? Why or why not?
•	Remediation: The researchers collaborated with the algorithm's manufacturer to change the "label" the algorithm was trained to predict. Instead of predicting cost alone, they created an index variable that combined health predictions with cost predictions.
•	Was it sufficient? It was highly effective in the short term, but the researchers view it as an ongoing process.
•	Why or why not? 
o	Success: This label change reduced the racial bias by 84%, significantly lowering the number of excess chronic conditions in Black patients relative to their risk scores.
o	Ongoing Challenge: While successful, the researchers noted that health is "multidimensional" and there is no single perfect measure. They are continuing to collaborate with the manufacturer to develop even more robust predictors of health for future software versions. The study concludes that label biases are fixable by changing the data (labels) used to train algorithms rather than needing entirely new statistical techniques.

o	This is a temporally fix for the specific manufacturer and doesn’t address the wider systemic bias that is industry wide problem. 

_Summary: The biases in the model output reflect the training data and biases that are already embedded in the society and reflected in the language that that humans produce. The case studies indicated that the harmful language that is posted on various websites such as Reedit are picked up by the generative models. Models don’t know anything about the outside world and they only “know” what is embedded in the statistical regularities that are present in the training data. Over time these biases can be amplified if the output of the model is used to train a new model. The findings of Obermeyer et al. (2019) and Buolamwini & Gebru (2018) indicate that the data that the model is trained on needs to be carefully selected and screened. The models need to be evaluated for biases. If we fail to do this there is a serious risk of harm to the already marginalized segments of the society. The effects of biases on the model are especially serious because they are amplified at the intersection of social dimensions._

