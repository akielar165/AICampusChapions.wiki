# Week 4:
## Reading 1: Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification (Buolamwini & Gebru, 2018)

_Citation: Buolamwini, J., & Gebru, T. (2018, January). Gender shades: Intersectional accuracy disparities in commercial gender classification. In Conference on fairness, accountability and transparency (pp. 77-91). PMLR._

**Q1: Fitzpatrick Scale — Limitations and the Recursive Bias Problem**
The six categories, developed by dermatologist Thomas Fitzpatrick in 1975: Type I (pale, always burns, never tans) through Type VI (deeply pigmented dark brown to black, never burns), with Types II–V forming a gradient of increasing pigmentation and decreasing burn sensitivity in between.

The limitations that matter most for this study:
The scale was originally developed to predict UV sensitivity and guide phototherapy dosing in dermatology clinics — not as a general-purpose instrument for categorizing human skin tone across a population. Its darker categories (V and VI) were added later as extensions to an originally narrower scale built around lighter skin, which means the instrument has less inherent resolution precisely where this study's most important findings live. A six-point scale is also a coarse discretization of what is actually a continuous, high-dimensional space of human skin tone — two people both labeled "Type V" could look quite different from each other.

There's also a practical measurement issue: the authors assigned skin type from photographs rather than in-person clinical examination, which introduces variability from lighting and camera conditions, even though they had a board-certified dermatologist validate the labels.

The facial features and shape of the face is not considered. 

Why this matters for interpreting the findings — the recursive point:
This is genuinely worth sitting with: the paper is documenting how a coarse, undertested classification system (commercial gender classifiers) fails on darker skin — using a measurement instrument (Fitzpatrick) that itself has less validated resolution at the darker end. If a comparatively blunt instrument still detected disparities this large, the true pattern is more likely underestimated than overestimated — measurement noise from an imprecise instrument tends to blur and average out real differences, not manufacture them. But it does mean you should treat the specific percentage-point figures as approximately right rather than precisely right, and it's a genuine methodological limitation the authors should have — and largely did — disclose transparently rather than present as unproblematic ground truth.

**Q2: Why Darker-Skinned Females Specifically?**
The most defensible explanation is a compounding of two independent representation skews, not a single cause.
Training data representation bias: The paper's own audit of existing benchmarks (IJB-A at ~80% lighter-skinned, Audit at ~86% lighter-skinned) strongly suggests commercial training datasets carried a similar skew, since these benchmarks were widely used in the field at the time. Separately, datasets built from public figures, news photography, and similar sources have historically skewed male. Darker-skinned women sit at the intersection of both underrepresented dimensions simultaneously — not just underrepresented on one axis, but doubly underrepresented in a way that compounds rather than simply adds.

Measurement bias's likely contribution: Given what we established in Q1, any label noise introduced by the Fitzpatrick scale's coarser resolution at the darker end would most plausibly work to attenuate rather than inflate the observed gap — meaning the true underlying disparity may be somewhat larger and more finely structured than what a six-category scale can even reveal (e.g., there could be meaningful accuracy differences between Type V and Type VI that this study's categories can't distinguish).

The theoretical scaffolding worth naming: the paper's intersectional methodology sits on the shoulders of Kimberlé Crenshaw's 1989 legal scholarship on intersectionality — her argument that anti-discrimination frameworks analyzing race and gender separately systematically miss harms that occur specifically at their intersection. This paper is essentially that argument, demonstrated empirically in a technical system rather than a legal one.
 
**Q3: Post-Publication Remediation — What Actually Happened**
The companies were notified before publication, and their initial responses diverged immediately: IBM responded within a day of receiving the results, publicly committing to improve, while Face++ had not responded at all by the time the paper was released, despite being notified at the same time as the others.

The most rigorous evidence on what happened next comes from a formal follow-up study — Raji and Buolamwini's 2019 "Actionable Auditing" project, which re-tested all three companies roughly seven months later. That follow-up found universal improvement across intersectional subgroups for all three targeted companies, with both IBM and Microsoft explicitly referencing the Gender Shades findings in their product update releases. The improvement on the worst-performing subgroup (darker-skinned females) was substantial — roughly a 30% relative error reduction for Face++, and around 18-19% for Microsoft and IBM.

But two findings complicate any simple "problem solved" narrative:
The ranking persisted even as the gap narrowed. Darker-skinned females remained the worst-performing subgroup relative to others across all three platforms even after the improvements, though the gap to the best-performing subgroup shrank significantly.

Remediation was narrowly confined to the companies that were actually named. When the follow-up study tested non-target companies that hadn't been part of the original audit — including Amazon and Kairos — those companies showed significant subgroup performance disparities that persisted unaddressed, with Kairos and Amazon posting the worst error rates for darker-skinned females among all companies tested by that point. Amazon didn't just fail to remediate — a company AI executive published a blog post in January 2019 attempting to publicly discredit the Gender Shades methodology, a move that drew a public rebuttal from roughly 80 prominent AI researchers, including Yoshua Bengio.
The longer arc matters too: continued external pressure — including a well-publicized 2018 ACLU test showing Amazon's Recognition system falsely matched a disproportionate number of Congress members of color to a mugshot database — eventually contributed to broader policy shifts. By 2020, IBM announced it would exit the general-purpose facial recognition business entirely, explicitly citing concerns about mass surveillance and racial profiling and calling for a national dialogue on police use of the technology.

Were the remediation steps sufficient to address root causes? Partially, and unevenly. The technical fixes (presumably more diverse training data, consistent with what the paper implies caused the problem in the first place) demonstrably reduced — but did not eliminate — the specific accuracy gap. But remediation only reached companies that had been named in a public, adversarial audit; the underlying industry-wide pattern persisted well beyond the three original companies. This is a strong empirical case for a broader point: technical fixability and organizational accountability are two separate questions, and voluntary self-correction was insufficient without sustained external, public pressure.
 
**Q4: A University Building-Access Deployment**
Populations at risk, based on the Gender Shades pattern: Darker-skinned students, faculty, and staff generally, and darker-skinned women specifically, would be the most likely to experience elevated error rates — which for a building-access system could mean more frequent denied entry, more manual overrides required, or (depending on system design) higher false-match risk. This would functionally add friction and a differential burden of proof onto exactly the populations already most likely to face other forms of institutional friction — with likely disproportionate impact on international students and faculty, and Black students, faculty, and staff domestically.

One technical nuance worth flagging: Gender Shades specifically audited gender classification, not _the face verification_ (is this the same person as their ID photo) or _face identification_ (find this face among many) tasks a building-access system would actually perform. These are different technical tasks with somewhat different error profiles — but the underlying cause (training data representation skew) generalizes across all of them, a pattern later confirmed directly for verification and identification tasks by NIST's own federal facial recognition testing program.

Governance steps that should be non-negotiable before deployment — and this maps almost exactly onto the clinical AI evaluation framework you built earlier in this program:
Demand subgroup-disaggregated accuracy data from any vendor before purchase, ideally from independent testing (like NIST's Face Recognition Vendor Test) rather than vendor self-report. 

Pilot the system on your own actual population before full deployment, since your specific demographic composition may not match any published benchmark. Build in a mandatory human-override and appeal process for denied access, so an individual misclassification never becomes an unreviewable barrier. Establish clear data governance — what biometric data is retained, for how long, and who can access it. 

And critically, define in advance the threshold at which "we'll fix the algorithm" gets abandoned in favor of "we shouldn't deploy this system for this purpose at all" — which is precisely the conclusion IBM itself eventually reached about certain use cases.


