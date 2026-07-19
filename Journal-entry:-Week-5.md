# Week 5 AI and Governance Notes
Aneta Kielar Summer 2026

<img width="900" height="800" alt="pblanding_image_vsusanne_cropped" src="https://github.com/user-attachments/assets/0883a216-1a4e-40fb-b9a6-9ea992f2ec1b" />NIST AI RMF 1.0 (2023) — Main Points

**What It Is**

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

**Q4: NIST's Risk Definition vs. UArizona's Current Framing**

NIST's definition, precisely: risk as probability × magnitude of consequence, spanning positive and negative impacts, assessed across seven distinct trustworthiness dimensions, with an explicit three-part bias taxonomy and formal impact-characterization step for "individuals, groups, communities, organizations, and society."

How UArizona's current guidance compares, based on the three pages reviewed for Task 3: the institution's risk framing is almost entirely organized around **data classification and compliance risk** — the AI Tools & Data Use Guide's decision table is essentially a MAP-and-MEASURE exercise for exactly one trustworthiness dimension (privacy/security), applied with real rigor. The Generative AI in Research page adds accountability framing (researcher responsibility, funder disclosure requirements) reasonably well.
What's largely missing relative to the full NIST picture: there's no visible equivalent of MEASURE 2.11 (fairness and bias, evaluated and documented) as an institutional practice — no data-classification-style decision table exists for "is this AI tool's output demonstrated to be fair across our student population," the way one exists for "is this AI tool approved for this data type." There's also no visible GOVERN 3.1 equivalent — no stated requirement that AI-risk decision-making at the institution be informed by a demographically diverse team. 

And critically, there's no visible MAP 5 equivalent — no formal impact-characterization process for how a specific AI tool might affect specific student subpopulations differently, which is precisely the gap that would need to be filled to operationalize everything Gender Shades and your own reference-letter and medical-diagnosis audits demonstrated empirically this week.

****
Summary: UArizona's current guidance is strong on the compliance/data-governance dimension of AI risk and comparatively underdeveloped on the fairness/bias-measurement dimension — which is exactly the gap your Campus Champions work, and this week's readings specifically, are positioned to help close.

*****
# Week 5 — NIST AI Risk Management Framework (AI RMF 1.0, 2023)

| Term | Definition | Source |
|---|---|---|
| **AI RMF Core Functions (GOVERN, MAP, MEASURE, MANAGE)** | The four organizing activities of the framework's operational core. GOVERN is cross-cutting — it establishes organizational policy, accountability structures, and culture, and is meant to infuse the other three functions rather than operate alongside them. MAP establishes context for a specific AI system before any measurement occurs — intended use, foreseeable misuse, affected populations. MEASURE runs quantitative and qualitative testing, evaluation, verification, and validation (TEVV) against the trustworthiness properties. MANAGE allocates resources to the risks MAP and MEASURE identified — prioritizing, responding, monitoring post-deployment, and decommissioning. Most organizations implement GOVERN first, then proceed iteratively through MAP, MEASURE, and MANAGE rather than treating them as a strict linear sequence. | NIST AI 100-1 (2023) |
| **AI Trustworthiness Properties** | Seven characteristics the framework identifies as the evaluative criteria for a trustworthy AI system: valid and reliable (treated as foundational), safe, secure and resilient, accountable and transparent, explainable and interpretable, privacy-enhanced, and fair with harmful bias managed. These properties trade off against each other (e.g., privacy-enhancing techniques can reduce accuracy), and the framework states that overall trustworthiness is only as strong as the weakest individual property — a highly accurate but fully opaque system, or a fair but unreliable one, both fail to be trustworthy despite excelling on one dimension. | NIST AI 100-1 (2023) |
| **AI Actor** | Any individual or organization playing an active role in the AI system lifecycle — a category far broader than "developer" or "user" alone. NIST identifies distinct actor roles including designers, developers, deployers, operators, end users, third-party vendors, TEVV (test/evaluation/verification/validation) specialists, domain experts, procurement staff, governance/oversight leadership, and affected individuals or communities who may never directly interact with the system at all. Different actors have different visibility into risk — a model developer often cannot see how their model will actually be deployed and used downstream. | NIST AI 100-1 (2023), adapted from OECD (2019) |
| **Risk Management** | Defined as coordinated organizational activities to direct and control risk, where risk itself is the probability of an event occurring combined with the magnitude of its consequences. Impacts can be positive, negative, or both — the framework is explicitly built to help organizations capture AI benefits, not only avoid harm. The framework treats risk management as necessarily iterative and continuous across the full AI system lifecycle, not a one-time pre-deployment checklist. | NIST AI 100-1 (2023), adapted from ISO 31000:2018 |
| **Principles-Based Governance** | A governance approach that specifies desired outcomes and characteristics (e.g., "the system should be fair," "the system should be explainable") without prescribing the specific technical methods or organizational structures required to achieve them — in contrast to a prescriptive, rules-based approach that would mandate specific technical solutions. The AI RMF is explicitly principles-based and outcome-focused rather than prescriptive, offering a catalog of outcomes and approaches rather than one-size-fits-all requirements. **Advantage:** flexible enough to remain useful as AI technology changes rapidly, and applicable across sectors with very different risk profiles and resources. **Limitation:** provides no fixed compliance bar or scoring system, so two organizations can both claim RMF alignment while differing enormously in the rigor of their actual practice — the framework itself acknowledges it provides no maturity model or scoring approach, leaving "how far along" an organization is entirely to the organization to determine. | NIST AI 100-1 (2023) |

---

*Compiled for the AI Campus Champions program, Week 5 — NIST AI RMF 1.0.*



