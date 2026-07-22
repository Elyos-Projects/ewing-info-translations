# TASKS — ewing-info-translations

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

The backlog for the `ewing-info-translations` good-deed project. Read alongside [PLAN.md](./PLAN.md).
Milestones (M0–M3) match the roadmap there. **This is a HIGH risk-tier, patient-facing cancer
project**: every translation/glossary/disclaimer task is gated behind the **dual blocking review gate
(credentialed oncologist + patient advocate)** plus a qualified medical translator and back-translation
QA, with license/guardrail compliance verified. No patient-facing deed ships without all four sign-offs.

## How these tasks map to Hee-Lee Oss

Each task becomes an **Hee-Lee Oss Task JSON** validated against `packages/schema/src/schemas.ts`. Field
mapping:

- **id** — stable slug, e.g. `ewing-info-translations-sources-001` (table column `ID`).
- **title** — the task title.
- **project** — always `ewing-info-translations`.
- **type** — `code | research | writing | data | design-spec | maintenance` (table `Type`).
- **lane** — `donated` for all current tasks (no funded/API execution; funded would need
  `fundedBudgetUsd`; none here).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["translation","oncology","patient-education","ewing-sarcoma"]`.
- **riskTier** — `low | medium | high`. **Patient-facing translation/glossary/disclaimer tasks are
  `high`** (credentialed oncologist + advocate sign-off required). Pure tooling/process/license-
  metadata tasks are `low` or `medium` (table `Risk`).
- **urgent** — boolean (default `false`; no live emergency request yet).
- **deliverable** — `pr | dataset | document | translation` (table `Deliverable`).
- **tokenEstimate** — `small | medium | large` (table `Size`).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective** — why + what.
- **acceptanceCriteria[]** — checkable bullets (listed below tables for key tasks).
- **resources[]** — links/paths (allow-list, glossary, source URLs, templates, disclaimer library).
- **output** — path/description of the produced artifact.
- **requestor** — partner/requestor; `TO BE SECURED` until confirmed.
- **verifiedNeed** — boolean; **`false`** wherever value depends on an unsecured partner.
- **outputLicense** — MIT for code/tooling and project metadata; **source-compatible license +
  required attribution/non-endorsement + disclaimer** for translated content (e.g., NCI/PDQ
  public-domain-derived → permissive + non-endorsement; `ewing-family-guide` → CC-BY-4.0; COG/CCLG/ESMO
  → only under obtained permission — **never** a blanket relicense).

---

## Milestone M0 — Foundation & cold-start (no partner required)

Goal: stand up the allow-list / glossary / disclaimer / review machinery and prove the **full dual
review gate** on one vetted factsheet into one language, end-to-end except final partner adoption.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-info-translations-sources-001 | Build vetted-source allow-list (NCI/PDQ, COG, ESMO, CCLG, ewing-family-guide) with license + guardrail status + snapshot hash/archive | data | small | low | dataset | — | Maintainer / License reviewer |
| ewing-info-translations-review-001 | Review checklists + handoff templates (translator, back-translation, oncologist, advocate) | writing | small | low | document | — | Maintainer |
| ewing-info-translations-disclaimer-001 | "Not medical advice; consult your care team" + non-endorsement disclaimer library (target language) | writing | small | high | document | review-001 | Oncologist + Advocate |
| ewing-info-translations-glossary-001 | Ewing-specific clinical translation glossary (1 language pair) | data | medium | high | dataset | sources-001 | Medical translator + Oncologist |
| ewing-info-translations-license-000 | **BLOCKING:** confirm translation/derivative permission + exact attribution/non-endorsement/disclaimer wording for first source | research | small | low | document | sources-001 | License reviewer / Maintainer |
| ewing-info-translations-license-001 | Per-deliverable license & attribution check procedure | research | small | low | document | sources-001 | License reviewer |
| ewing-info-translations-translate-001 | Translate one vetted Ewing factsheet into one target language through the full dual gate | translation | medium | high | translation | sources-001, glossary-001, disclaimer-001, review-001, **license-000** | Medical translator + back-translation + **Oncologist + Advocate** |
| ewing-info-translations-tooling-001 | Content JSON schemas + CI structural check (allow-list/glossary/disclaimer/provenance/review incl. 4 sign-offs) + minimal source re-fetch | code | small | low | pr | sources-001 | Maintainer |
| ewing-info-translations-watcher-001 | Automate source-change/staleness watcher (hash-diff vs. snapshots) [completes in M1] | code | small | low | pr | sources-001, tooling-001 | Maintainer |

**Acceptance criteria — key M0 tasks**

`sources-001` (vetted-source allow-list)
- `sources/allow-list.yaml` lists ≥ 3 authoritative sources (incl. at least one NCI/PDQ and one of
  COG/ESMO/CCLG) with: body, name, canonical URL, version/date, retrieval date, license name + URL,
  **snapshot of license/source text**, `translationPermitted` + `derivativesPermitted` flags, required
  attribution string, non-endorsement notice, **`openAccess: true`** and
  **`noIdentifiablePatientData: true`** flags, `lastVerified`, `validUntil`.
- Each entry records `snapshotHash` (SHA-256) and a `snapshotArchiveUrl` where available.
- NCI/PDQ entries record public-domain status **and** the required attribution + non-endorsement
  notice; COG/CCLG/ESMO entries record that translation requires **written permission** (status
  `pending-permission` until obtained).
- Any source that is controlled-access, contains identifiable patient data, or whose terms are
  unclear/incompatible is marked **excluded** with a reason.
- Each entry has `verifiedBy` + `verifiedDate`; file validates against the content schema and passes
  CI structural checks.

`license-000` (BLOCKING prerequisite of `translate-001`)
- For the **specific document chosen** for `translate-001`, confirm and record **in writing on its
  allow-list entry**: (a) terms **permit translation/derivative works**, (b) the **exact attribution +
  non-endorsement wording**, and (c) the **exact disclaimer wording** required (verbatim).
- If any cannot be confirmed, the document is **rejected** and a different allow-listed,
  translation-permitted source is selected. `translate-001` **must not start** until this passes.

`translate-001` (first factsheet — full dual gate)
- `license-000` passed **before drafting**; the source is authoritative and already clinically
  reviewed upstream.
- One allow-listed vetted Ewing factsheet translated in full into one target language, UTF-8 Markdown.
- Drug names, regimens, dosing, units, and **negations** preserved exactly; preserved/clinical terms
  follow `glossary-001`; **"no new assertions"** — no clinical meaning added/removed/altered.
- Ships `provenance.yaml` (source id, version, retrieval date, glossary version, translator,
  back-translation reference, both sign-offs) mapping **every clinical assertion** to the source.
- Ships `attribution.txt` (attribution + non-endorsement + verbatim disclaimer) and a target-language
  disclaimer from `disclaimer-001`.
- Agent `UNCERTAIN:` flags captured into `review.yaml` as `agentFlags`; **no sign-off while any flag is
  unresolved**.
- **Full dual gate complete and recorded in `review.yaml`:** (1) medical-translator review, (2)
  independent back-translation QA diffed against source, (3) **credentialed oncologist sign-off**, (4)
  **patient-advocate review** — each reviewer independent of drafting, with COI declaration, version-
  scoped. Missing any of the four = not done.
- License check (`license-001`) passed; output license source-compatible, not a relicense.

`disclaimer-001` (disclaimer library)
- Target-language "Informational, not medical advice; consult your care team" + source non-endorsement
  notice, **approved by an oncologist and a patient advocate** (the framing is patient-facing and
  high-stakes); stored in `disclaimers/<lang>.yaml` with approving reviewers recorded.

`glossary-001` (Ewing clinical glossary)
- ≥ 40 source→target entries covering drug names, regimen abbreviations (e.g., VDC/IE), fusion
  nomenclature (e.g., `EWSR1::FLI1`), anatomy, side-effects, units, and "preserve verbatim" items,
  with notes/transliteration rules; reviewed by a medical translator and an oncologist for the pair.

**M0 Definition of Done:** allow-list (≥ 3 verified vetted sources with guardrail status + snapshot
hash/archive) + review checklists/templates + disclaimer-library entry + 1 glossary (≥ 40 terms) +
license-check procedure merged; **first source's translation permission + exact wording confirmed
(`license-000`)** before drafting; **one factsheet translated into one language through the complete
dual gate** (translator + back-translation + oncologist + advocate) with a passing license/attribution
check; content JSON schemas + structural CI check (fails if any of the four sign-offs, the disclaimer,
or provenance is absent/malformed) + minimal source re-fetch green. The 100%/≥90% metrics are
**effective from M1**. Partner adoption deferred to M2 (so M0 deliverables carry `verifiedNeed: false`).

---

## Milestone M1 — Repeatability & reviewer network

Goal: make the pipeline repeatable and build the reviewer panels (oncologist + advocate + translator).

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-info-translations-reviewers-001 | Reviewer qualification criteria + onboarding (oncologist, advocate, translator; independence; back-translation; conflict resolution; staleness re-sign-off) | writing | small | medium | document | review-001 | Maintainer |
| ewing-info-translations-reviewers-002 | Recruit ≥1 credentialed oncologist + ≥1 patient advocate + ≥1 medical translator (or partner) | research | medium | medium | document | reviewers-001 | Maintainer / Steward |
| ewing-info-translations-glossary-002 | Extend Ewing glossary to a second language pair | data | medium | high | dataset | glossary-001 | Medical translator + Oncologist |
| ewing-info-translations-license-002 | License-check tooling (lint allow-list + deliverable metadata + disclaimer + 4-sign-off presence) | code | medium | low | pr | license-001, tooling-001 | Maintainer |
| ewing-info-translations-readability-001 | Plain-language + family-comprehension-check protocol (advocate-run, de-identified) | writing | small | medium | document | review-001 | Advocate / Maintainer |
| ewing-info-translations-translate-002 | Translate a second vetted factsheet (different topic) through the full dual gate | translation | medium | high | translation | translate-001 | Medical translator + back-translation + Oncologist + Advocate |
| ewing-info-translations-process-001 | End-to-end pipeline runbook | writing | small | low | document | translate-001, license-001 | Maintainer |

**Acceptance criteria — key M1 tasks**

`reviewers-001`
- Objective criteria for each role: **credentialed oncologist** (pediatric/sarcoma background
  preferred; how target-language reading or back-translation working is handled), **patient advocate**
  (Ewing-community survivor/parent; comprehension/dignity focus), **medical translator** (native/
  near-native + medical-translation competence).
- Defines **reviewer independence** (drafting human may not sign off), the **mandatory back-translation
  QA**, the **dual blocking gate** (oncologist + advocate both required), **version-scoped sign-off**
  (does not carry to edits), **staleness re-sign-off**, and the **disagreement/conflict-resolution
  rule** (reconcile → oncologist clinical-safety veto / advocate comprehension-dignity veto →
  conservative reading wins → escalate; recorded in `review.yaml`).
- Establishes the reviewers ledger (credentials + consent + COI/recusal).

`license-002`
- Tooling validates each deliverable's metadata against its allow-list source entry and **fails** if
  attribution, non-endorsement, or the verbatim disclaimer is missing, if output license is
  incompatible with the source, or if **any of the four sign-offs or provenance is absent**; runs in
  CI. This makes the "100% license/attribution + dual-gate" hard gate **automated from M1**.

`readability-001`
- A documented, advocate-run protocol to check **family comprehension** with real target-language
  readers, run **aggregate and de-identified** (no participant PII stored), respectful of a population
  in crisis; defines a target reading level and how comprehension findings feed back into revision.

`watcher-001` (completes here)
- Automated watcher re-fetches allow-listed sources, recomputes `snapshotHash`, and **flags drift +
  `validUntil` expiry** for re-verification; integrates with the staleness fail-safe; runs on a
  schedule/CI.

**M1 Definition of Done:** qualification criteria published (roles, independence, back-translation,
dual gate, conflict resolution, staleness); ≥ 1 oncologist + ≥ 1 advocate + ≥ 1 translator engaged per
active pair (or a partner); glossary covers ≥ 2 language pairs; license check **enforced in CI**
(incl. 4-sign-off presence) and **automated staleness/source-change watcher operating**;
comprehension-check protocol defined; a second factsheet completed through the full gate; pipeline
runbook merged. **Steward named** (governance prerequisite for M2).

---

## Milestone M2 — First partner delivery (needs partner)

Goal: deliver an adopted translation set to families. **All tasks gated on a secured partner AND a
complete reviewer panel for the agreed language** (`verifiedNeed` flips to `true` only when the partner
is confirmed).

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-info-translations-partner-001 | Secure first partner; agree target language(s) + priority documents; confirm reviewer panel | research | medium | low | document | reviewers-002 | Steward / Maintainer |
| ewing-info-translations-translate-003 | Translate partner-priority document set into agreed language (full dual gate) | translation | large | high | translation | partner-001, glossary-002 | Medical translator + back-translation + Oncologist + Advocate |
| ewing-info-translations-delivery-001 | Package + deliver set; confirm partner adoption + run comprehension check | writing | small | high | document | translate-003, license-002 | Steward + Advocate |

**Acceptance criteria — key M2 tasks**

`partner-001`
- Outreach (acting maintainer → Steward) targets named candidate types (hospital pediatric-oncology/
  sarcoma units, childhood-cancer/sarcoma orgs, CCI, World Child Cancer, St. Jude Global, SIOP,
  TWB/CLEAR Global), aiming for ≥ 3 serious conversations by end of M1.
- **Pause/decision point:** if **no partner is secured by end of M1**, the maintainer makes an explicit
  **go / pivot / hold** decision before further translation work.
- A named partner confirmed in writing as requestor; agreed target language(s) (qualifying as
  low-resource per the PLAN definition, chosen via the prioritization rule); prioritized document list;
  **complete reviewer panel (oncologist + advocate + translator) for the language confirmed**. On
  completion, related tasks update `requestor` and `verifiedNeed: true`.

`delivery-001`
- Delivered set includes translation(s), provenance (every assertion sourced), attribution +
  non-endorsement + verbatim disclaimer, and all four sign-offs; license check green; **partner
  confirms adoption for distribution to families in writing** (recorded in PR/receipt); a
  comprehension check is scheduled/started. This is the first true **Definition of Shipped** event.

**M2 Definition of Done:** partner secured (`verifiedNeed=true`); reviewer panel confirmed; ≥ 1
fully-reviewed, correctly-licensed translation set **delivered and confirmed adopted** by the partner.

---

## Milestone M3 — Scale program

Goal: scale to multiple documents/languages with sustained quality and tracked outcomes.

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| ewing-info-translations-scale-001 | Translate additional documents across ≥2 languages (full dual gate) | translation | large | high | translation | delivery-001 | Oncologist + Advocate + translators |
| ewing-info-translations-rotation-001 | Establish reviewer rotation + load balancing (oncologist/advocate/translator pools) | maintenance | small | low | document | reviewers-002 | Maintainer |
| ewing-info-translations-outcomes-001 | Outcome tracking: post-delivery defect + comprehension + usefulness log | data | small | medium | dataset | delivery-001 | Steward |
| ewing-info-translations-maint-001 | Source re-verification + staleness re-sign-off cadence + glossary maintenance | maintenance | small | medium | document | sources-001 | Maintainer / Oncologist |

**Acceptance criteria — key M3 tasks**

`outcomes-001`
- A maintained log capturing, per delivered set: adoption status, post-delivery **critical clinical
  defects (target 0)**, family comprehension-check result, and partner usefulness feedback; feeds
  PLAN.md success metrics.

`maint-001`
- A documented cadence to re-verify allow-list sources (detect upstream/license/guidance changes via
  stored snapshot + `validUntil`), trigger **oncologist + advocate re-sign-off** when content changes,
  and refresh glossaries; defines the withdrawal procedure if a license changes to forbid reuse or
  guidance is superseded.

**M3 Definition of Done:** ≥ 3 documents across ≥ 2 languages adopted; reviewer rotation operating;
outcome tracking live; source/staleness maintenance cadence in effect; named sustainability owner.

---

## Backlog / future

Sized but unscheduled:

- **(medium) Print / complex-script / RTL delivery formats** — partner-driven layout/typesetting beyond
  plain Markdown.
- **(medium) Translate the Hee-Lee Oss `ewing-family-guide`** (clean CC-BY source) once it ships — likely the
  highest-throughput, lowest-license-friction work; coordinate roadmaps.
- **(medium) Survivorship / late-effects translations** — extend to the AYA survivorship surface
  (overlaps `ewing-survivorship-late-effects`), same dual gate.
- ~~Source-change/staleness watcher~~ — **promoted to M0/M1** (`tooling-001` minimal, `watcher-001`
  automated).
- ~~Back-translation QA~~ — **promoted to a mandatory gate** for all patient-facing translations.
- **(small) Pivot-language attribution/disclaimer bundle** — bilingual packaging where partners require
  both target + pivot language.
- **(large, funded — needs escrow) Surge drafting under funded lane** — metered drafting against a hard
  per-task budget for high-demand events; would require `fundedBudgetUsd` and remains out of scope for
  v0.1 (and would still require the full dual gate).

---

## Generated task index

Every milestone row above now has a corresponding schema-valid `tasks/<id>.json` (validated against
`packages/schema/src/schemas.ts`: all required fields present, valid enums, no additional properties,
filename == id, no duplicate ids). All tasks are `lane: donated`, `status: open`, `urgent: false`,
`verifiedNeed: false` (no partner secured), `requestor: "TO BE SECURED"`.

> **Schema note:** the schema `type` enum is `code | research | writing | data | design-spec |
> maintenance`. The table's `Type: translation` is a *deliverable*, not a schema `type`; translation
> rows are emitted as `type: writing` with `deliverable: translation` (e.g. `translate-001/002/003`,
> `scale-001`).

> **Fan-out note (honesty guardrail):** the representative translation/glossary tasks are **not**
> fanned out per language or per document. PLAN.md (§"target language set" and "priority document
> list" are *not yet secured*) leaves both dimensions open-ended pending a partner, so expanding them
> would fabricate beneficiaries/languages/documents. Per-item fan-out of `translate-003` / `scale-001`
> (per agreed document × agreed language) and `glossary-00x` (per agreed pair) happens **after
> `partner-001`** confirms the enumerated set in writing.

**M0:** `sources-001` (seed), `review-001`, `disclaimer-001`, `glossary-001`, `license-000`,
`license-001`, `translate-001`, `tooling-001`, `watcher-001`
**M1:** `reviewers-001`, `reviewers-002`, `glossary-002`, `license-002`, `readability-001`,
`translate-002`, `process-001`
**M2:** `partner-001`, `translate-003`, `delivery-001`
**M3:** `scale-001`, `rotation-001`, `outcomes-001`, `maint-001`

(23 task files total: 1 pre-existing seed + 22 generated. Rows lacking an explicit acceptance-criteria
block above — `review-001`, `license-001`, `reviewers-002`, `glossary-002`, `translate-002`,
`process-001`, `translate-003`, `scale-001`, `rotation-001` — have checkable criteria authored in their
JSON, derived from the title + PLAN.md.)

---

## Example task JSON

Schema-valid Task JSON for the first M0 task. `verifiedNeed` is **false** (no partner secured);
`outputLicense` is MIT because the allow-list dataset is project compliance metadata, not translated
source content. Validated against `packages/schema/src/schemas.ts` (all required fields present, valid
enums, no additional properties).

```json
{
  "id": "ewing-info-translations-sources-001",
  "title": "Build vetted-source allow-list with license terms and cancer-guardrail status",
  "project": "ewing-info-translations",
  "type": "data",
  "lane": "donated",
  "priority": "high",
  "domain": ["translation", "oncology", "patient-education", "ewing-sarcoma", "licensing"],
  "riskTier": "low",
  "urgent": false,
  "deliverable": "dataset",
  "tokenEstimate": "small",
  "status": "open",
  "context": "ewing-info-translations translates already-vetted Ewing Sarcoma patient/family education into low-resource languages. Cancer guardrails are binding: only open-access / aggregate / de-identified sources may be used; controlled-access (dbGaP, EGA, biobanks) and any identifiable patient data are out of scope. Source terms vary widely: NCI/PDQ is generally US public domain but requires attribution plus a non-endorsement notice on translations; COG, CCLG, and ESMO patient materials are typically copyrighted and require written permission to translate. Nothing may be translated until its source is allow-listed with verified terms and guardrail status.",
  "objective": "Create a structured, per-source allow-list recording each approved authoritative source's license terms, translation/derivative permission, required attribution and non-endorsement notice, and cancer-guardrail status (open-access; no identifiable patient data), so the per-deliverable license gate and the CI structural check can be verified consistently.",
  "acceptanceCriteria": [
    "sources/allow-list.yaml lists >= 3 authoritative sources including at least one NCI/PDQ and one of COG, ESMO, or CCLG",
    "Each entry records: body, name, canonical URL, version/date, retrieval date, license name + URL, snapshot of license/source text, translationPermitted and derivativesPermitted flags, required attribution string, non-endorsement notice, openAccess flag, noIdentifiablePatientData flag, lastVerified, validUntil",
    "Each entry stores snapshotHash (SHA-256) and a snapshotArchiveUrl where available",
    "NCI/PDQ entries record public-domain status plus required attribution and non-endorsement notice; COG/CCLG/ESMO entries record that translation requires written permission (status pending-permission until obtained)",
    "Any controlled-access source, any source containing identifiable patient data, or any with unclear/incompatible terms is marked excluded with a reason",
    "Each entry has verifiedBy and verifiedDate; the file validates against the content schema and passes CI structural checks"
  ],
  "resources": [
    "C:/Users/jason/AppData/Local/Temp/claude/C--code-hee-lee-oss/5eca0d44-6b8b-4c30-9696-37a524cb249a/scratchpad/plans/ewing-info-translations/PLAN.md",
    "C:/code/hee-lee-oss/planning/ROADMAP.md",
    "NCI/PDQ reproduction and attribution guidance",
    "COG, ESMO (sarcoma patient guide), and CCLG patient-material reuse/translation terms",
    "Sibling source project: ewing-family-guide (preferred clean-license source once shipped)"
  ],
  "output": "sources/allow-list.yaml plus a short README documenting the allow-list schema, guardrail flags, and verification process",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "MIT"
}
```
