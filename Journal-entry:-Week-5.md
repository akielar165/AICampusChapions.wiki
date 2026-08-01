# Week 5: AI and Governance Notes
Aneta Kielar Summer 2026

<img width="900" height="800" alt="pblanding_image_vsusanne_cropped" src="https://github.com/user-attachments/assets/0883a216-1a4e-40fb-b9a6-9ea992f2ec1b" />NIST AI RMF 1.0 (2023) — Main Points

## **What It Is**

A voluntary, sector-agnostic framework published by NIST in January 2023, directed by the National AI Initiative Act##  of 2020. It's explicitly not a technical standard or a checklist — it's a common vocabulary and process structure intended to help any organization designing, developing, deploying, or using AI systems manage risk and build toward "trustworthy AI." It applies equally to a university, a hospital, a bank, or a five-person startup — the framework itself makes no assumptions about sector or AI system type.

**Framing Risk — The Foundational Concepts**
Risk is defined precisely: the probability of an event occurring combined with the magnitude of its consequences. Impacts can be positive, negative, or both — this isn't a purely defensive framework, it's explicitly meant to help organizations capture AI benefits too, not just avoid harm.

Why AI risk measurement is unusually hard, several challenges get named directly: third-party/vendor opacity about training data and risk metrics (directly echoing the vendor-opacity problem in Gender Shades); the difficulty of tracking emergent risks that weren't anticipated at design time; the absence of consensus measurement methods across the field; risk that looks different at different lifecycle stages (a risk latent at training time may only appear after deployment); and — this one is conceptually important — the human baseline problem: managing risk for a system meant to augment or replace human decision-making requires a comparison baseline, but AI systems perform tasks differently than humans do, making that baseline hard to establish in the first place.

Risk tolerance is deliberately left undefined by the framework itself — NIST is explicit that acceptable risk levels are contextual, shaped by sector, legal requirements, and organizational values, and that the framework provides the process for managing risk once tolerance is set, not the tolerance level itself.

**Seven Characteristics of Trustworthy AI**
This is the framework's evaluative core — the criteria against which risk gets assessed:
Valid and reliable (treated as foundational — literally depicted as the base layer everything else sits on), safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with harmful bias managed.
Two points the document makes about these characteristics are worth flagging specifically: they trade off against each other (privacy-enhancing techniques can reduce accuracy; interpretability can conflict with predictive performance), and addressing them individually doesn't guarantee overall trustworthiness — the document states plainly that trustworthiness is only as strong as its weakest characteristic. A highly accurate but completely opaque system, or a fair but wildly inaccurate one, both fail to be trustworthy despite excelling on one dimension.

The bias taxonomy here is more granular than what you saw in Gender Shades or Bender et al. — NIST identifies three categories: systemic bias (embedded in datasets, organizational norms, and broader society), computational/statistical bias (non-representative samples, algorithmic processing errors — this is essentially what Gender Shades documented empirically), and human-cognitive bias (how people interpret AI output or fill in missing information — closer to the "coherence is in the eye of the beholder" mechanism from Bender et al.). This three-way split is a genuinely useful analytical upgrade for your own bias audits — it gives you a vocabulary for locating where in the pipeline a bias originates, not just that it exists.

**The Four Core Functions — GOVERN, MAP, MEASURE, MANAGE**

This is the operational heart of the document.
GOVERN: is explicitly cross-cutting — it's meant to infuse the other three functions rather than sit alongside them. It covers organizational policy, accountability structures, workforce diversity in risk-management decision-making, and third-party/supply-chain risk. Notably, GOVERN 3.1 requires that risk-mapping decisions be informed by a demographically and disciplinarily diverse team — a direct structural response to the human-cognitive bias category above, and to the "who gets to decide what counts as fair" problem that both your Week 4 readings raised without fully resolving.

MAP: establishes context — intended use, foreseeable misuse, who's affected, what the organization's actual risk tolerance is — before any measurement happens. The document's logic is that you cannot meaningfully measure or manage a risk you haven't first identified and contextualized. This function ends with a go/no-go decision point.

MEASURE: is where Gender Shades-style empirical auditing lives operationally — testing, evaluation, verification, and validation (TEVV) processes, including explicit subcategories for measuring fairness/bias (2.11), safety (2.6), privacy (2.10), and environmental impact (2.12) as separate, individually documented dimensions. It also calls for independent assessors, not just internal developers, to reduce the chance of self-serving evaluation.

MANAGE: is where mapped and measured risks actually get acted on — prioritized by impact and likelihood, with defined response options (mitigate, transfer, avoid, or accept), plus post-deployment monitoring, incident response, and a defined process for decommissioning a system that isn't performing as intended.

**AI Risk Management Profiles**
A practical mechanism: organizations build a Current Profile (how AI risk is actually being managed today) and compare it to a Target Profile (the desired state), with the gap between them driving prioritized action. The framework deliberately provides no fixed profile template — profiles can be built per sector (a "hiring profile," a "fair housing profile") or across sectors (a shared profile for anyone using large language models, regardless of industry).

**How AI Risk Differs From Traditional Software Risk (Appendix B)**
This section is a direct, explicit bridge to your Week 4 readings. It calls out several AI-specific risk sources that traditional software risk frameworks were never built to catch: training data that may not represent the deployment context; harmful bias baked into datasets; models with billions of internal decision points that resist standard software testing approaches; opacity and reproducibility problems; and unpredictable failure modes in large pre-trained models — a direct echo of the emergent-capability unpredictability theme from Bommasani et al. in Module 1. The document states outright that pre-2023 risk guidance could not adequately manage harmful bias in AI systems or confront the challenges specific to generative AI — an implicit acknowledgment that frameworks like this one exist precisely because papers like Gender Shades and Stochastic Parrots demonstrated gaps nothing else was catching.

## Guided reading questions 

## Q1: What Each Function Covers, and What Happens With GOVERN Alone

GOVERN covers seven areas: legal/regulatory compliance, integrating trustworthiness characteristics into organizational policy, determining risk-management intensity based on tolerance, transparent risk-management processes, ongoing monitoring, an inventory of AI systems in use, and safe decommissioning procedures — plus accountability structures, workforce diversity in decision-making, and third-party/supply-chain risk policy.

MAP establishes context for a specific system: intended purpose, foreseeable uses and misuses, categorization of what kind of AI system it is, benefits and costs relative to benchmarks, and — critically — characterizing likely impacts on individuals, groups, and communities before deployment.

MEASURE runs TEVV against each trustworthiness characteristic individually and documented — fairness, safety, privacy, security, explainability each get their own measurement subcategory (2.6 through 2.12) — plus mechanisms for tracking risk over time and gathering feedback on whether the measurement approach itself is working.

MANAGE prioritizes identified risks by impact and likelihood, selects a response (mitigate, transfer, avoid, accept), documents residual risk, and runs post-deployment monitoring, incident response, and decommissioning.

What happens with GOVERN alone, no MAP or MEASURE: This is a genuinely important failure mode the framework's own structure implies even though it doesn't use this exact language. An organization with written AI policies but no MAP or MEASURE has documented values without operational verification — it can say it cares about fairness, safety, and privacy, but has no process for actually checking whether any specific deployed system meets those standards for its actual context of use. This is precisely the gap the Gender Shades paper exposed empirically: none of the three audited companies lacked stated values about accuracy — they lacked the independent, adversarial MEASURE step that would have caught the 34.4-point subgroup disparity before external researchers found it. GOVERN-only is policy theater: real commitments on paper, with no mechanism connecting those commitments to what a specific deployed system actually does to a specific population.

## Q2: The Three Most Relevant Trustworthiness Properties for Student-Facing University AI

Given the university context specifically — advising tools, admissions-adjacent systems, tutoring/writing assistants, disability accommodation processes (echoing your Task 3 Scenario 4) — I'd prioritize:

Fair, with harmful bias managed. Given everything from Weeks 4 and this session's reference-letter and medical-diagnosis audits, this is non-negotiable for any system that touches student evaluation, recommendation, or resource allocation. NIST's three-part bias taxonomy (systemic, computational/statistical, human-cognitive) gives you a more precise diagnostic vocabulary than "bias" as an undifferentiated concept — useful for identifying where in a specific student-facing system a problem originates.

Accountable and transparent. Students interacting with an AI-powered advising tool or writing feedback system have a direct stake in knowing whether they're receiving human or AI-generated guidance, and in having a path to contest or appeal an output that affected them — directly connecting to your Task 3 disclosure-reasoning framework and the Resnik & Hosseini mandatory-disclosure tier.

Privacy-enhanced. Students are a uniquely protected population under FERPA, and — as your Task 3 Scenario 4 (accommodation letters) demonstrated — the stakes of a data-classification failure in an educational context are immediate and legally consequential, not hypothetical.

I'd rank explainable and interpretable just below these three — genuinely important, but somewhat less urgent for most current university use cases than the three above, since most student-facing AI tools today are assistive (drafting, summarizing) rather than making autonomous, high-stakes decisions about students where an explanation of why a specific decision was reached becomes legally or ethically essential.

## Q3: What Makes Voluntary Effectively Mandatory for a Research University
The current evidence is fairly strong that "voluntary" is becoming a technical fiction for institutions. Several converging pressures:

**Federal directive for federal agencies and their contractors.** Executive Order 14110 directed federal agencies to use the AI RMF, and federal contractors face growing expectations to demonstrate NIST-aligned AI governance in procurement. A research university receiving NSF, NIH, or DoD funding sits close enough to this pressure that grant compliance offices increasingly treat NIST alignment as a practical necessity rather than optional best practice.

**State law incorporation.** The Colorado AI Act treats NIST alignment as an affirmative legal defense — meaning demonstrating RMF compliance can reduce liability exposure under state AI law. As more states pass similar legislation, this pattern is likely to spread, converting "voluntary best practice" into "the thing that protects you in litigation."

**Regulatory reference by enforcement agencies.** The FTC, CFPB, FDA, SEC, and EEOC all reference NIST AI RMF principles in enforcement guidance — meaning an institution facing an EEOC complaint about a biased hiring or admissions-adjacent AI tool, for instance, would likely be evaluated against RMF-adjacent expectations even without a formal legal mandate to have followed them.

**Certification and audit ecosystem pressure.** The RMF's crosswalk to ISO/IEC 42001 means institutions building toward that certification are simultaneously building RMF alignment, and this is increasingly treated as a procurement or insurance underwriting expectation — an institution without a documented AI risk process may face higher liability insurance costs or lose eligibility for certain partnerships regardless of any explicit legal requirement.

For a research university specifically, the most binding of these is probably grant compliance and litigation-defense value — not because a law requires RMF a## doption, but because federal funders and state courts are increasingly treating it as the reference standard for "did this institution act reasonably," which functions as a de facto mandate even in the complete absence of a formal one.

## **Q4: NIST's Risk Definition vs. UArizona's Current Framing**

NIST's definition, precisely: risk as probability × magnitude of consequence, spanning positive and negative impacts, assessed across seven distinct trustworthiness dimensions, with an explicit three-part bias taxonomy and formal impact-characterization step for "individuals, groups, communities, organizations, and society."

How UArizona's current guidance compares, based on the three pages reviewed for Task 3: the institution's risk framing is almost entirely organized around **data classification and compliance risk** — the AI Tools & Data Use Guide's decision table is essentially a MAP-and-MEASURE exercise for exactly one trustworthiness dimension (privacy/security), applied with real rigor. The Generative AI in Research page adds accountability framing (researcher responsibility, funder disclosure requirements) reasonably well.
What's largely missing relative to the full NIST picture: there's no visible equivalent of MEASURE 2.11 (fairness and bias, evaluated and documented) as an institutional practice — no data-classification-style decision table exists for "is this AI tool's output demonstrated to be fair across our student population," the way one exists for "is this AI tool approved for this data type." There's also no visible GOVERN 3.1 equivalent — no stated requirement that AI-risk decision-making at the institution be informed by a demographically diverse team. 

And critically, there's no visible MAP 5 equivalent — no formal impact-characterization process for how a specific AI tool might affect specific student subpopulations differently, which is precisely the gap that would need to be filled to operationalize everything Gender Shades and your own reference-letter and medical-diagnosis audits demonstrated empirically this week.

****

Summary: UArizona's current guidance is strong on the compliance/data-governance dimension of AI risk and comparatively underdeveloped on the fairness/bias-measurement dimension — which is exactly the gap your Campus Champions work, and this week's readings specifically, are positioned to help close.

*****
# Week 5 — NIST AI Risk Management Framework (AI RMF 1.0, 2023)

### **Terminology**

| Term | Definition | Source |
|---|---|---|
| **AI RMF Core Functions (GOVERN, MAP, MEASURE, MANAGE)** | The four organizing activities of the framework's operational core. GOVERN is cross-cutting — it establishes organizational policy, accountability structures, and culture, and is meant to infuse the other three functions rather than operate alongside them. MAP establishes context for a specific AI system before any measurement occurs — intended use, foreseeable misuse, affected populations. MEASURE runs quantitative and qualitative testing, evaluation, verification, and validation (TEVV) against the trustworthiness properties. MANAGE allocates resources to the risks MAP and MEASURE identified — prioritizing, responding, monitoring post-deployment, and decommissioning. Most organizations implement GOVERN first, then proceed iteratively through MAP, MEASURE, and MANAGE rather than treating them as a strict linear sequence. | NIST AI 100-1 (2023) |
| **AI Trustworthiness Properties** | Seven characteristics the framework identifies as the evaluative criteria for a trustworthy AI system: valid and reliable (treated as foundational), safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with harmful bias managed. These properties trade off against each other (e.g., privacy-enhancing techniques can reduce accuracy), and the framework states that overall trustworthiness is only as strong as the weakest individual property — a highly accurate but fully opaque system, or a fair but unreliable one, both fail to be trustworthy despite excelling on one dimension. | NIST AI 100-1 (2023) |
| **AI Actor** | Any individual or organization playing an active role in the AI system lifecycle — a category far broader than "developer" or "user" alone. NIST identifies distinct actor roles including designers, developers, deployers, operators, end users, third-party vendors, TEVV (test/evaluation/verification/validation) specialists, domain experts, procurement staff, governance/oversight leadership, and affected individuals or communities who may never directly interact with the system at all. Different actors have different visibility into risk — a model developer often cannot see how their model will actually be deployed and used downstream. | NIST AI 100-1 (2023), adapted from OECD (2019) |
| **Risk Management** | Defined as coordinated organizational activities to direct and control risk, where risk itself is the probability of an event occurring combined with the magnitude of its consequences. Impacts can be positive, negative, or both — the framework is explicitly built to help organizations capture AI benefits, not only avoid harm. The framework treats risk management as necessarily iterative and continuous across the full AI system lifecycle, not a one-time pre-deployment checklist. | NIST AI 100-1 (2023), adapted from ISO 31000:2018 |
| **Principles-Based Governance** | A governance approach that specifies desired outcomes and characteristics (e.g., "the system should be fair," "the system should be explainable") without prescribing the specific technical methods or organizational structures required to achieve them — in contrast to a prescriptive, rules-based approach that would mandate specific technical solutions. The AI RMF is explicitly principles-based and outcome-focused rather than prescriptive, offering a catalog of outcomes and approaches rather than one-size-fits-all requirements. **Advantage:** flexible enough to remain useful as AI technology changes rapidly, and applicable across sectors with very different risk profiles and resources. **Limitation:** provides no fixed compliance bar or scoring system, so two organizations can both claim RMF alignment while differing enormously in the rigor of their actual practice — the framework itself acknowledges it provides no maturity model or scoring approach, leaving "how far along" an organization is entirely to the organization to determine. | NIST AI 100-1 (2023) |

---

*Compiled for the AI Campus Champions program, Week 5 — NIST AI RMF 1.0.*


# Reading 2: UNESCO Recommendation on the Ethics of Artificial Intelligence — Executive Summary (2021)
_Unesco. (2022). Recommendation on the ethics of artificial intelligence. United Nations Educational, Scientific and Cultural Organization._

**What It Is**:
Adopted on 23 November 2021 by all 193 UNESCO Member States, this is the first global standard-setting instrument on AI ethics — the only document in this program so far adopted through unanimous international agreement rather than by a single national agency or research team. It emerged from three years of multidisciplinary consultation involving experts from over 150 countries. Like the NIST RMF, it's non-binding — Member States apply it "on a voluntary basis" — but unlike NIST, it carries a formal reporting obligation: under UNESCO's constitution, Member States must periodically report on steps taken toward implementation, giving it more institutional teeth than pure voluntary guidance despite not being enforceable law.

The Foundational Structure: Values → Principles → Policy Actions

The document is organized in three descending layers of specificity, worth understanding as a structure before the content itself:
Four core values anchor everything else: respect, protection, and promotion of human rights, fundamental freedoms, and human dignity; environment and ecosystem flourishing; ensuring diversity and inclusiveness; and living in peaceful, just, and interconnected societies.

Ten principles translate those values into more operational guidance, including proportionality and do no harm, safety and security, fairness and non-discrimination, sustainability, right to privacy and data protection, human oversight and determination, transparency and explainability, responsibility and accountability, awareness and literacy, and multi-stakeholder and adaptive governance.

Eleven policy action areas are the "how" — concrete domains where governments are meant to translate values and principles into actual policy: data governance, environment and ecosystems, gender, education and research, health and social well-being, economy and labor, culture, and several others.

## **Q1: Authority Relative to the EU AI Act and NIST AI RMF**
This is a genuinely interesting three-way comparison because each instrument derives its authority from a completely different source.

The EU AI Act derives authority from law — it's binding on EU member states, enforceable with real penalties (fines up to 6-7% of global turnover for the most serious violations), and has direct legal consequence for any organization operating in or serving the EU market, regardless of where that organization is headquartered.

The NIST AI RMF derives its practical authority not from any legal mandate but from something closer to institutional gravity — as we discussed for Q3 last time, Executive Order 14110 made it mandatory for federal agencies, and it's increasingly referenced by the FTC, EEOC, and state laws like Colorado's AI Act as an affirmative defense standard. Its authority is real but indirect and accumulating rather than statutory.

UNESCO's Recommendation derives authority from something different still: unanimous international political consensus, backed by a formal reporting obligation under UNESCO's constitution. It has no enforcement mechanism and no penalty structure — but 193 unanimous state signatures carries diplomatic and normative weight that a single national agency's guidance document cannot claim. Its authority functions less like law and more like an international human rights treaty's soft-law cousin: it shapes what counts as a defensible baseline in international discourse, gets cited in domestic legislative debates, and creates reputational costs for a country that visibly violates it, even without a court that can enforce it directly.


The practical hierarchy for an institution like a US research university: the EU AI Act binds you only if you have EU touchpoints (EU students, EU data, EU partnerships) — genuinely possible for a research university with international students and collaborations. NIST functions as the default US operational standard and increasingly the litigation-defense baseline. UNESCO functions as the values-level reference point — the document you'd point to when justifying why a policy exists, even though it's the document with the least direct enforcement teeth of the three.

## **Q2: How Rights-Based Framing Changes the Governance Questions for Student Advising AI**

This is where the two frameworks produce genuinely different institutional behavior, not just different vocabulary.
A NIST-framed governance process asks: what's the accuracy of this advising tool, what are its failure rates across different measurement conditions, has it been tested (MEASURE), and what's our risk-tolerance-informed response if it fails (MANAGE)? These are good, necessary questions — but they're fundamentally about system performance and organizational risk exposure.

A UNESCO-framed governance process asks a different first question entirely: does deploying this system respect students' human dignity and their right to determine their own educational path — and does it preserve meaningful human oversight over decisions that materially affect their future? Under this framing, a highly accurate advising AI that nonetheless makes autonomous decisions about course recommendations without a clear human determination point is a governance failure, even if NIST's MEASURE function would show excellent performance metrics. UNESCO's framing forces the institution to ask "should a human always make the final call here, regardless of how good the AI is?" — a question NIST's outcome-focused, non-prescriptive design doesn't require you to ask at all.

The privacy-as-precondition point from above matters concretely here too: a student advising system that's highly accurate but requires aggregating sensitive academic, financial, and personal data in ways students can't see or control isn't just a privacy risk to be traded off against accuracy under UNESCO's framing — it's a threat to the student's capacity to exercise autonomy over their own educational decisions, which is closer to the actual harm UNESCO is trying to prevent.


## **Q3: What Each Covers That the Other Doesn't — Cross-Reference to the Comparison Table**
This is answered in full detail in the comparison table from your last request, so briefly: UNESCO covers, and NIST does not, human oversight as a first-tier principle, awareness/literacy as a distinct obligation, sustainability elevated to a foundational value, a categorical prohibition on social scoring and mass surveillance, data ownership/deletion rights, a funded gender equity policy area, and the position that AI can never hold legal personality. NIST covers, and UNESCO treats only implicitly or not at all, "Valid and Reliable" as a standalone technical property (basic accuracy and robustness), the three-part bias taxonomy for diagnostic use, and — most importantly — the actual operational process (GOVERN/MAP/MEASURE/MANAGE) for implementing any of these values inside a specific organization. UNESCO tells you what matters; NIST tells you how to actually check whether a specific system honors it.
 
## Q4: What "Meaningful" Human Oversight Requires — Not Just Formal Oversight
This is the sharpest practical question in the set, because "human in the loop" has become a phrase institutions use to claim compliance without necessarily doing the substantive work UNESCO's principle actually requires. A few concrete markers 

**distinguish meaningful oversight from formality:**

The human reviewer must have genuine authority to override, not just sign off. A formality exists when a human "approves" an AI-generated academic probation recommendation as a rubber-stamp step in a workflow they don't have the time, information, or institutional backing to meaningfully contest. Meaningful oversight requires the reviewer to have both the information and the standing to actually change the outcome.

The human must review before the AI's framing has shaped their judgment, not after. This directly echoes the automation-bias and persuasion-bombing findings from Dell'Acqua et al. earlier this term — asking an advisor to "review" an AI-drafted recommendation letter or academic plan after the AI has already proposed a complete, confident-sounding answer is oversight that's structurally compromised before it begins. Meaningful oversight in a university context would mean the human advisor forms an independent judgment on a case first, and consults AI-generated analysis afterward as one additional input, or reviews AI output using a checklist genuinely calibrated to catch specific classes of error rather than a general "does this look right" skim.

There must be a real, resourced path for a student to contest an outcome. A formal appeal process nobody has time to actually process, or that returns to the same AI-informed workflow without independent reconsideration, isn't meaningful oversight — it's oversight theater. This connects to Section 1.2.3 of the NIST document (residual risk documentation) and directly to UNESCO's insistence on redress mechanisms for those adversely affected.

Oversight capacity must scale with stakes, not be uniform across all AI uses. A low-stakes AI tool suggesting library resources doesn't need the same oversight rigor as one influencing probation, financial aid eligibility, or disability accommodations. Meaningful oversight means differentiated review intensity tied to consequence severity — exactly the kind of tiered thinking your Task 3 scenario work already demonstrated, and NIST's risk-prioritization guidance argues for explicitly.

The honest institutional test for whether oversight is meaningful rather than formal: could a student who was harmed by an AI-informed decision point to a specific human being who made an independent, informed, and contestable judgment about their case — or would tracing the decision lead back only to "the system flagged it and someone clicked approve"? If it's the latter, the oversight exists on paper but not in the way UNESCO's principle actually requires.

# Week 5 — UNESCO Recommendation on the Ethics of Artificial Intelligence (2021)

### **Terminology**

| Term | Definition | Source |
|---|---|---|
| **Multi-stakeholder Governance** | An approach to AI policy-making that requires the formal involvement of parties beyond government and industry alone — explicitly including civil society, marginalized communities, and young people — in shaping how AI is governed, not merely in commenting on decisions made elsewhere. UNESCO elevates this to a standalone principle rather than treating it as an internal organizational process, distinguishing it from NIST's GOVERN function, which addresses primarily *internal* organizational governance structures rather than external, multi-party participation in policy formation itself. For a university, this implies AI governance bodies should include representation from affected communities (students, including international and disability-services populations) rather than being composed solely of administrators, IT staff, and faculty. | UNESCO (2021) |
| **Human Rights-Based AI Governance** | A governance approach that grounds AI oversight in binding international human rights law and the principle that human rights are not subject to trade-offs, rather than in organizational risk tolerance or technical performance metrics. Under this framing, a highly accurate AI system can still constitute a governance failure if it undermines human dignity, autonomy, or a person's capacity to exercise other rights — a conclusion NIST's outcome-focused, technical risk framework does not require reaching, since NIST treats trustworthiness properties as tradeable against one another based on context. Ethical responsibility under this approach must always be attributable to a specific natural or legal person corresponding to their role in the AI lifecycle — AI systems themselves can never hold legal personality or bear ultimate accountability. | UNESCO (2021) |
| **Right to Privacy (UNESCO Framing)** | Privacy treated as a *precondition* for exercising other rights — freedom of expression, freedom from discrimination, due process — rather than as one technical property to be balanced against system accuracy or utility. This differs meaningfully from NIST's "Privacy-Enhanced" trustworthiness property, which frames privacy as one of seven co-equal, tradeable characteristics (explicitly noting privacy-enhancing techniques can reduce accuracy). Under UNESCO's framing, data should be owned by the individuals it describes, who should have the right to access and delete it — an ownership claim grounded in human rights law that NIST's more technical privacy-engineering framing (de-identification, aggregation, privacy-enhancing technologies) does not assert. | UNESCO (2021) |
| **Meaningful Human Oversight** | Human review of an AI-informed decision that carries genuine authority to override the outcome, occurs *before* the human's judgment has been shaped by the AI's framing (not merely as a rubber-stamp step after an AI has already proposed a complete answer), and is backed by a real, resourced path for the affected person to contest the outcome. Distinguished explicitly from *formal* oversight — a "human in the loop" step that exists on paper but where the human lacks the time, information, independence, or institutional standing to actually change the result. Oversight intensity should scale with the stakes of the decision, with higher-consequence decisions (e.g., academic probation, financial aid, disability accommodations) requiring more rigorous, independent human review than low-stakes AI assistance. | UNESCO (2021), extended for institutional application |
| **Equity in AI Benefit Distribution** | The concern that AI's benefits accrue disproportionately to wealthy nations, well-resourced institutions, and populations already advantaged by existing infrastructure and investment, while AI's costs — environmental impact, labor displacement, and exposure to system failure — are more likely to fall on communities least equipped to benefit from the technology. This connects directly to UNESCO's "Environment and Ecosystem Flourishing" core value and its explicit attention to AI's environmental footprint, a dimension of AI risk that receives only a single buried measurement subcategory in NIST's framework (MEASURE 2.12) rather than status as a foundational value. For a university, this raises direct questions about which students, departments, or research groups actually have access to AI tools, computing resources, and AI literacy training, and whether that access is itself equitably distributed. | UNESCO (2021) |

---

*Compiled for the AI Campus Champions program, Week 5 — comparing NIST AI RMF 1.0 (2023) and the UNESCO Recommendation on the Ethics of Artificial Intelligence (2021).*

