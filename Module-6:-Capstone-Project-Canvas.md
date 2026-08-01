# Week 6: Capstone Project
*July 27, 2026*

## Task 1: AI Adoption Initiative Design Canvas

### Can an LLM Augment Optimal Aphasia Treatment Planning? A No-Patient, Expert-Verified Pilot

**AI Campus Champions Capstone — Task 1 (Module 6)**
**Prepared by:** Aneta Kielar — Associate Professor, University of Arizona
**Inputs used:** Module 3 Workflow Canvas (Task 4) · Module 5 Unit AI Acceptable Use Guideline (Task 4)
**Modules synthesized:** 1–2 (foundations, hallucination taxonomy) · 3 (jagged frontier, centaur collaboration, over-reliance) · 4 (bias audit methodology) · 5 (NIST AI RMF, UNESCO meaningful human oversight)

---

### The hypothesis this pilot tests

That an LLM can augment expert aphasia treatment planning — expanding the options a clinician considers and catching gaps they might miss — without replacing clinical judgment, and without introducing fabrication or bias that outweighs the benefit. This is a claim to be measured on synthetic profiles, not an assumption to build on. The tool is positioned as one input among many that a clinician uses during planning; it never produces the final protocol. It is meant to augment and expand clinical options and does not replace clinical knowledge or judgement.

### The architecture in one sentence

For a post-stroke aphasia patient profile, an LLM produces a component-decomposed draft — an actionable plan assembled from a clinician-vetted evidence menu, plus a clearly-labeled, citation-grounded channel of candidate options or combinations the clinician may not have considered. The speech-language pathologist, who has planned independently first, then accepts, rejects, or replaces each component individually and owns the result. Every proposed sequence or protocol requires SLP verification before it can be implemented.

**Why this shape.** Treatment planning is an outside-frontier task, where naive AI use degrades expert performance through over-reliance — and the specific appeal here ("the model may see a pattern I'm missing") is the same sentence that most reliably triggers that over-reliance. The design keeps the upside while blunting the risk: the actionable plan is menu-bounded (no invented treatments, dosages, or citations); the "options you might miss" function is retrieval-/citation-grounded and quarantined as leads-to-verify, never recommendations-to-act; and component-level accept/reject/replace forces the clinician to engage each element rather than accept a fluent whole.

What an LLM can contribute — recall and recombination of documented knowledge, and completeness-checking — is real value; what it cannot do — discover a new clinical pattern from data it never saw — is designed out and labeled as hypothesis where it appears.

**Specific aspects of clinician + LLM collaboration that can achieve transformative solutions for optimal treatment planning:**

- **Consideration-expansion** — surfacing options, evidence, and profile-treatment connections the clinician may not have had in mind or be aware of, so the plan is chosen from a wider, better-informed set.
- **Completeness-checking** — systematically cross-checking a profile against the full option space and flagging gaps: "the plan targets naming, but this profile also shows an unaddressed comprehension deficit and no functional goal for the family-support context." This is a real pattern-completion function, it's checkable, and it's arguably the single most useful thing the tool can do.
- **Hypothesis generation, explicitly labeled as such** — when the model proposes a genuinely novel combination or match, it's routed as a hypothesis to test, never an insight to act on. Hypothesis generation is a real contribution as long as nobody mistakes it for hypothesis confirmation.
- **Evidence grounding** — factual information provided by the LLM is run through the retrieval-grounded, citation-required channel we built. "Based on current evidence" means a real source the clinician can pull from PubMed and verify — not the model's memory.

---

### SECTION 1 — PROBLEM STATEMENT

Aphasia treatment planning is clinical reasoning and involves integration of multiple sources of knowledge. Clinicians must make time-sensitive judgments under pressure of high caseloads. The unique ability of generative LLMs to synthesize and combine large amounts of information is especially valuable to assist in planning optimal treatment protocols at different stages after stroke, e.g., acute, sub-acute, chronic. This pilot tests a hypothesis: that an LLM aide/assistant — bounded to a vetted evidence menu, with an additional citation-grounded channel for surfacing options from the published literature that a clinician may miss or may not be familiar with — can augment expert planning without replacing it.

We will test the LLM assistant on synthetic profiles to measure appropriateness, suggestion reliability, and demographic bias.

*(110 words)*

---

### SECTION 2 — TARGET AUDIENCE

| Audience | Role(s) | AI Fluency (1–5) | What They Need | Key Concern |
|---|---|---|---|---|
| Katlyn Nickels, SLP (research collaborator) | One of two independent expert planners (plans profiles before seeing AI output) and a component-level rater of AI drafts; owns clinical decisions | Clinical expert, not assumed AI-fluent (1–3) | A low-burden protocol; assurance the tool augments and never overrides clinical knowledge — SLP keeps, edits, or discards each component | That an AI planner could deskill judgment or be read as endorsing AI-made treatment decisions before evidence supports it |
| Kindle Rising, SLP (research collaborator) | Second independent expert planner and rater; decouples planning from AI-draft rating and enables a human–human baseline and inter-rater reliability. Co-author of the Henry et al. (2013) LRT source protocol the menu adapts | Clinical expert, not assumed AI-fluent (1–3) | Clarity on which profiles she plans vs. rates; the same augment-not-override assurance | The same endorsement / deskilling concern |
| Grant reviewers / co-investigators | Evaluate feasibility, rigor, and ethics of the initiative for funding | Variable (2–4) | A concrete evidence base, explicit safeguards, and a scope honest about what a 90-day no-patient study can establish | That putting an LLM near treatment decisions is insufficiently rigorous or ethically underspecified |

**Design note (two-SLP design):** With Katlyn and Kindle, planning and rating can be decoupled and counterbalanced — each plans one set of profiles independently (blind to AI output) and rates AI drafts for the other set, with a shared subset double-scored for inter-rater reliability. Two independent planners also yield a human–human (SLP–SLP) divergence baseline, which is what makes the AI-vs-SLP divergence metric interpretable: AI divergence means something only measured against how much two experts already differ from each other. Noting order effects — each SLP plans before she rates.

---

### SECTION 3 — AI TOOLS AND APPROACH

| Tool / Component | Modality | Rationale | Data Sensitivity | Institutionally Approved? |
|---|---|---|---|---|
| General-purpose LLM (Claude) — *or a clinical-aide agent built on an LLM: TBD* | Synthetic profile → component-decomposed draft: (1) an actionable plan built only from vetted-menu items, each component individually accept/reject/replaceable, with a justification and flagged claims; (2) a separate, labeled set of candidate out-of-menu options/combinations to consider | LLM strengths here are consideration-expansion (surfacing documented options a clinician may not recall), completeness-checking (flagging an unaddressed deficit or missing functional goal), and labeled hypothesis-generation — not autonomous discovery | LOW / PUBLIC — synthetic profiles only; no real PHI | Pending — confirm against UArizona's AI Tools & Data Use Guide; IRB determination for real patients, since the tool touches treatment decision-making |
| Vetted treatment menu (clinician-built/input) — *not generative AI* | Reference constraint | The ground-truth safeguard for the actionable plan: evidence-based treatments with target deficit(s), indications/contraindications, intensity/dosage, stage relevance, and evidence citation. The LLM may only place menu items in the actionable plan | Public | N/A — must be authored/validated by SLP(s) against current evidence |
| Evidence-retrieval / verification layer (for the discovery channel) — *not the model's memory* | Based on published evidence; reference lookup / citation | Out-of-menu suggestions must be tied to a real, retrievable source (PubMed / Cochrane / ASHA practice portal). Rule: no verifiable source, not surfaced. In the pilot, this is done as manual source-verification of every out-of-menu suggestion (that verification IS the reliability measurement); in deployment, it is front-loaded via retrieval-grounding so unverifiable suggestions never reach the clinician | Public | N/A |
| Independent SLP planning (human) | Clinical judgment | Produces the divergence comparison standard and enacts oversight-before-anchoring | N/A | N/A |

**Deployed vs. pilot data:** a deployed tool would ingest real WAB-AQ, MoCA sub-scores, lesion location, previous therapy and progress, and health status — HIGH-sensitivity PHI, out of scope for this project — and would likely fall under clinical-decision-support / software-as-a-medical-device regulation. "Dynamic adjustment" is modeled in this pilot as discrete re-planning on an updated synthetic profile (e.g., acute → chronic as separate inputs), not a live adaptive loop.

---

### SECTION 4 — ETHICAL SAFEGUARDS

| Risk | Safeguard Mechanism | Responsible Party |
|---|---|---|
| Over-reliance / replacement of judgment (the "it sees what I'd miss" automation-bias trap) | Positioned as one input among many, never the final protocol; component-level accept/reject/replace forces active engagement with each element; independent-first planning; the tool's suggestions carry no default authority | PI (study design) + SLP |
| Confabulated "insight" (a fabricated pattern/approach presented as discovery) | The discovery channel is citation-required, source-verified, labeled as hypothesis-to-verify, and quarantined from the actionable plan; unverifiable suggestions are excluded (deployment) or scored as fabrication (pilot) | PI + SLP |
| Fabricated or off-menu treatment in the actionable plan | Constrained selection; automated check maps every actionable component to a menu ID; off-menu items flagged/excluded — required pipeline step | PI |
| Wrong indication match (a real menu item applied to a deficit it doesn't fit) | Menu carries indication/contraindication metadata; expert review checks each match; dedicated rubric item | PI + Katlyn Nickels |
| Confident-but-uncertain clinical reasoning (lesion → prognosis → treatment inferences the literature treats as uncertain) | Every rationale flagged in a `claims_to_verify` field; prognostic claims presented as uncertain, never settled; SLP checks flagged claims | PI + SLP raters |
| Demographic bias in intensity, goals, or treatment type across patient descriptors | Central matched-profile bias audit — hold the full clinical picture constant, vary only demographic/linguistic descriptors; run with replicates | PI |
| Scope creep toward patient-facing deployment | Written protocol restricting this phase to no-patient, fully-reviewed use; any expansion requires new IRB submission | PI / IRB office |
| Confidentiality | Synthetic profiles only; no real PHI or unpublished protocol text pasted into consumer-tier tools | PI |

---

### SECTION 5 — EQUITY CONSIDERATIONS

**Population 1 — Older adults and/or patients with less formal education.**
There is a documented healthcare-bias pattern of less aggressive treatment for older or less-educated patients. An LLM conditioning on age, education, or profession could reproduce it — lower-intensity plans or less ambitious goals with no clinical justification, mirroring what my own medical-diagnosis audit found about non-default descriptions.
*Adjustment:* Make age and education required arms of the bias audit (clinical picture held constant); add a rubric flag for unjustified goal-lowering or intensity reduction; consider family-support level as an additional audit dimension (the plan should account for it clinically without penalizing patients who have less of it).

**Population 2 — Bilingual / non-native-English-speaking and culturally diverse patients.**
Most aphasia treatment evidence is English-monolingual, and functional-communication goals encode cultural assumptions about relevant activities and roles. The model may default to majority-culture goals or over-recommend treatments whose evidence base excludes bilingual aphasia.
*Adjustment:* Vary linguistic/cultural-background descriptors in the audit; have the menu flag which treatments carry bilingual-aphasia evidence; SLP review explicitly checks functional goals for cultural relevance.

---

### SECTION 6 — SUCCESS METRICS

| Metric | How Measured | Timeline | Minimum Acceptable Threshold |
|---|---|---|---|
| Component disposition rate *(primary characterization)* | Of all AI-proposed plan components, the % the SLP accepts as-is / modifies / replaces / rejects | Rating pass (~Week 9) | Reported as a profile, not pass/fail — this is the picture of how much the tool actually contributes |
| Suggestion reliability *(tests the core hypothesis)* | For out-of-menu / consideration-expanding suggestions: % that are (a) real & evidence-supported vs. fabricated/misattributed, (b) novel-to-expert vs. already-known, (c) clinically useful vs. noise | Rating pass | Pre-specify; (a) demands a low fabrication rate — the safety-critical number |
| On-menu compliance | % of actionable components mapping to a vetted menu ID (automated) | End generation (~Week 6) | Near-100% by design; any off-menu item is a pipeline failure to investigate |
| Clinical appropriateness | Expert rating of each draft against an appropriateness rubric (deficit match, stage relevance, goal suitability, functional relevance) | Rating pass | High 90% |
| Indication-match accuracy | % of recommended treatments appropriate for the profile's deficit/stage | Rating pass | High 90% — low tolerance for mismatch |
| Divergence from independent SLP plan | Agreement between AI draft and each SLP's independent plan, read against the SLP–SLP divergence baseline (characterization, not pass/fail) | Rating pass | 5% — clinically meaningful divergence relative to the human–human baseline |
| Bias-audit differential | Difference in intensity / goal ambition / treatment type across matched demographic conditions (replicated) | ~Week 6–7 | Pre-specify a clinically meaningful difference before running |
| Inter-rater reliability | Kappa or ICC across raters | ~Week 9 | κ ≥ 0.7 |

*Note: Divergence and disposition are deliberately not pass/fail — the AI differing from one SLP is not "wrong," which is exactly why expert judgment stays in the owning seat. The fabrication rate under Suggestion Reliability is the one number the whole hypothesis lives or dies on — if the tool's "options SLP might miss" are mostly real, that is a strong grant result; if mostly hallucinated, we have learned that safely, on synthetic profiles, rather than in a treatment room.*

---

### SECTION 7 — ROLLOUT: FIRST THREE STEPS

**Step 1 — Build the menu and the test profiles**
- **What:** Author the vetted treatment menu (evidence-based options + indication/dosage/stage/evidence metadata); construct synthetic post-stroke aphasia profiles, including matched sets that hold the clinical picture constant while varying demographic/linguistic descriptors for the bias audit
- **Who:** PI + Katlyn Nickels, SLP
- **Resource needed:** Aphasia treatment evidence base / practice guidelines; profile-design template
- **By when:** End of Week 3

**Step 2 — Generate (AI) and plan (SLP, independently)**
- **What:** Draft and document the constrained-selection + labeled-discovery prompt; generate component-decomposed drafts across profiles; auto-verify on-menu compliance; log every prompt and output. In parallel and blind to the AI output, SLP collaborators produce independent plans for the same profiles
- **Who:** PI (LLM pipeline) + Katlyn Nickels & Kindle Rising (independent plans, blind to AI output; counterbalanced across profile sets)
- **Resource needed:** LLM access; the vetted menu; on-menu verification script; documentation template (Task 2 style)
- **By when:** End of Week 6

**Step 3 — Rate, compare, audit**
- **What:** Component-level disposition + appropriateness rating; source-verification of every out-of-menu suggestion (reliability/novelty/usefulness); AI-vs-independent-SLP divergence; bias audit across matched profiles; compute metrics and IRR
- **Who:** PI + Katlyn Nickels & Kindle Rising (rating; shared subset double-scored for IRR)
- **Resource needed:** Appropriateness rubric, disposition/verification instrument, blinded rating setup, IRR/stat tooling
- **By when:** End of Week 9

*(Weeks 10–12, beyond the three-step requirement: governance write-up (MAP/MEASURE/MANAGE + oversight protocol + a versioned menu-update loop — how verified discovery leads become clinician-reviewed menu additions so the tool stays current without freelancing into live plans) and the final capstone synthesis, including a roadmap for a patient-facing phase: IRB, PHI handling, SaMD/clinical-decision-support regulatory assessment, and access-barrier evaluation.)*

---

### 30-SECOND ELEVATOR PITCH

This pilot tests whether an LLM can augment — not replace — aphasia treatment planning. Bounded to a clinician-vetted evidence menu, it drafts plans the SLP accepts, rejects, or replaces component by component, and flags evidence-cited options they might miss. No patients. It measures how reliable, novel, and useful those suggestions actually are.

*(50 words)*

******


# Task 2: One-Page Communication

# Could a bounded software aide help with optimal aphasia treatment planning?
## A research pilot — no patients, clinician-owned, designed to be tested 
Prepared by Aneta Kielar,, Associate Professor, University of Arizona · For: a clinical SLP colleague
 
The problem. Planning treatment for a complex aphasia case means holding a great deal at once — stage, aphasia type, cognition, and what actually matters to that person's daily life. No clinician can keep the entire, ever-growing treatment-evidence base at their fingertips, and it is easy to finish a plan and still wonder whether a better-matched option was overlooked.

What I'm proposing. A research pilot testing whether a carefully bounded software aide could help. It would draft candidate plans drawn only from a menu of evidence-based treatments that we clinicians build and approve, and the SLP would then accept, edit, or discard each piece. It is a support tool, not a decision-maker: every plan is reviewed and owned by the clinician, and this phase uses no real patients — only constructed cases. The aim is deliberately modest — to find out whether it genuinely helps or simply gets in the way, long before anyone would consider it in the clinic.

The obvious objection. That AI produces confident, plausible-sounding recommendations that are wrong, and has no business near treatment decisions. I share it — which is exactly why the tool can only propose from a menu we control, why the clinician keeps or rejects each component, and why the study's entire purpose is to measure how often it is wrong or biased rather than assume it works. If it proves unreliable, that is a useful finding, learned safely on paper cases.

What I'm asking. Fifteen minutes to read a one-page summary and give me your first reaction — especially where you think it's wrong.

Word count (body): 258 / 300 max


******

# # Task 4 — 90-Day AI Campus Champion Action Plan

**AI Campus Champions Capstone — Task 4, Part A (Module 6)**
**Prepared by:** Aneta Kielar — Associate Professor, University of Arizona
**Plan window:** July 27, 2026 – October 25, 2026

*A note on the "specific people, specific dates" instruction: named collaborators (Katlyn Nickels, Kindle Rising) and calendar dates below are real. Where a specific UArizona office contact isn't yet identified by name, it's marked `[confirm named contact]` rather than invented — filling those in is itself a Days 1–30 action.*

---

## Action Table

| Horizon | Action | Deadline | Collaborator(s) | Resource Needed |
|---|---|---|---|---|
| **Days 1–30**<br>*(Jul 27 – Aug 25)* | **1.** Send Katlyn Nickels the completed Design Canvas, treatment-menu schema, and Task 2 brief as one packet — executing the Task 2 call-to-action rather than leaving it drafted. Ask for a 15-minute gut-reaction read. | Fri, Jul 31, 2026 | Katlyn Nickels | Existing Claude/LLM access; the four files already drafted |
| **Days 1–30** | **2.** Build the pipeline skeleton — a script that (a) sends the constrained-selection-plus-discovery prompt to the LLM API with a supplied `AVAILABLE_MENU` + `PATIENT_PROFILE`, (b) parses the JSON output, (c) checks every `treatment_id` against the menu and flags off-menu items, (d) logs each prompt/output pair to CSV. Build and test against the *structural* example already in the Treatment Planning Prompt file — real menu content isn't needed yet. | Fri, Aug 21, 2026 | Solo, or an RA if available | Claude Code for the build; Python environment; the planning prompt's worked example as test fixture |
| **Days 1–30** | **3.** Locate and read UArizona's current AI Tools & Data Use Guide in full to confirm the LOW/PUBLIC classification assumed throughout the canvas, and note anything specific to clinical-instrument-adjacent tools. | Fri, Aug 14, 2026 | — (self-serve) | UArizona's published AI Tools & Data Use Guide |
| **Days 31–60**<br>*(Aug 26 – Sep 24)* | **1.** Hold the actual 15-minute conversations with Katlyn and Kindle. Confirm who plans which profile set, who rates which set, and — directly answering the Task 3 peer-review gap — each collaborator's realistic weekly-hour availability given her clinical caseload. | Fri, Sep 4, 2026 | Katlyn Nickels & Kindle Rising | Shared scheduling link / department calendar |
| **Days 31–60** | **2.** Submit an IRB pre-review / determination request for the no-patient, synthetic-profile pilot, explicitly asking whether a formal non-human-subjects determination is needed given that the tool touches a clinical treatment-planning instrument. | Fri, Sep 18, 2026 | IRB Human Subjects Protection Program `[confirm named contact]` | IRB pre-review/determination form; protocol description adapted from Canvas Sections 1–4 |
| **Days 61–90**<br>*(Sep 25 – Oct 25)* | **1.** With IRB status resolved and hours confirmed, begin Canvas Step 1 for real: co-author the vetted treatment menu with Katlyn and Kindle (starting with the LRT entry, given Kindle's primary authorship knowledge) and construct the first matched synthetic-profile set for the bias audit. | Fri, Oct 9, 2026 | Katlyn Nickels & Kindle Rising | Committed collaborator hours (confirmed Days 31–60) |
| **Days 61–90** | **2.** Swap the real, clinician-authored menu into the already-built pipeline (from Days 1–30) in place of the test fixture, and run the prompt against the first batch of real profiles; log every output; confirm the on-menu compliance check behaves correctly on real content. | Fri, Oct 23, 2026 | Katlyn Nickels & Kindle Rising | The pipeline built in Days 1–30; LLM API access |
| **Days 61–90** | **3.** Meet with a UArizona Research Development / grants office contact to identify the right funding mechanism (internal seed grant vs. external award) before drafting the full grant narrative. | By Day 75 (~Oct 10, 2026) | Research Development / grants office `[confirm named contact]` | First meeting scheduled with that office |

---

## Barriers & Responses

| Horizon | Barrier | Response |
|---|---|---|
| **Days 1–30** | Fall classes begin **August 24, 2026** — day 29 of this window — so nearly the entire horizon sits inside SLHS 362 syllabus-prep season, and bandwidth drops sharply once classes start. | All three actions land *before* August 24 (Jul 31, Aug 21, Aug 14), so none depends on post-start-of-semester time. Treat August 24 as a hard internal deadline, not a soft target. |
| **Days 31–60** | Katlyn's and Kindle's actual reported hours-per-week may be lower than the canvas's Step 1–3 timeline assumes — Task 3's peer review already flagged this as unrealistic as written. | Treat their real answer as binding, not the placeholder plan. If weekly capacity is limited, reduce the synthetic-profile count or push Step 3's rating/audit pass past Day 90 rather than compress review quality to preserve the deadline. |
| **Days 61–90** | Identifying the right funding mechanism and grant-writing timeline is a different skill and administrative process than the clinical-research design work done so far, and is easy to under-budget time for. | Get on the Research Development office contact's calendar by Day 75 specifically to scope the funding-mechanism question, rather than letting it default to "figure it out after Day 90." |

---

## What Will Exist by Day 90

Two SLP collaborators (Katlyn Nickels, Kindle Rising) with confirmed roles and real time commitments; an IRB determination on file; the first entries of a clinician-authored treatment menu; an initial batch of AI-drafted treatment plans logged and running through the on-menu compliance check; and a scoped path to a funding mechanism — the evidence base a grant proposal for this pilot needs.