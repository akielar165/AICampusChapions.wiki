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