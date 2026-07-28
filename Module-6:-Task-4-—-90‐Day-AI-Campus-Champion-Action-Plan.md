# Task 4 — 90-Day AI Campus Champion Action Plan

**AI Campus Champions Capstone — Task 4, Part A (Module 6)**
**Prepared by:** Aneta Kielar — Associate Professor, University of Arizona
**Plan window:** July 27, 2026 – October 25, 2026

*A note on the "specific people, specific dates" instruction: named collaborators (Katlyn Nickels, Kindle Rising) and calendar dates below are real. Where a specific UArizona office contact isn't yet identified by name, I've marked it `[confirm named contact]` rather than invent one — filling those in is itself a Days 1–30 action.*

---

## DAYS 1–30 — Immediate Actions
### *(July 27 – August 25, 2026 — executable this week, no permission needed)*

**Action 1:** Send Katlyn Nickels the completed Design Canvas, the treatment-menu schema, and the Task 2 one-page brief as a single packet — this *is* the Task 2 call-to-action, now actually executed rather than drafted. Ask for her 15-minute gut-reaction read.
**Deadline:** By Friday, July 31, 2026.

**Action 2:** Build the pipeline skeleton — a script that (a) sends the constrained-selection-plus-discovery prompt to the LLM API with a supplied `AVAILABLE_MENU` + `PATIENT_PROFILE`, (b) parses the JSON output, (c) automatically checks every `treatment_id` against the menu and flags anything off-menu, and (d) logs each prompt/output pair to CSV. Build and test it now against the *structural* example menu and profile already drafted in the Treatment Planning Prompt file — the real menu content doesn't need to exist yet for the pipeline itself to be built and working.
**Deadline:** By Friday, August 21, 2026.

**Action 3:** Locate and read UArizona's current AI Tools & Data Use Guide in full (not from memory or summary) to confirm the LOW/PUBLIC classification assumed throughout the canvas for synthetic profiles, and note whether it says anything specific about clinical-instrument-adjacent tools.
**Deadline:** By Friday, August 14, 2026.

**Collaborator (named person):** Katlyn Nickels (packet + reaction) — no coordination needed yet from Kindle Rising; she enters at Days 31–60. Pipeline build (Action 2) is solo, or delegate to an RA if one is available.

**Resource needed:** Existing Claude/LLM access (already have; Claude Code is a natural fit for writing and iterating on the pipeline script itself); a Python environment; the four files already drafted (canvas, menu schema, planning prompt, Task 2 brief) — the planning prompt's worked example is the pipeline's test fixture; UArizona's published AI Tools & Data Use Guide (self-serve, no request needed).

**Barrier:** Fall classes begin **August 24, 2026** — day 29 of this 30-day window — so nearly this entire horizon sits inside SLHS 362 syllabus-prep season, and bandwidth drops sharply the moment classes start.
**Response:** All three actions above are scheduled to land *before* August 24 (July 31, August 21, and August 14, respectively), specifically so none depends on post-start-of-semester time. Treat August 24 as a hard internal deadline, not a soft target.

---

## DAYS 31–60 — Collaborative Actions
### *(August 26 – September 24, 2026 — require coordination with others)*

**Action 1:** Hold the actual 15-minute conversations with Katlyn Nickels and Kindle Rising (following up on Action 1 above and the original recruitment framing). Confirm: who plans which profile set, who rates which set, and — directly answering the feasibility gap flagged in the Task 3 peer review — each collaborator's realistic weekly-hour availability given her existing clinical caseload.
**Deadline:** By Friday, September 4, 2026.

**Action 2:** Submit an IRB pre-review / determination request for the no-patient, synthetic-profile pilot, explicitly asking whether a formal non-human-subjects determination is needed even though no real patients or PHI are involved (the tool touches a clinical treatment-planning instrument, which the canvas has flagged as a gray area throughout).
**Deadline:** By Friday, September 18, 2026.

**Collaborator (named person):** Katlyn Nickels & Kindle Rising (role/hours confirmation); UArizona IRB Human Subjects Protection Program `[confirm named IRB contact/analyst]`.

**Resource needed:** A shared scheduling link or department calendar to actually get the two 15-minute conversations on the calendar; the IRB's pre-review/determination request form (available on UArizona's Research, Innovation & Impact site); a short written protocol description (can be adapted directly from Sections 1–4 of the canvas).

**Barrier:** Both SLPs' actual reported hours-per-week may be lower than the canvas's Step 1–3 timeline assumes (Task 3's peer review already flagged this as unrealistic as written), which could mean the plan as designed doesn't fit in the remaining 60 days.
**Response:** Treat their real answer as binding, not the placeholder plan — if weekly capacity is limited, reduce the synthetic-profile count or push Step 3's rating/audit pass past Day 90 rather than compress the review quality to preserve the deadline.

---

## DAYS 61–90 — Building Actions
### *(September 25 – October 25, 2026 — depend on Days 1–60 outcomes)*

**Action 1:** With IRB status resolved and collaborator hours confirmed, begin Canvas Step 1 for real: co-author the vetted treatment menu with Katlyn and Kindle (starting with the LRT entry, since Kindle can author it from primary authorship knowledge) and construct the first matched set of synthetic profiles for the bias audit.
**Deadline:** By Friday, October 9, 2026.

**Action 2:** Swap the real, clinician-authored menu into the already-built pipeline (from Days 1–30) in place of the structural test fixture, and run the constrained-selection-plus-discovery prompt against the first small batch of real profiles; log every prompt and output; confirm the on-menu compliance check behaves correctly on real content, not just the test menu.
**Deadline:** By Friday, October 23, 2026.

**Collaborator (named person):** Katlyn Nickels & Kindle Rising (menu authorship, active); a UArizona Research Development / grants office contact `[confirm named contact]` to identify the right funding mechanism (internal seed grant vs. external award) before drafting the full grant narrative.

**Resource needed:** Committed collaborator hours (confirmed Days 31–60); LLM API access; the pipeline and on-menu verification script (already built and tested in Days 1–30 — this horizon populates it with real content rather than building it from scratch); a first meeting with the grants/research-development office.

**Barrier:** Identifying the right funding mechanism and grant-writing timeline is a different skill and administrative process than the clinical-research design work done so far, and is easy to under-budget time for.
**Response:** Get on a UArizona Research Development office contact's calendar by Day 75 specifically to scope the funding-mechanism question, rather than letting it default to "figure it out after Day 90."

---

## WHAT WILL EXIST BY DAY 90

By Day 90, I will have: two SLP collaborators (Katlyn Nickels, Kindle Rising) with confirmed roles and real time commitments, an IRB determination on file, the first entries of a clinician-authored treatment menu, an initial batch of AI-drafted treatment plans logged and running through the on-menu compliance check, and a scoped path to a funding mechanism — the evidence base a grant proposal for this pilot needs.



# Task 4 — 90-Day AI Campus Champion Action Plan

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