# PLAN — ewing-info-translations

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

> **For families facing Ewing Sarcoma.** This project exists because a parent reading a diagnosis
> in a language they barely understand should not have to choose between a bad machine translation
> and nothing at all. Every decision below is made with that reader in mind. We move slowly and
> verify twice precisely *because* the stakes are a frightened family making sense of a rare
> childhood cancer. Speed is never a reason to ship an unreviewed clinical translation.

---

## Executive summary

`ewing-info-translations` is a Hee-Lee Oss good-deed project that translates **already-vetted, authoritative
patient-and-family education about Ewing Sarcoma** — sourced exclusively from credentialed bodies
(**NCI/PDQ, COG, ESMO, CCLG**, or the oncologist-and-advocate-reviewed Hee-Lee Oss `ewing-family-guide`) —
into **low-resource languages** for which trustworthy, accurate cancer information does not exist.
Ewing Sarcoma is a rare, aggressive bone/soft-tissue cancer of children and young adults; the people
who need this information are families in crisis, often newly diagnosed, frequently navigating care
in a country whose dominant language they do not read well.

This is a **HIGH risk-tier** project. It is patient-facing health content, and a single
mistranslated dose, negated instruction ("do **not** stop chemotherapy between cycles"), drug name,
or altered clinical meaning can cause real harm. The defining control of the project is therefore a
**dual blocking review gate**: no translation reaches a family until it has passed (1) a **qualified
medical translator** for the language pair, (2) an **independent back-translation QA** pass, (3)
**credentialed oncologist sign-off** confirming clinical accuracy in the target language, *and* (4)
**patient-advocate review** (an Ewing-community survivor/parent advocate) confirming comprehension,
cultural appropriateness, dignity, and the "not medical advice" framing. **Neither the oncologist nor
the advocate alone is sufficient; both sign-offs are mandatory and recorded before a deed is
"delivered."** This is the central, non-negotiable gate of the entire plan.

The work runs in the **donated lane**: a human runs their own coding agent interactively to draft
translations and supporting artifacts, then opens PRs; the Hee-Lee Oss CLI only prepares workspaces and
opens PRs. The CLI never invokes an agent and never runs headless.

Two further constraints are binding from the first commit:

- **Cancer guardrails (binding).** We use **only open-access / aggregate / de-identified** source
  material. **Controlled-access data (dbGaP, EGA, individual-level biobanks) and ANY identifiable
  patient data are out of scope.** Patient stories, photographs, or quotes are admitted only if fully
  de-identified, consented, and license-cleared. We **never** author new clinical content — we
  translate guidance that is *already* clinically authored and reviewed by an authoritative body.
- **No medical advice.** Every deliverable is education only, sourced to a vetted body, carries
  **provenance on every clinical assertion**, and displays — verbatim and reviewer-approved, in the
  target language — the label **"Informational, not medical advice; consult your care team."**

Honest status note: this is a fresh project. **No proposal file exists yet, no partner organization
is secured, and no oncologist / patient-advocate / medical-translator reviewers are engaged.** Until
they are, `verifiedNeed` is recorded as `false` on every delivery-dependent task, and Definition of
Shipped cannot be met. The plan is built so the partner-independent foundations (allow-list,
glossary, disclaimer library, review machinery, and one fully-reviewed pilot factsheet) can proceed
now, while every adoption/delivery task is explicitly gated and marked accordingly.

---

## Problem & beneficiaries

**Who is helped (directly).** Families, caregivers, and adolescent/young-adult (AYA) patients facing
Ewing Sarcoma whose primary language is "low-resource" — poorly served by commercial machine
translation and lacking professionally translated, authoritative cancer education. Concretely:
migrant and refugee families in high-income cancer-care systems, and families in low- and
middle-income countries (LMICs) where pediatric-oncology information exists, if at all, only in a few
pivot languages (English, French, Spanish, Arabic).

**Who is helped (ultimately).** A parent who can finally read *what their child's diagnosis means,
what the treatment will involve, what side effects to watch for, and what questions to ask the care
team* — in their own language, accurately, without being misled. Better-informed families ask better
questions, adhere to treatment more confidently, recognize warning signs sooner, and experience less
of the isolation that comes from not understanding what is happening to their child.

**The need.** Ewing Sarcoma is rare (~1 in a million; a few hundred new cases per year in a large
country), so even in well-resourced languages material is thin; in low-resource languages it is
typically **absent**. Generic machine translation of oncology text is unsafe: it mistranslates drug
names, dosing, units, negations, and preserved technical terms (e.g., the fusion `EWSR1::FLI1`,
regimen abbreviations like VDC/IE), and it carries no provenance and no clinical review. Families
left with MT output or nothing make consequential decisions on a foundation of error or fear. The
gap is **accurate, attributed, clinically-and-advocate-reviewed** translation that a hospital or
patient organization can actually hand to a family.

**Verified need: TO BE SECURED.** The *category* need is well-evidenced (rare cancer + low-resource
language = near-total information void). But a **specific requesting partner** (hospital pediatric-
oncology unit, childhood-cancer/sarcoma foundation, or patient organization), a **target language
set**, and a **priority document list** are **not yet secured.** Tasks are written so foundations can
be built without a partner; every delivery/adoption task is **blocked** until a partner, target
language, *and* a reviewer panel for that language are confirmed.

**Partner org: TO BE SECURED.** Candidate partner types: hospital pediatric-oncology / sarcoma units
serving migrant/refugee communities; national childhood-cancer parent foundations; sarcoma patient
organizations; Childhood Cancer International (CCI); World Child Cancer; St. Jude Global; SIOP
(International Society of Paediatric Oncology); and Translators without Borders / CLEAR Global (as a
combined translation-and-review partner). None is committed as of this draft.

---

## Goals and non-goals

**Goals**

- Stand up a **repeatable, safety-first pipeline** to translate vetted Ewing Sarcoma patient/family
  education into low-resource languages, with full provenance, license compliance, and a dual
  clinical + advocate review gate.
- Maintain a **per-source allow-list** of authoritative bodies recording, for each source, exact
  reuse/translation terms, required attribution, any mandatory non-endorsement notice, and the
  cancer-guardrail status (open-access / no identifiable patient data).
- Produce, per language pair, an **Ewing-specific clinical glossary** (drug names, regimens, fusion
  nomenclature, anatomy, side-effects, preserved terms, transliteration/units) and a **review
  checklist** so quality is consistent and auditable.
- Ship a **disclaimer / "not medical advice" library** translated and reviewer-approved per language.
- Guarantee **credentialed oncologist sign-off AND patient-advocate review** (the dual blocking gate)
  plus qualified medical-translator review and back-translation QA on **every** patient-facing
  translation before delivery (HIGH risk tier).
- Deliver translation sets that a partner hospital/organization **actually adopts and distributes to
  families**, with post-delivery comprehension and defect tracking.

**Non-goals**

- **Not** a general-purpose machine-translation service, chatbot, or website; we do not translate
  arbitrary user-submitted text on demand.
- **Not** original clinical authorship. We translate **already-vetted** guidance; we never write new
  medical advice, treatment recommendations, or dosing guidance. (Authoring such content would be a
  different, even higher-bar effort and is out of scope.)
- **Not** medical, diagnostic, dosing, or treatment advice to any individual; no triage, no symptom
  checkers, no dose calculators.
- **Not** relicensing or "freeing" copyrighted source material; we honor each source's terms.
- **Not** any use of **controlled-access** (dbGaP, EGA, individual-level biobanks) or **identifiable
  patient** data — out of scope, full stop.
- **Not** real-time interpreting, emergency-hotline, or live clinical-encounter translation.
- **Not** audio/video production, OCR of scanned PDFs, or complex-script DTP beyond what a delivery
  format requires (deferred to partner-driven future work).
- **Not** a fundraising, marketing, or for-profit vehicle for any sponsor.

---

## Success metrics (outcomes)

Outcome-based and beneficiary-centric. Baselines are ~0 (new project). **We explicitly do NOT count
"PRs merged," "words translated," or "documents drafted" as success** — only **reviewed, correctly-
licensed, clinically-and-advocate-approved material adopted by a beneficiary and understood by
families.** Outcome targets are for the first ~6 months after a partner is secured; interim
foundation metrics are tracked from M0/M1 so progress is visible *before* a partner exists.

**Outcome metrics (post-partner)**

| Metric | Baseline | Target | How measured |
|---|---|---|---|
| Reviewed translation sets **adopted by a partner** for distribution to families | 0 | ≥ 3 documents in ≥ 1 language | Partner written confirmation in PR/receipt |
| Low-resource **languages covered** end-to-end (allow-list → full review gate → delivered) | 0 | ≥ 2 | Project registry |
| Translations passing the **full review gate (medical translator + back-translation + oncologist + advocate)** on first or second pass | n/a | ≥ 90% (**effective from M1**) | Review-record outcomes |
| **License/attribution/disclaimer compliance** of delivered artifacts | n/a | 100% (hard gate; automated from M1, manual + structural check in M0) | License-check task / CI per deliverable |
| **Critical clinical defects** found *after* delivery (wrong drug/dose/unit/negation, or altered clinical meaning) | n/a | **0** | Post-delivery defect log + partner clinician feedback |
| **Family comprehension** of delivered material (advocate-run check with real target-language readers) | n/a | Positive / "understood" from ≥ 1 partner cohort | Comprehension-check protocol (M1) |
| Both **dual-gate sign-offs (oncologist + advocate) present** on shipped patient-facing deliverables | n/a | 100% (hard gate) | Review ledger / governance log |
| Partner-reported **usefulness** | n/a | Positive from ≥ 1 partner | Partner feedback |

**Interim foundation metrics (M0/M1, partner-independent)**

| Metric | Baseline | Target | How measured |
|---|---|---|---|
| Vetted sources **verified** and recorded on the allow-list (with guardrail + license status) | 0 | ≥ 3 by end of M0 | Allow-list entries with `verifiedBy`/`verifiedDate` |
| Ewing-specific glossary **terms** captured (per language pair) | 0 | ≥ 40 per pair | Glossary entry count |
| Reviewers **engaged** per active language pair | 0 | ≥ 1 credentialed oncologist + ≥ 1 patient advocate + ≥ 1 medical translator, by end of M1 | Reviewer roster/ledger |
| **Cycle time** per factsheet (draft → translator → back-translation → oncologist → advocate → license-clear) | n/a | Tracked; trend down | Timestamps on PR/review artifacts |

**Denominator & sample rule for the "≥ 90% pass" rate.** The denominator is **every patient-facing
translation deliverable that reaches the full review gate** (counted once per deliverable); a
deliverable "passes" if it earns complete dual sign-off on its **first or second** pass. The rate is
reported **only once the denominator is ≥ 10** reviewed deliverables; below that we report the raw
count (e.g., "7/8 passed") to avoid small-sample noise.

---

## Scope

**Definition — "low-resource language" (objective).** A target language qualifies if it meets **at
least two** of: (a) it is **absent or below a usable quality threshold on a named MT benchmark** (we
use **FLORES-200** as the reference; a language not in FLORES-200, or scoring poorly there,
qualifies); (b) it has a **large speaker base relative to available authoritative *cancer* material**
(flagging languages with little/no professionally translated oncology education); and (c)
**professional translated pediatric-oncology material is scarce or absent.** **Reviewer availability
is a hard precondition, not a qualifier**: we only schedule a language for which a credentialed
oncologist (reading the language or paired with a medical translator), a patient advocate, and a
medical translator can all be sourced.

**Prioritization rule.** Among qualifying languages, prioritize: (1) a **secured partner's** stated
target language; (2) largest **affected family population** with the **weakest existing material**;
(3) **reviewer panel already available** (oncologist + advocate + translator); (4) **source documents
already allow-listed and translation-permitted** for that topic. Ties break toward the language that
reuses existing glossary work.

**In scope**
- Source **allow-list** of authoritative bodies (NCI/PDQ, COG, ESMO, CCLG, Hee-Lee Oss `ewing-family-guide`)
  with per-source license terms, attribution strings, non-endorsement notices, and cancer-guardrail
  status.
- Translation of **specific vetted Ewing factsheets/guides** into named target languages, decomposed
  per *document × language*.
- Per-language-pair **Ewing clinical glossary** (preserved terms, drug/regimen names, fusion
  nomenclature, units, transliteration rules).
- **Disclaimer / "not medical advice" library** translated and reviewer-approved per language.
- **Review machinery**: medical-translator + back-translation + oncologist + advocate checklists and
  handoff templates; all sign-offs recorded in the PR.
- **License/attribution/disclaimer verification** per source and per deliverable; **provenance** on
  every assertion.
- Delivery packaging: source reference, translation, glossary refs, provenance, attribution +
  non-endorsement + disclaimer, and the four-part review sign-off.

**Out of scope**
- Translating sources **not** on the allow-list, or whose translation/derivative license is
  unverified or incompatible.
- **Authoring** new clinical/medical content or altering the meaning of source guidance.
- **Controlled-access or identifiable patient data** of any kind (dbGaP, EGA, biobanks, patient
  records, non-de-identified stories/images).
- Any individualized medical/dosing/treatment advice; symptom checkers; dose calculators.
- Real-time interpreting, hotlines, or live clinical-encounter translation.
- Audio/video, OCR of scanned PDFs, complex-script typesetting beyond Unicode plain text / simple
  formats unless a partner requires it (then scoped as future work).
- Hosting a public website or self-serve translation portal.
- Languages where **no complete reviewer panel** (oncologist + advocate + translator) can be sourced —
  we will not ship unreviewed pediatric-cancer translations.

---

## Solution approach & architecture

This is primarily a **content/data pipeline** project (deliverables are translations + supporting
data artifacts) with light tooling, riding existing Hee-Lee Oss donated-lane mechanics (CLI prepares
workspace, human runs agent, PR opened, human/expert review gates "done").

**Pipeline (per document × language) — safety-ordered**

1. **Select & verify source.** Confirm the document is on the allow-list, is from an authoritative
   body, and is **already clinically authored/reviewed**. Re-verify the source's current license +
   translation/derivative permission + required attribution/non-endorsement notice. Confirm
   cancer-guardrail status (open-access; no identifiable patient data). Record provenance (URL,
   version/date, retrieval date, license snapshot + hash).
2. **License BLOCKING prerequisite.** Translation/derivative permission and exact attribution +
   disclaimer wording must be **confirmed and recorded** on the source entry *before drafting* (hard
   gate — see Data, licensing & compliance).
3. **Draft translation.** Agent drafts using the language-pair **glossary**, preserving drug names,
   regimens, dosing/units, negations, and listed clinical terms verbatim/as specified, and applying
   the **"no new assertions" rule** (translation must not add, remove, or alter clinical meaning).
4. **Agent self-check.** Run the reviewer checklist as a first pass and **emit explicit `UNCERTAIN:`
   flags** (see Quality gates); copy them into `review.yaml`.
5. **Qualified medical-translator review.** A medical translator for the pair verifies linguistic +
   terminology accuracy and completes the checklist.
6. **Back-translation QA.** An **independent** back-translation is produced and **diffed against the
   source**; any clinical-meaning drift is flagged and resolved before clinical review.
7. **Credentialed oncologist sign-off (BLOCKING).** A credentialed oncologist (pediatric/sarcoma
   background preferred; reading the target language or working from the back-translation + translator
   notes) confirms clinical accuracy and safety and records sign-off.
8. **Patient-advocate review (BLOCKING).** An Ewing-community advocate (survivor/parent) confirms
   comprehension, plain-language readability, cultural appropriateness, dignity/grief-sensitivity, and
   the "not medical advice" framing, and records sign-off.
9. **License & attribution check.** Confirm attribution + non-endorsement + verbatim disclaimer
   present and correct; confirm output license compatible with the source.
10. **Package & deliver.** Assemble the delivery bundle, hand to the partner, record **adoption** and
    schedule the post-delivery comprehension/defect check.

> Steps 5–8 are the **dual blocking review gate**. A deliverable cannot be marked `delivered`/`done`
> unless **all four** (translator, back-translation, oncologist, advocate) are complete and recorded.

**Artifacts / data model**
- `sources/allow-list.yaml` — entries: `{ id, body, name, url, version, retrievedDate, licenseName,
  licenseUrl, translationPermitted, derivativesPermitted, attributionTemplate, nonEndorsementNotice,
  disclaimerRequired, disclaimerText, openAccess, noIdentifiablePatientData, snapshotHash,
  snapshotArchiveUrl, lastVerified, validUntil, verifiedBy, verifiedDate, status, notes }`.
- `glossaries/<src>-<tgt>.yaml` — `{ term, translation|preserve, category(drug|regimen|fusion|anatomy|sideEffect|unit|other), notes }` + transliteration/unit conventions.
- `disclaimers/<lang>.yaml` — translated, reviewer-approved "not medical advice; consult your care
  team" + non-endorsement notice, with the approving reviewers recorded.
- `translations/<doc>/<lang>/` — `source-ref.yaml`, `translation.md`, `provenance.yaml`,
  `attribution.txt` (attribution + non-endorsement + disclaimer), `review.yaml` (checklists,
  back-translation reference, `agentFlags`, and the four sign-offs).
- `templates/{translator-checklist,backtranslation-qa,oncologist-checklist,advocate-checklist,handoff}.md`.

**Formats.** UTF-8 throughout; Markdown/plain text canonical; YAML for metadata. Partner-specific
export formats added only on request.

**Content schemas & CI validation.** Content artifacts get JSON Schemas in
`packages/schema/src/schemas.ts` (AJV / draft-07) — `allowListSchema`, `glossarySchema`,
`disclaimerSchema`, `provenanceSchema`, `reviewSchema` — compiled and exposed via `validate.ts` like
`taskSchema`. A structural-check script (`tooling-001`) parses the YAML artifacts to JSON and
validates them in `pnpm test`, so **CI fails on any malformed/non-conformant content file**, and on a
patient-facing deliverable **missing any of the four sign-offs, the disclaimer, or provenance**.

**Key decisions**
- **Vetted source only, never authored.** We translate authoritative, already-clinically-reviewed
  material; the source itself must be on the allow-list and clinically reviewed upstream.
- **Dual blocking gate, encoded as data.** The four sign-offs are structured fields the CI gate and
  license gate can check, not prose in a PR description.
- **License-as-data + output license follows source.** Licensing is structured, checkable data;
  output license inherits source terms (no blanket relicense). Project *code/tooling* is MIT; that
  does **not** extend to translated content.
- **Provenance on every assertion + "no new assertions."** Each clinical claim maps to a source
  claim; nothing is added. Back-translation diff enforces meaning preservation.
- **No partner/patient data ingestion** — only public, allow-listed, open-access sources.

---

## Data, licensing & compliance

**THIS SECTION LEADS WITH THE CANCER GUARDRAILS. They are binding and override convenience. When any
term is unclear, we do not translate.**

### Cancer guardrails (binding, first)

1. **Open-access / aggregate / de-identified data ONLY.** Sources must be publicly available patient/
   family education from authoritative bodies. **Controlled-access data (dbGaP, EGA, individual-level
   biobanks) and ANY identifiable patient data are OUT OF SCOPE** — we do not access, ingest,
   reference, or translate them.
2. **No identifiable patients.** Patient stories, quotes, photographs, or case vignettes are admitted
   **only** if fully **de-identified, consented, and license-permitted**; otherwise excluded. The
   allow-list records `noIdentifiablePatientData: true` per entry, and the structural check rejects a
   source not so marked.
3. **Per-source license verification.** Every source's reuse/translation terms are **verified and
   recorded before use.** Some authoritative material is non-commercial or no-derivatives without
   permission; if translation/derivatives are not clearly permitted, we obtain written permission or
   **do not translate.**
4. **No medical advice; education only.** Every deliverable is sourced to a vetted body, labeled
   **"Informational, not medical advice; consult your care team"** (verbatim, target-language,
   reviewer-approved), and **never** provides individualized medical/dosing/treatment guidance.
5. **Provenance on every assertion.** Each clinical claim in a deliverable maps, in `provenance.yaml`,
   to the corresponding claim in the vetted source. The **"no new assertions" rule** forbids adding,
   removing, or altering clinical meaning; back-translation diff is the enforcement mechanism.
6. **We never author clinical content.** Only authoritative, already-reviewed source material is
   translated.

### Sources & licenses (per-source allow-list)

Only allow-listed sources may be translated; each must have terms **verified and recorded**:

- **NCI / PDQ (US National Cancer Institute).** NCI patient/PDQ content is generally a **U.S.
  government work / public domain**, but PDQ carries **specific reproduction and attribution
  guidance** and requires a **non-endorsement notice** on derivatives/translations (that NCI did not
  produce the translation and does not endorse it). Record exact attribution + notice; verify per
  document (embedded third-party figures may be separately copyrighted).
- **COG (Children's Oncology Group).** Family handbooks/materials are typically **copyrighted**; reuse
  and translation terms vary and usually require **written permission**. Do not assume reuse is
  permitted; verify and obtain permission.
- **ESMO (European Society for Medical Oncology).** ESMO Patient Guides (incl. sarcoma) are free to
  read; **translation/derivative terms must be verified** and often require permission. Record exact
  terms.
- **CCLG (Children's Cancer and Leukaemia Group, UK).** Patient information is **copyrighted**;
  translation requires **permission**. Verify per document.
- **Hee-Lee Oss `ewing-family-guide` (sibling project).** Once shipped, it is **oncologist-and-advocate
  reviewed** and intended to carry a **clean, translation-friendly license (CC-BY-4.0)** — the
  **preferred clean-license source** for this project (no third-party permission friction). See
  Dependencies for sequencing.

For **each** source we record: canonical URL, version/date, retrieval date, license name + URL,
**snapshot of the license/source text**, translation-permitted + derivatives-permitted flags, the
required attribution string, any non-endorsement notice, the open-access + no-identifiable-data flags,
and `lastVerified`/`validUntil`.

**Snapshot integrity (hash/archive-based).** The license snapshot is the captured license/source text
stored as a committed archive copy plus a recorded **SHA-256 hash** and, where possible, a web-archive
(Wayback) URL. A **source-change watcher** (M0 minimal manual/scripted re-fetch; M1 automated)
re-fetches each allow-listed source, recomputes the hash, and **flags drift** for re-verification
before further translation or delivery.

**Staleness is fail-safe, not best-effort.** Cancer guidance changes (new agents, trial results,
side-effect management). Each source carries `lastVerified` + `validUntil` (per-source review
interval). A translation whose backing source is **past `validUntil` or has drifted** is **not served
as current**: it is auto-flagged/withheld and routed to re-verification, and **cannot return to
service until re-verified and re-signed-off** (oncologist + advocate), which writes fresh dates. This
makes "the source changed and our translation silently went stale" a visible, gated event.

**BLOCKING prerequisite for the first translation.** Before `translate-001` may start, the
maintainer/license reviewer must have **confirmed in writing on the chosen source's allow-list entry**:
(a) the source's terms **permit translation/derivative works**, (b) the **exact attribution +
non-endorsement wording**, and (c) the **exact disclaimer wording** required. This is a **hard gate,
not an open question** — if any is unconfirmed, that document is **not** translated and a different
allow-listed, translation-permitted source is selected.

**Provenance model.** Every deliverable ships `provenance.yaml` linking it to its source entry +
version + retrieval date + glossary version + translator (agent + human) + back-translation reference
+ oncologist sign-off + advocate sign-off. Provenance is non-optional and part of the license gate.

**Output licensing.** Translated content is released under a license **compatible with the source**
(e.g., NCI public-domain-derived → permissive + required attribution + non-endorsement notice +
disclaimer; `ewing-family-guide` → CC-BY-4.0 + disclaimer; copyrighted COG/CCLG/ESMO → **only** under
the permission obtained, often non-commercial/no-relicense). Where a source forbids derivatives, we
obtain permission or do not translate. **Project tooling/code is MIT**; that does not extend to
translated content.

**Privacy / PII.** Sources are public education; we ingest **no personal data** and collect no
end-reader data. Comprehension checks (M1+) are **aggregate and de-identified** — no participant PII
is stored. Partner and reviewer contact details are handled out-of-band and never committed.

**Attribution requirements.** Every deliverable includes the source attribution string, the required
non-endorsement notice, and the verbatim disclaimer, in the target language (and a pivot language
where a partner requires it).

---

## Quality, review & risk gates

**THIS SECTION LEADS WITH THE CANCER GUARDRAILS AND THE BLOCKING GATE.**

**Risk tier: HIGH.** Per `docs/good-deed-definition.md`, health content requires **credentialed
expert sign-off before merge**. All patient-facing translation, glossary, and disclaimer tasks are
**high**; pure tooling/process tasks are low–medium. Because the audience is families facing a
childhood cancer, the bar is the strictest in the portfolio.

### The dual blocking review gate (non-negotiable)

**No patient-facing translation ships until ALL of the following are complete and recorded:**

1. **Qualified medical-translator review** — accuracy, terminology, glossary adherence, negations,
   drug/regimen names, units; checklist completed.
2. **Independent back-translation QA** — an independent back-translation diffed against the source;
   any clinical-meaning drift resolved.
3. **Credentialed oncologist sign-off (BLOCKING)** — clinical accuracy/safety confirmed; recorded in
   the PR and the review ledger.
4. **Patient-advocate review (BLOCKING)** — comprehension, plain-language, cultural appropriateness,
   dignity/grief-sensitivity, and "not medical advice" framing confirmed; recorded.

**Neither the oncologist nor the advocate sign-off alone is sufficient — both are mandatory.** A
deliverable missing any of the four is **not** `delivered`/`done`. This is enforced structurally:
`review.yaml` must contain all four sign-offs (with reviewer identity, version-scoped to the exact
content version, and COI declaration) or the CI structural check fails.

### Additional required gates before "done"

5. **Agent self-check** with operationalized **uncertainty flags** (below) — first pass, not
   sufficient alone.
6. **License & attribution check** — translation permission + attribution + non-endorsement +
   verbatim disclaimer + compatible output license + complete provenance.
7. **CI green** for code/tooling and for structural checks on content/metadata files.
8. **Maintainer approval** of the PR.

**Reviewer independence & conflict of interest.** Reviewers are **independent of the drafting step**
(the human who ran the drafting agent may not also be a sign-off reviewer for that deliverable). Each
reviewer records a **COI declaration**. Sign-off is **version-scoped** — it attaches to a specific
content version and does **not** carry forward to edits, which require re-sign-off (dovetails with the
staleness model).

**Agent uncertainty self-check (operationalized).** The drafting agent emits explicit flags of the
form `UNCERTAIN: <location> | <type: term|drug|dose|unit|negation|cultural|ambiguous-source> | <note>`
for any passage it is unsure about. These are copied into `review.yaml` as `agentFlags`. **No sign-off
may be recorded while any flag is unresolved**: each must be `resolved` (with adjudication) or
`accepted-as-is` with reasoning.

**Disagreement / conflict resolution.** If reviewers disagree, the deliverable **cannot ship** until
resolved. Resolution order: (1) reconcile against the source + glossary, recording rationale; (2)
**the oncologist holds a clinical-safety veto** (a maintainer cannot override "clinically unsafe"),
and **the advocate holds a comprehension/dignity veto** (cannot override "families will not
understand this" or "this is harmful in tone"); (3) when in doubt, the **more conservative reading
wins** and the disputed passage is held back. Escalation goes to a second credentialed reviewer /
Hee-Lee Oss governance. All recorded in `review.yaml`.

**Definition of Shipped (project-specific).** A translation set is *shipped* only when: acceptance
criteria met **and** medical-translator + back-translation + **oncologist + advocate** sign-offs all
recorded **and** license/attribution/non-endorsement/disclaimer verified **and** provenance complete
**and** CI green **and** the set is **delivered to and adopted by the requesting partner for
distribution to families.** Merged-but-not-adopted is **not** shipped.

---

## Roadmap & milestones

Phased: review machinery + license/guardrail foundations first; one fully-gated pilot factsheet
next; partner adoption last and gated on a secured partner **and** a complete reviewer panel.

**M0 — Foundation & cold-start (no partner required).**
*Goal:* stand up the allow-list / glossary / disclaimer / review machinery and prove the **full
review gate** on one vetted factsheet into one language, end-to-end except final adoption.
*Exit criteria:* allow-list with ≥ 3 verified vetted sources (each with guardrail status, license
terms, snapshot hash/archive, and a minimal re-fetch check); review checklists + handoff templates
(translator, back-translation, oncologist, advocate) merged; one language-pair Ewing glossary started
(≥ 40 terms); disclaimer library entry for the target language drafted and reviewer-approved; the
first translation's **BLOCKING license prerequisite confirmed** (translation permission + exact
attribution/non-endorsement/disclaimer wording) **before drafting**; **one vetted Ewing factsheet
translated into one target language with the complete dual gate** (translator + back-translation +
oncologist + advocate) and a passing license/attribution check (delivery deferred to M2). Content JSON
schemas + structural CI check (fails if any of the four sign-offs, the disclaimer, or provenance is
absent/malformed) green. `verifiedNeed` honestly `false`. The 100% / ≥90% metrics are **effective
from M1** (M0 verifies the first deliverable manually + structural check). *Note: M0 requires at least
one oncologist + one advocate + one translator for the pilot language; if a panel cannot be sourced,
M0's pilot translation cannot complete and the project holds at foundations.*

**M1 — Repeatability & reviewer network.**
*Goal:* make the pipeline repeatable and build the reviewer panels.
*Exit criteria:* documented reviewer-qualification criteria (oncologist credentials, advocate
criteria, medical-translator competence, independence, back-translation, conflict resolution,
staleness re-sign-off); ≥ 1 credentialed oncologist + ≥ 1 patient advocate + ≥ 1 medical translator
engaged per active pair (or a partner such as TWB/CLEAR Global + a childhood-cancer org); glossary +
checklists generalized to ≥ 2 language pairs; **license-check tooling enforced in CI** and **automated
source-change/staleness watcher operating**; comprehension-check protocol defined; a second factsheet
translated through the full gate; pipeline runbook merged. **Steward named** (prerequisite for M2).
*Dependency:* reviewer sourcing.

**M2 — First partner delivery (needs partner).**
*Goal:* deliver an adopted translation set to families.
*Exit criteria:* a partner secured (`verifiedNeed = true`); target language + priority document list
agreed; reviewer panel for the language confirmed; **≥ 1 fully-reviewed, correctly-licensed
translation set delivered and confirmed adopted** by the partner. First true Definition of Shipped.
*Dependency:* M0/M1 + partner.

**M3 — Scale program.**
*Goal:* scale to multiple documents/languages with sustained quality and tracked outcomes.
*Exit criteria:* ≥ 3 documents across ≥ 2 languages adopted; reviewer rotation (oncologist/advocate/
translator pools); outcome tracking (post-delivery defect + comprehension + usefulness) operating;
staleness re-sign-off cadence in force; sustainability/maintenance owner named.

Dependencies flow M0 → M1 → M2 → M3. The **reviewer-panel decision gates everything patient-facing**:
no language proceeds without a complete oncologist + advocate + translator panel.

---

## Work breakdown

The itemized, sized backlog lives in **[TASKS.md](./TASKS.md)**, organized by milestones M0–M3 plus a
Backlog/future section. Each task maps to a Hee-Lee Oss Task JSON (schema in
`packages/schema/src/schemas.ts`) with id, type, lane, risk tier, deliverable, acceptance criteria,
and license fields. M0 tasks are partner-independent foundations; M2+ tasks are gated on a secured
partner and a complete reviewer panel and are marked `verifiedNeed: false` until then. All
patient-facing tasks (translation/glossary/disclaimer) are `riskTier: high`.

---

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD (acting).** Accepts/sequences tasks, approves PRs, owns allow-list
  integrity and the license/guardrail gates. Acts as interim license/compliance reviewer until a
  dedicated one is named. **Cannot override an oncologist clinical-safety veto or an advocate
  comprehension/dignity veto.**
- **Credentialed oncologist reviewers (HIGH tier): TO BE SECURED** — pediatric/sarcoma-oncology
  background preferred; sign off clinical accuracy of every patient-facing translation (reading the
  language or working from back-translation + translator notes). Tracked in a reviewers ledger with
  credentials + consent; sign-off version-scoped; recuse on COI.
- **Patient-advocate reviewers (HIGH tier): TO BE SECURED** — Ewing-community survivors/parents;
  confirm comprehension, cultural appropriateness, dignity, and not-advice framing.
- **Qualified medical translators (per pair): TO BE SECURED** — native/near-native target language +
  medical-translation competence; draft-independent review + back-translation.
- **License/compliance reviewer** — may be the maintainer initially; verifies per-source terms,
  guardrail status, and per-deliverable attribution/non-endorsement/disclaimer.
- **Steward (last-mile owner): TBD — named by end of M1** (acting maintainer holds interim). Owns the
  partner relationship and confirms **adoption** and comprehension follow-up. Naming a steward is a
  **prerequisite for M2**.
- **Partner / requestor: TO BE SECURED** — hospital unit / childhood-cancer or sarcoma org defining
  language + document priorities and confirming adoption.
- **Community / board:** edge cases, output-license-per-source-family decisions, and any guardrail
  question go through Hee-Lee Oss governance.

---

## Dependencies & integrations

- **Hee-Lee Oss donated lane:** `packages/cli` (workspace prep + PR), `packages/core`, `packages/schema`
  (Task + content schemas). No funded-lane / API-key execution in this project.
- **Authoritative source bodies:** NCI/PDQ, COG, ESMO, CCLG (read-only retrieval + per-source license
  verification + permission where required).
- **Sibling Hee-Lee Oss project `ewing-family-guide`:** the **preferred clean-license source** once it
  ships (oncologist + advocate reviewed, intended CC-BY-4.0). **Sequencing note:** this project can
  start on authoritative-body sources now, but the cleanest translation throughput comes after
  `ewing-family-guide` ships; coordinate roadmaps.
- **Reviewer/translation partners:** credentialed oncologists, Ewing-community advocates, medical
  translators, and/or Translators without Borders / CLEAR Global — **external, not yet secured.**
- **Partner organization** (hospital/foundation/patient org) for requirements + adoption — **not yet
  secured.**
- **Terminology references** (e.g., ICD-O, MedDRA, WHO drug names) per language, subject to their own
  licenses.

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Mistranslation of clinical content (drug/dose/unit/negation) or altered meaning harms a family | Medium | Critical | Glossary-driven drafting; "no new assertions" rule; mandatory medical-translator + back-translation diff + **oncologist + advocate** dual blocking gate; post-delivery defect log | Reviewers / Maintainer |
| Shipping without complete dual gate (oncologist or advocate missing) | Low | Critical | Four sign-offs are structured fields; CI structural check **fails** if any is absent; Definition of Shipped requires all four | Maintainer |
| Use of controlled-access or identifiable patient data | Low | Critical | Allow-list flags `openAccess`/`noIdentifiablePatientData`; structural check rejects unmarked sources; explicit non-goal; de-identification + consent required for any story/image | License reviewer / Maintainer |
| License violation — translating without permission, omitting attribution/non-endorsement/disclaimer | Medium | High | Per-source allow-list with verified terms; BLOCKING license prereq before first translation; per-deliverable license gate; "if unclear, don't translate" | License reviewer / Maintainer |
| No complete reviewer panel for a target language | High | High | Don't ship unreviewed; partner with childhood-cancer orgs + TWB/CLEAR Global; only schedule languages with a full panel | Steward / Maintainer |
| No partner secured → nothing reaches "shipped" | High | High | M0/M1 build partner-independent value; **dated outreach plan** + **pause/pivot decision rule** (below); `verifiedNeed=false` until secured | Acting maintainer → Steward |
| Source content updated/retracted after translation (new drug, trial result) | Medium | High | Version + retrieval date in provenance; **runtime staleness fail-safe** (`lastVerified`/`validUntil` auto-flag/withhold + re-sign-off); source-change watcher | Maintainer / Reviewers |
| Scope creep into authoring new clinical advice (even higher bar) | Medium | Critical | Explicit non-goal; reject such tasks; translate only already-vetted content | Maintainer |
| Cultural insensitivity / grief-handling missteps for families in crisis | Medium | High | Patient-advocate review with dignity/grief-sensitivity checklist; advocate veto | Advocate / Reviewers |
| Agent overconfidence / unflagged uncertainty | Medium | High | Operationalized `UNCERTAIN:` flags into `review.yaml`; unresolved flags **block** sign-off; agent output treated as draft only | Reviewers |
| False reassurance / readers treating education as advice | Medium | High | Verbatim "not medical advice; consult your care team" label, reviewer-approved, on every deliverable; advocate confirms framing | Reviewers / Maintainer |

**Pause/pivot decision rule.** If **no partner is secured by the end of M1** (foundations complete),
the program **pauses new translation work** and the maintainer makes an explicit **go / pivot / hold**
decision (e.g., hand the reviewed pilot + machinery to a childhood-cancer org as a reference deed, or
hold until a partner appears) rather than drafting clinical translations no one has committed to
distribute.

---

## Security & privacy

- **Threat surface** is small: public source ingestion + text artifacts in a public repo. Main risks
  are **integrity** (wrong/tampered/outdated source, mistranslation), **license/guardrail compliance**,
  and **inadvertent inclusion of identifiable patient data** — not data exfiltration.
- **No secrets** in the normal flow (donated lane; no API keys/escrow). Per CLAUDE.md, never write
  secrets/tokens into logs, receipts, or committed files.
- **PII / patient data**: none ingested; **controlled-access and identifiable patient data are out of
  scope**; comprehension-check data is aggregate + de-identified; partner/reviewer contacts kept
  out-of-band and uncommitted.
- **Abuse/misuse prevention**: refusal guardrails apply — refuse tasks that would inject
  misinformation, give unqualified medical advice, use prohibited data, primarily benefit a for-profit,
  or violate a source license/privacy. Source authenticity/currency verification is part of every
  translation task.
- **Supply-chain / integrity**: pin source URLs + version/date; **hash/archive** the license + source
  snapshot; run the source-change/staleness watcher (M0 minimal, M1 automated).

---

## Sustainability & maintenance

- **After delivery**, the maintainer + steward keep the allow-list, glossaries, and disclaimer library
  current and **re-verify sources** when upstream guidance changes. Reviewer **rotation** (M1/M3)
  across oncologist/advocate/translator pools avoids single-person dependence — important for a HIGH
  project where a sole reviewer is a single point of failure.
- **Staleness enforced at runtime**: `lastVerified`/`validUntil` drives auto-flag/withhold; stale
  content cannot keep serving as current and requires re-sign-off (oncologist + advocate) to return.
- **Outcome tracking** continues post-delivery: per delivered set, an adoption status, a critical-
  defect log (target 0), a comprehension-check result, and partner usefulness feedback. Outcomes — not
  merge counts — are the maintained metrics.
- **Decommissioning**: if a source's license changes to forbid reuse, or its guidance is superseded,
  affected deliverables are flagged and, if needed, withdrawn; provenance makes impact assessment
  possible.

---

## Open questions

1. **Partner:** which hospital/foundation/patient org is the first requestor, and what are their
   target language(s) and priority documents? (Blocks M2 and `verifiedNeed=true`.) **Outreach plan
   (concrete):** target types — hospital pediatric-oncology/sarcoma units serving migrant/refugee
   families, national childhood-cancer parent foundations, sarcoma patient orgs, CCI, World Child
   Cancer, St. Jude Global, SIOP, and TWB/CLEAR Global (combined translation+review). **Owner:** acting
   maintainer until a Steward is named (end of M1). **Timeline:** begin outreach in parallel with M0;
   aim for ≥ 3 serious conversations by end of M1; a signed first partner during M2 sourcing. **Pause
   point** per the decision rule above.
2. **Reviewer sourcing:** recruit individual oncologists/advocates/translators, or partner with a
   childhood-cancer network + TWB/CLEAR Global? Formal qualification criteria? Compensation model
   (volunteer vs. a future funded lane for review hours with a hard budget cap) without compromising
   independence?
3. **Output license per source family:** confirm the exact compatible output license + attribution +
   non-endorsement + disclaimer wording for **NCI/PDQ (public-domain-derived)** vs. **COG/CCLG/ESMO
   (permission-required)**. (The first source's translation permission + exact wording is **not** an
   open question — it is a **blocking prerequisite** of `translate-001`.)
4. **`ewing-family-guide` sequencing:** translate authoritative-body sources now, or wait for the
   clean-license sibling source? (Plan supports both; coordinate roadmaps.)
5. **Delivery formats / scripts:** what formats and (complex) scripts do partners actually need (plain
   Markdown vs. print layout, RTL/complex-script rendering)?
6. **Comprehension testing ethics:** how to run family-comprehension checks respectfully and de-
   identified, given the population is families in crisis (advocate-led; aggregate only)?
7. **Funded lane?** Donated by default; ever want metered drafting under escrow for surge demand?
   (Out of scope for v0.1.)

---

## References

- `C:\code\hee-lee-oss\CLAUDE.md` — Hee-Lee Oss work rules, lanes, quality bar, refusal guardrails.
- `C:\code\hee-lee-oss\docs\good-deed-definition.md` — good-deed criteria and risk tiers.
- `C:\code\hee-lee-oss\packages\schema\src\schemas.ts` — Task JSON schema.
- `C:\code\hee-lee-oss\planning\ROADMAP.md` — portfolio + Track 8 cancer guardrails.
- Sibling Hee-Lee Oss plans for house style: `planning/projects/vital-info-translations/{PLAN,TASKS}.md`
  (translation pipeline) and `planning/projects/public-official-guide/{PLAN,TASKS}.md` (HIGH-tier
  expert-gating).
- Sibling source project: `ewing-family-guide` (preferred clean-license source once shipped).
- NCI/PDQ reproduction & attribution guidance; COG, ESMO, CCLG patient-material reuse/translation
  terms (verify current terms per publication).
- FLORES-200 (low-resource-language reference); Translators without Borders / CLEAR Global (candidate
  translation+review partner).

---

## Appendix A — Improvements applied

The following 25 specific improvements were applied to this plan (not merely proposed). Each is
already reflected in the sections above.

1. **Dual blocking gate made explicit and structural.** Oncologist **and** patient-advocate sign-off
   are both mandatory, version-scoped, recorded in `review.yaml`, and enforced by the CI structural
   check; neither alone suffices. (Exec summary, Solution, Quality gates.)
2. **Medical-translator review + independent back-translation QA promoted to mandatory** (not
   optional) for every patient-facing translation, given clinical risk. (Pipeline steps 5–6, Quality.)
3. **"No new assertions" rule** added — translation must not add/remove/alter clinical meaning;
   enforced by back-translation diff against source. (Data §5, Solution.)
4. **Provenance-on-every-assertion operationalized** — `provenance.yaml` maps each clinical claim to
   the source claim; no orphan claims. (Data, Solution.)
5. **Cancer data guardrails encoded as data** — `openAccess` / `noIdentifiablePatientData` flags on
   each allow-list entry; structural check rejects unmarked sources. (Data §1–2.)
6. **Vetted-source-only rule** — we translate authoritative, already-clinically-reviewed material
   (NCI/PDQ, COG, ESMO, CCLG, or the reviewed `ewing-family-guide`); never author clinical content.
7. **Runtime staleness fail-safe** (`lastVerified`/`validUntil`) — outdated cancer info auto-flagged/
   withheld and requires oncologist+advocate re-sign-off to return. (Data, Sustainability.)
8. **BLOCKING license prerequisite** before the first translation (translation permission + exact
   attribution/non-endorsement/disclaimer wording). (Data, TASKS `license-000`.)
9. **Output license follows source**, with explicit per-family handling (NCI public-domain-derived vs.
   permission-required COG/CCLG/ESMO); never relicense. (Data.)
10. **Disclaimer library** — "Informational, not medical advice; consult your care team" translated and
    reviewer-approved per language, displayed verbatim. (Solution, TASKS `disclaimer-001`.)
11. **Reviewer independence + COI declarations**; the drafting human may not be a sign-off reviewer.
    (Quality.)
12. **Agent `UNCERTAIN:` flags** captured into `review.yaml`; unresolved flags block sign-off, with a
    cancer-specific type set (drug|dose|unit|negation|…). (Quality.)
13. **Plain-language + advocate-run comprehension check** with real target-language readers, run
    aggregate/de-identified. (Metrics, TASKS `readability-001`.)
14. **Dignity / grief-sensitivity review** by the patient advocate — the audience is families in
    crisis. (Quality, Risks.)
15. **Honest `verifiedNeed=false`** until partner; **dated outreach plan + pause/pivot decision rule.**
    (Problem, Open questions, Risks.)
16. **Interim foundation metrics** so progress is visible before a partner exists. (Metrics.)
17. **Denominator/sample rule** for the ≥90% pass-rate (report raw count until n≥10). (Metrics.)
18. **Content JSON schemas + CI structural check** (fails if any of the four sign-offs, the disclaimer,
    or provenance is missing); license tooling automated from M1. (Solution, Roadmap.)
19. **Source-change watcher** (hash-diff) — M0 minimal, M1 automated. (Data, TASKS.)
20. **Reviewers ledger** with credentials + consent + **version-scoped** sign-off that does not carry
    to edits. (Governance, Quality.)
21. **Disagreement resolution with explicit vetoes** — oncologist holds the clinical-safety veto, the
    advocate holds the comprehension/dignity veto, conservative reading wins. (Quality.)
22. **Sharper out-of-scope** — no authoring, no controlled-access/identifiable data, no dose
    calculators/symptom checkers, no real-time interpreting, no AV/OCR. (Scope, Non-goals.)
23. **Objective "low-resource language" definition** (FLORES-200 + cancer-material scarcity) with a
    **complete-reviewer-panel hard precondition.** (Scope.)
24. **Steward / last-mile owner required before M2**; adoption (not merge) = shipped. (Governance,
    Quality, Roadmap.)
25. **Dependency mapping + sequencing to sibling `ewing-family-guide`** as the preferred clean-license
    source, with a coordination note. (Dependencies, Open questions.)

---

## Review sign-off

**Self-review performed (2026-06-28).** Checked for completeness against PLAN_SPEC (all 17 H2 sections
present and in order), correctness, schema alignment, and adherence to the cancer + HIGH-risk
guardrails.

- **Guardrails lead.** *Data, licensing & compliance* and *Quality, review & risk gates* both open
  with the binding cancer guardrails (open-access/de-identified only; no controlled-access; license
  verification; no medical advice; provenance on every assertion). ✓
- **Blocking gate explicit.** The oncologist **+** patient-advocate dual sign-off is stated as a
  non-negotiable blocking gate in the Executive summary, Solution pipeline (steps 7–8), Quality gates,
  Definition of Shipped, Risks, and the CI structural check, with explicit vetoes. ✓
- **Honest status.** No proposal, no partner, no reviewers secured — recorded; `verifiedNeed=false`
  throughout; dated outreach + pause/pivot rule present. ✓
- **Risk tiering.** HIGH for all patient-facing tasks; low–medium for tooling/process — consistent
  between PLAN and TASKS. ✓
- **Schema validity.** TASKS example JSON includes all 17 required fields, valid enums, and no
  additional properties (verified against `packages/schema/src/schemas.ts`). ✓

**Fixes applied during review.** (a) Added the explicit clinical-safety vs. comprehension/dignity
veto split so "both must sign off" has a concrete tie-break; (b) made the CI structural check
responsible for failing on a missing sign-off/disclaimer/provenance, closing the gap between "policy"
and "enforcement"; (c) clarified that M0's pilot translation itself needs a minimal reviewer panel, so
the plan does not implicitly assume reviewers exist for free; (d) added the `ewing-family-guide`
sequencing note so the cleanest-license path is not lost.

**Outstanding items requiring a human decision** (carried to Open questions): securing the first
partner; recruiting the oncologist + advocate + translator panel; confirming per-source output-license
wording for NCI/PDQ vs. permission-required bodies; and coordinating with `ewing-family-guide`.

**Status: ready for maintainer review.** No content may be drafted until a source's BLOCKING license
prerequisite is confirmed and a reviewer panel exists for the target language.
