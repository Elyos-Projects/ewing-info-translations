# Competitive & Improvement Analysis — `ewing-info-translations`

> Scope: Hee-Lee Oss HIGH-risk, patient-facing good-deed project translating vetted Ewing Sarcoma
> patient/family education into low-resource languages. Cancer guardrails + dual blocking review
> gate apply. Analysis grounded with cited web sources. Date: 2026-06-29.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually mature for a v0.1 draft: the dual blocking gate (medical translator +
back-translation + oncologist + advocate), license-as-data allow-list, "no new assertions" rule,
runtime staleness fail-safe, and honest `verifiedNeed=false` are all genuine strengths and directly
address the central harm vector. The following are concrete gaps, errors, and weaknesses.

**A. Methodology gaps in the QA process (most important).**

1. **Single forward translation is below the recognized standard.** The plan uses one agent-drafted
   forward translation + one independent back-translation. The established standard for clinical
   instruments (ISPOR / WHO) is **two independent forward translations → reconciliation → back
   translation → back-translation review → harmonization → cognitive debriefing**
   ([ISPOR Task Force, Value in Health 2005](https://onlinelibrary.wiley.com/doi/full/10.1111/j.1524-4733.2005.04054.x);
   [WHO process summary](https://www.languagescientific.com/what-is-linguistic-validation/)). The
   plan has no **reconciliation of two independent forwards** and treats the MT/agent draft as the
   single forward — meaning a systematic agent error can pass through to back-translation, which only
   catches *meaning drift between the (possibly-wrong) forward and its own back-render*, not errors
   shared by both. This is a real methodological hole the plan should name and decide on.

2. **Cognitive debriefing ≠ the advocate "comprehension check."** The plan's advocate review and the
   M1 `readability-001` "family-comprehension check" are good, but they are not specified as
   **structured cognitive debriefing with 5–7 target-language readers of varied
   education/background** per the ISPOR/WHO method
   ([cognitive debriefing](https://www.languagescientific.com/cognitive-debriefing-explained/)). The
   plan should explicitly adopt cognitive debriefing as the comprehension protocol and define sample
   size, recruitment, and the "findings feed back into revision" loop — currently vague ("positive /
   understood from ≥1 cohort").

3. **Back-translation is necessary but not sufficient, and the plan slightly over-trusts it.**
   Evidence shows back-translation catches *critical* errors well but misses subtler ones, and that
   physician review + quality-estimation are complementary, not redundant
   ([Physician Detection of Clinical Harm in MT, arXiv 2310.16924](https://arxiv.org/pdf/2310.16924)).
   The plan's "back-translation diff against source" is the enforcement mechanism for the
   "no-new-assertions" rule — fine — but it should not be presented as *the* meaning-preservation
   guarantee. Add an explicit forward-side review by the medical translator against the *source*
   (already implied in step 5, but the diff in step 6 should be reconciled, not just "flagged").

**B. Source-license / permits-translation verification (correctness).**

4. **The NCI/PDQ characterization is slightly wrong and needs tightening.** The plan says PDQ is
   "generally U.S. government work / public domain." True, but NCI's actual constraint is more
   specific: PDQ text may be used freely, **but it cannot be *identified* as an NCI/PDQ summary
   unless the *whole* summary is reproduced and kept updated**, and translation/reuse is formally
   channeled through the **NCI content syndication program**
   ([PDQ Content Partners](https://www.cancer.gov/publications/pdq/content-partners);
   [NCI Syndication](https://www.cancer.gov/syndication)). The plan's allow-list schema should add a
   field for **"whole-summary-required-to-attribute"** and the **syndication route** — a partial
   factsheet translation that *names NCI* may violate NCI's identification rule even though the text
   is public domain. Also: NCI already publishes most PDQ summaries in Spanish (and selected content
   in Chinese/Japanese)
   ([PDQ in Other Languages](https://www.cancer.gov/publications/pdq/other-languages)), so Spanish is
   *not* a low-resource gap for PDQ content — the scope rule already implies this but should say so.

5. **COG/CCLG/ESMO "requires written permission" is correct but the plan has no permission-tracking
   workflow.** The allow-list records `pending-permission` status, but there is no task for *actually
   obtaining* permission (who emails whom, turnaround, escalation, what to do on refusal). Given that
   COG/CCLG/ESMO materials are copyrighted, the realistic near-term translatable corpus is **only NCI
   public-domain content and the not-yet-shipped `ewing-family-guide`**. This is a material constraint
   the executive summary under-states.

6. **Embedded third-party content risk is mentioned once but not operationalized.** The plan notes
   "embedded third-party figures may be separately copyrighted" but the per-document license gate
   doesn't require an explicit figure/image/table provenance sweep. Add it.

**C. Metrics weaknesses.**

7. **"≥90% pass on first/second pass" is a process metric masquerading as an outcome**, and it can be
   gamed by loosening reviewer rigor. Pair it with the *critical-defect-after-delivery = 0* metric
   (which exists) as the dominant one, and explicitly state that a low first-pass rate is *acceptable*
   (it means the gate is working).
8. **No "time-to-stale / re-verification SLA" metric.** The staleness fail-safe is well-designed but
   there's no metric for *how fast* a drifted source triggers withdrawal, nor a target for
   "% of live translations currently within `validUntil`." For cancer guidance that changes, this is
   the single most likely silent-harm path after launch — it deserves a tracked metric.
9. **No reach/adoption-depth metric.** "≥3 documents adopted by ≥1 partner" counts *documents*, not
   *families reached*. Even a coarse, partner-reported "approx. families given the material" (aggregate,
   no PII) would better reflect the outcome-not-output philosophy the plan otherwise champions.

**D. Reviewer-sourcing for rare languages (the binding real-world risk).**

10. **The hardest dependency is under-planned: there may be *zero* credentialed oncologists who read a
    given low-resource language.** The plan's fallback ("oncologist works from back-translation +
    translator notes") is sensible but means the oncologist is signing off clinical accuracy of text
    *they cannot read*, relying entirely on the translator's back-translation — concentrating risk in
    one translator. This should be acknowledged as a residual risk with a mitigation (e.g., two
    independent back-translations for languages with no language-reading clinician).
11. **No surge/availability model.** Families face Ewing in real time; the plan is deliberately slow
    (correctly), but there is no statement of expected cycle time per factsheet, so partners can't
    plan. The "cycle time tracked, trend down" metric is the only handle.

**E. Currency / cultural / framing.**

12. **Cultural adaptation is assigned to the advocate but advocates are scoped as "Ewing-community
    survivors/parents," who may not be native speakers of the target low-resource language.** Cultural
    adaptation and dignity/grief framing in, say, Tigrinya or Rohingya require a *native-speaker* of
    that language and culture — which may be a different person from the Ewing advocate. The plan
    conflates two roles. Split "clinical/community advocacy" from "native-language cultural
    adaptation," or require the advocate be a native speaker.
13. **"Not medical advice" is handled well** (verbatim, reviewer-approved, per-language disclaimer
    library) — this is a strength, not a gap. Minor: confirm the disclaimer wording is itself
    cognitively debriefed (a disclaimer nobody understands is worthless).
14. **Terminology management is good but missing a shared/global glossary.** Glossaries are
    per-language-pair; there's no **language-independent Ewing concept inventory** (drug, regimen,
    fusion, anatomy, side-effect) that each pair maps from. Without it, the EWSR1::FLI1 / VDC-IE /
    vincristine handling is re-decided per pair and can drift. (See optimization #4.)

**F. Smaller items.** No explicit handling of **numerals, units, and date/dosing formats** across
scripts (e.g., decimal separators, Eastern Arabic numerals) beyond a glossary note; no **versioned
diff workflow** for when a *source* updates and only part of a translation must change (currently a
source change appears to force full re-sign-off — correct for safety but expensive; a
claim-level provenance map could scope re-review). No **machine-readable record of which MT/LLM and
version produced the draft** (needed for auditing systematic MT errors). No mention of **WCAG /
plain-language reading-level target** numerically.

---

## 2. Competitive landscape

No existing effort occupies the exact niche (rare-cancer + low-resource-language + vetted-source +
clinician-gated + open). The closest adjacents:

**Hesperian Health Guides** — Nonprofit (Berkeley); *Where There Is No Doctor* and ~300 resources in
**85+ languages**, used in 221 countries; explicitly designed for low-resource/rural settings and
plain language ([about](https://hesperian.org/about/);
[Wikipedia](https://en.wikipedia.org/wiki/Hesperian_Health_Guides)).
*Strengths:* gold-standard plain-language method, huge low-resource-language footprint, partner-driven
translation model, trusted brand. *Gaps:* general primary-care/community health, **not oncology**, and
certainly not rare pediatric cancer; translations produced by volunteer partners with variable QA;
no per-condition clinician sign-off gate. Leaves rare-cancer entirely uncovered.

**Cochrane multi-language programme** — Volunteer translation of plain-language summaries; **730+
volunteers, 54,272 summary translations, ~20 languages** in 2024, 48.6% from LMICs
([Cochrane 2024](https://www.cochrane.org/news/honouring-cochranes-volunteer-translators-bridging-language-gaps-2024);
[multi-language strategy](https://community.cochrane.org/review-production/knowledge-translation/knowledge-translation-multi-languages)).
*Strengths:* rigorous evidence base, structured volunteer program, mostly well-resourced languages
done at scale. *Gaps:* evidence summaries for decision-makers, **not patient/family how-to**;
languages skew well-resourced; volunteer output declining and quality-feedback-starved
([volunteer survey, PubMed](https://pubmed.ncbi.nlm.nih.gov/31144468/)); no oncologist+advocate
patient-facing gate per document.

**CLEAR Global / Translators without Borders (TWB)** — Humanitarian language nonprofit; community of
linguists; with Wiki Project Med ran **MDWiki** translating health articles (1.2M+ words, 20M+
pageviews) across nine languages incl. Swahili, Vietnamese, Ukrainian
([CLEAR Global](https://clearglobal.org/when-health-information-speaks-your-language-a-movement-to-translate-medical-knowledge-for-all/));
publishes language datasets (literacy/native-language %) on
[HDX](https://data.humdata.org/organization/clear). *Strengths:* unmatched low-resource-language
network + reviewer pool, real language data to *prioritize* languages, humanitarian credibility — the
**ideal partner** named in the plan. *Gaps:* breadth over depth; general health, not rare oncology;
not a clinician-sign-off-per-document gate; depends on volunteer availability for rare languages.

**NCI / PDQ (Cancer.gov en español)** — Authoritative cancer summaries; most PDQ content in Spanish,
selected Chinese/Japanese via partners; free, public-domain text routed through a **syndication
program** with an **identification/whole-summary rule** and non-endorsement requirement
([PDQ other languages](https://www.cancer.gov/publications/pdq/other-languages);
[content partners](https://www.cancer.gov/publications/pdq/content-partners)). *Strengths:* the
authoritative *source* and clean-ish license; covers Ewing. *Gaps:* only ~3 languages; English-centric;
not low-resource. It is an **upstream source**, not a competitor — and a permissions nuance to get
right (see §1.4).

**Macmillan / Cancer Research UK** — Macmillan: cancer info in **16 languages** + free
translate-on-request in up to 200 languages + interpreter line; CRUK: ~11 community languages
([Macmillan in your language](https://www.macmillan.org.uk/cancer-information-and-support/get-help/in-your-language);
[CRUK other languages](https://www.cancerresearchuk.org/about-cancer/coping/general-books-links/cancer-information-other-languages/resources-other-languages)).
*Strengths:* professional production, real translate-on-request capability, trusted. *Gaps:* UK-diaspora
language set (Punjabi/Bengali/Urdu/Polish/Somali...), general cancer, **copyrighted** (a *source*
needing permission, not a reuse base); rare pediatric sarcoma not a focus.

**ESMO / CCLG / COG patient materials** — Authoritative pediatric/sarcoma patient guides; mostly
**copyrighted, permission-required** to translate. *Strengths:* authoritative, Ewing-relevant.
*Gaps:* license friction; limited languages; sources not competitors.

**Google Translate (the cautionary MT baseline)** — Free, instant, every language. The evidence base
is the project's core argument: ED discharge-instruction study found **~8% inaccurate (Spanish), ~19%
(Chinese)**, with **potential harm in 2% / 8%**, including flipping "hold the kidney medicine" (stop)
into "keep taking the medication"
([JGIM 2021, PMC8606479](https://pmc.ncbi.nlm.nih.gov/articles/PMC8606479/);
[AHRQ PSNet](https://psnet.ahrq.gov/issue/assessing-use-google-translate-spanish-and-chinese-translations-emergency-department)).
*Strengths:* coverage, cost, speed. *Gaps:* no provenance, no clinical review, **demonstrated harm on
negations/drug instructions** — exactly the failure modes for Ewing dosing/negation text.

**Professional medical-translation standards (ISO 17100 / ISO 13485; ISPOR/WHO linguistic
validation)** — ISO 17100 mandates a separate reviser; ISO 13485 governs medical-device translation
quality; ISPOR/WHO define forward/back/reconciliation/cognitive-debriefing
([ISO 17100](https://www.certiget.eu/en/guides/iso-17100-the-international-standard-for-translation-services);
[ISO 13485 translation](https://multilingual.com/issues/july-aug-2019/translation-procedure-in-iso-13485-for-medical-devices/);
[ISPOR](https://onlinelibrary.wiley.com/doi/full/10.1111/j.1524-4733.2005.04054.x)). *Strengths:* the
quality benchmark to map the plan onto. *Gaps:* commercial, expensive, designed for sponsors/devices,
not open rare-cancer charity work — but the plan should *cite* them as the bar it meets/exceeds.

**ecancer** — UK charity, free oncology education, LMIC focus, "lost in translation" initiatives
([ecancer LMIC](https://ecancer.org/en/news/18114-ecancer-is-supporting-publications-on-cancer-care-in-lower-and-middle-income-countries)).
*Strengths:* LMIC oncology credibility, potential partner. *Gaps:* clinician/professional education,
not low-resource-language patient/family materials. (No specific "Right to Translate / RTT" program
was verifiable in search — treat that reference as unconfirmed.)

---

## 3. Gaps we can fill

1. **The rare-cancer × low-resource-language cell is genuinely empty.** Hesperian/TWB do general
   health; Cochrane does evidence summaries in mostly major languages; Macmillan/CRUK/NCI cover
   common languages + general/adult cancer. **Nobody** ships clinician-and-advocate-gated Ewing
   Sarcoma family education in Tigrinya, Rohingya, Pashto, Lingala, etc. The information void the plan
   describes is real and uncontested.
2. **A clinician-sign-off-per-document gate at the patient-facing layer.** Cochrane volunteers and
   TWB community linguists are skilled but there is no *per-document oncologist + advocate* blocking
   gate. The dual gate is a differentiated quality posture in the open space.
3. **Provenance + license-as-data + verbatim "not medical advice" on every claim.** None of the
   adjacents ship a machine-checkable provenance map tying each clinical assertion to a vetted source
   with a structural CI gate. This is auditable trust the others lack.
4. **Runtime staleness fail-safe for cancer currency.** Static translated PDFs (Macmillan, NCI
   partners) go stale silently. A `validUntil`/hash-drift withdraw-and-re-sign-off mechanism is a fill
   nobody offers.
5. **Open, reusable QA machinery (glossaries, checklists, disclaimer library) as a commons.** The
   pipeline artifacts themselves — Ewing glossary, dual-gate checklists, disclaimer library — are
   reusable public goods, not locked in a vendor.

---

## 4. Differentiators to win

1. **Safety architecture as the product, not an afterthought.** The dual blocking gate + back-
   translation + no-new-assertions + structural CI enforcement is stricter than Cochrane/TWB volunteer
   QA and maps onto ISO 17100 / ISPOR rigor while remaining open and free.
2. **Vetted-source-only + provenance-on-every-assertion.** We never author clinical content; every
   claim is traceable. This is the antithesis of the Google-Translate harm path and more rigorous than
   most charity translations.
3. **Low-resource-first by objective definition (FLORES-200 + cancer-material scarcity + reviewer
   precondition).** We deliberately go where NCI/Macmillan/Cochrane don't.
4. **Currency guaranteed, not assumed** (staleness fail-safe) — uniquely important for oncology.
5. **Open commons + partner-amplified** — pairing with TWB/CLEAR Global for reach while supplying the
   oncology-specific gate they lack is a win-win neither side does alone.
6. **Dignity/grief-sensitive, family-centered framing** for a childhood-cancer audience — explicit
   advocate veto on tone, beyond what generic medical translation provides.

---

## 5. Claude API leverage

**Where Claude clearly helps (assistive, human-gated):**

1. **Draft forward translation + structured post-editing assist.** Claude drafts the forward
   translation constrained by the glossary and the "preserve drug/regimen/dose/unit/negation verbatim"
   rules, and produces a *change-annotated* draft for the human medical translator to post-edit —
   compressing translator effort, not replacing review.
2. **Glossary / terminology bootstrapping.** Claude proposes the language-independent Ewing concept
   inventory and candidate target-language renderings (drugs, VDC-IE, EWSR1::FLI1, anatomy,
   side-effects), flagged for human term-base approval — accelerating the ≥40-term glossary.
3. **Back-translation generation + automated diff/triage for QA.** Claude produces an independent
   back-translation and a structured **diff against the source highlighting clinical-meaning drift,
   negation flips, and number/unit changes** — exactly the error classes MT harms studies flag
   ([arXiv 2310.16924](https://arxiv.org/pdf/2310.16924)) — surfaced to the oncologist, who decides.
4. **Readability / plain-language + cognitive-debriefing support.** Claude grades reading level,
   simplifies, and drafts cognitive-debriefing probe questions for the advocate to run.
5. **Uncertainty self-flagging.** Claude emits the `UNCERTAIN: <loc>|<type>|<note>` flags the plan
   already specifies, biased toward over-flagging drug/dose/negation/cultural items.
6. **License/provenance drafting + source-drift summarization.** Claude drafts provenance maps and
   summarizes what changed when a watched source updates — for human license-reviewer confirmation.

**Where Claude must NOT decide (hard limits — encode these):**

- **Raw MT/LLM output must NEVER ship to families without qualified human medical-translation review.**
  Claude's draft is *always* a draft; the translator + back-translation + oncologist + advocate gate is
  non-bypassable. (This is the project's reason to exist; the Google-Translate harm data is the proof.)
- **No clinician sign-off by model.** Claude cannot provide the oncologist clinical-safety sign-off or
  the advocate comprehension/dignity sign-off — those are blocking human vetoes.
- **License / permits-translation determinations are human-verified.** Claude may draft, but a human
  license reviewer must confirm translation/derivative permission and exact attribution/non-endorsement
  wording (the `license-000` blocking gate) — a model must not "decide" a source is translatable.
- **No fabricated or added content.** The "no new assertions" rule binds Claude absolutely; it may not
  add reassurance, examples, or clinical detail not in the vetted source.
- **Cultural adaptation belongs to native speakers.** Claude may suggest; a native-speaker advocate
  decides dignity/grief/cultural framing.
- **Don't trust Claude's back-translation as the *only* check** — it is one signal feeding human
  adjudication, never a green light.

---

## 6. Ten concrete optimizations

1. **Adopt ISPOR/WHO method explicitly:** two independent forward translations → reconciliation → back
   translation → cognitive debriefing, and name where the agent-draft sits (as forward #1, with a
   human forward #2 for the highest-risk documents).
2. **Add a language-independent Ewing concept inventory** that all per-pair glossaries map from
   (fixes drift; reuse across pairs; one canonical handling of EWSR1::FLI1 / VDC-IE / vincristine).
3. **Build an automated negation/number/unit/drug-name linter** that scans draft vs. source and
   draft vs. back-translation for flipped negations, changed digits, dropped "do not," and altered
   drug tokens — the exact Google-Translate failure modes — and fails CI on unresolved hits.
4. **Operationalize NCI syndication compliance:** add allow-list fields for the whole-summary
   identification rule and syndication route, so a partial NCI translation can't illegally claim NCI
   identity.
5. **Add a permission-acquisition workflow + task** for COG/CCLG/ESMO (owner, template request,
   turnaround, refusal handling) — today `pending-permission` has no path to `permitted`.
6. **Split the advocate role** into (a) Ewing-community clinical/dignity advocate and (b)
   native-speaker cultural adapter; require native-speaker sign-off on cultural appropriateness.
7. **Add staleness SLA metrics:** "% live translations within `validUntil`," and "time from detected
   source drift to withdrawal" (target small), since silent staleness is the top post-launch harm path.
8. **Record the MT/LLM engine + version in provenance** for every draft, enabling systematic-error
   audits if a model version introduces a recurring mistranslation.
9. **Claim-level provenance to scope re-review:** when a source updates, the provenance map should
   localize *which* claims changed so re-sign-off is targeted, not a full redo — cheaper currency
   maintenance without lowering the bar.
10. **Cognitively debrief the disclaimer itself** and set a numeric reading-level target per language;
    a "not medical advice" label readers don't understand fails its purpose.

---

## 7. Parallel & perpendicular spin-offs

- **`ewing-family-guide` (sibling, source):** the cleanest-license path. Prioritize coordinating so
  its CC-BY content becomes the primary translation corpus — removes COG/CCLG/ESMO permission friction.
- **`oncology-glossary-multilingual` (extract & generalize):** promote the Ewing concept inventory +
  per-pair glossaries into a standalone, reusable multilingual oncology term base — value far beyond
  one disease; a natural TWB/CLEAR Global collaboration.
- **`vital-info-translations` / `health-info-translations` (generalize the pipeline):** the dual-gate,
  provenance, staleness, license-as-data machinery is disease-agnostic. A **generalized vetted-medical-
  translation pipeline** is the highest-leverage spin-off; Ewing is the rigorous pilot.
- **`translation-memory-commons`:** open translation memory (TM) + glossary commons so each reviewed
  segment is reused across documents/diseases/languages — compounding QA value, lowering cost.
- **`emergency-phrasebooks`:** carefully scoped, reviewed multilingual phrase sets for clinical
  encounters (explicitly *not* live interpreting) — directly counters the Google-Translate-in-the-ED
  harm pattern the evidence documents.
- **`ewing-survivorship-late-effects` (already in backlog):** extend the same gate to AYA survivorship
  — a perpendicular content surface, same machinery.
- **Partnership spin-offs:** a formal **TWB/CLEAR Global reviewer-network agreement** (they bring
  rare-language linguists + language data; we bring the oncology gate); **Childhood Cancer
  International / SIOP / St. Jude Global** for clinician reviewers and distribution; **Wiki Project Med /
  MDWiki** for an open distribution channel.
- **`linguistic-validation-as-a-service` (open):** publish the ISPOR/WHO-aligned, open, free
  validation toolkit (checklists, cognitive-debriefing kits, linter) as a public good for other rare-
  disease charities.

---

## 8. Open questions for the maintainer

1. **Will you adopt the full ISPOR/WHO method (two forward translations + reconciliation + cognitive
   debriefing), or consciously accept the single-forward + back-translation as a documented,
   lower-cost variant?** This is the central methodology decision and should be explicit.
2. **For languages with no clinician who reads them, do you require two independent back-translations**
   (so the oncologist isn't trusting a single translator's rendering)?
3. **Is the realistic launch corpus effectively "NCI public-domain content + `ewing-family-guide`
   only" until COG/CCLG/ESMO permissions land?** If so, should the roadmap sequence
   `ewing-family-guide` *before* M2 rather than treat it as optional?
4. **Who owns permission acquisition** for copyrighted sources, and what's the decision rule on
   refusal or silence?
5. **Should the advocate be required to be a native speaker of the target language**, or do you add a
   separate native-speaker cultural-adaptation reviewer?
6. **What numeric comprehension / reading-level target** defines "understood," and what cognitive-
   debriefing sample size per language?
7. **What is the committed re-verification cadence and staleness SLA** per source family (NCI vs.
   permission-bound bodies), and who is accountable when `validUntil` lapses?
8. **TWB/CLEAR Global: combined translation+review partner, or reviewer-network only** — and how is
   independence preserved if the same partner both drafts and reviews?
9. **How are families-reached (aggregate, no PII) estimated** so success reflects outcomes, not
   document counts?
