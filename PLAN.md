# PLAN — synthetic-cancer-data

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Open, openly-licensed **synthetic** cancer datasets — clinical, genomic, and (later) imaging — that
let researchers, students, educators, and open-source tool-builders develop and benchmark methods
**without ever touching real patient data**. Every dataset is generated from open-access / aggregate /
de-identified sources only, ships with a provenance-complete data card, carries a prominent
"SYNTHETIC — NOT REAL PATIENT DATA" label, and **must pass a privacy-leakage gate** (membership-
inference, distance-to-closest-record, and duplicate checks) before it is ever published.

## Executive summary

Cancer-method development has a chicken-and-egg problem. The realistic individual-level data that
makes a new algorithm, pipeline, or teaching exercise credible (TCGA-scale clinical+genomic records)
is overwhelmingly **controlled-access** — dbGaP, EGA, and individual-level biobanks — gated behind
IRB approval, data-use agreements, and multi-month review. A student, a low-resource lab, a
continuous-integration test suite for an open-source cancer tool, or a method developer who just
wants to prototype cannot wait months (or qualify at all) for access they only need to *test code*.
The result is that methods get developed and demonstrated on tiny, unrepresentative, or
inappropriately-shared data — or not at all.

This project produces **synthetic** cancer datasets that preserve enough realistic statistical
structure to be useful for method development, while containing **no real patient records**. The
datasets are generated only from **open-access, aggregate, or de-identified** sources (e.g. the
open-access TCGA clinical tier, GEO expression series, PRIDE proteomics, SEER-style aggregate
statistics) — **never** from controlled-access or identifiable data — and each release is gated on a
quantitative **privacy-leakage evaluation** before publication. The deliverables are: the synthetic
datasets themselves (with data cards + privacy/utility reports), a reusable **privacy-and-utility
evaluation harness**, and **drop-in test fixtures** that open-source cancer-software projects can use
in CI without any data-access agreement.

The single most important truth this plan is built around: **"synthetic" does not automatically mean
"safe."** A generative model can memorize and re-emit real records, and even aggregate-trained
synthetic data can enable membership-inference or attribute-inference attacks. So the headline
control is a **dual gate** — a **source-license / no-controlled-access gate** *and* a **privacy-
leakage gate** — and no dataset ships unless it passes both (see
[Data, licensing & compliance](#data-licensing--compliance) and
[Quality, review & risk gates](#quality-review--risk-gates)).

Risk tier: **medium**, driven by (1) privacy-leakage / re-identification risk in generated data and
(2) source-license + controlled-access compliance. **Any patient-facing derivative is out of the
medium-risk core and escalates to `high`**, requiring oncologist **and** patient-advocate blocking
review (see Scope and Risk gates). No partner/steward/expert reviewer is yet secured, so
`verifiedNeed: false` across the backlog and the last-mile beneficiary is **TO BE SECURED**.

## Problem & beneficiaries

**The problem.** The data that makes cancer-method work realistic is mostly locked behind
controlled-access governance for good reasons (it is identifiable or re-identifiable patient data).
That governance is appropriate for *research on patients* but is a poor fit for *developing and
testing methods*: you should not need an IRB-backed dbGaP approval to unit-test a fusion caller, to
teach a bioinformatics class, or to prototype a survival model. The open alternatives that exist
today are either too small/unrepresentative to exercise real pipelines, or are real de-identified
records that carry residual re-identification risk and licensing friction when redistributed.
Meanwhile, ad-hoc "synthetic" data is often produced with no privacy evaluation at all, giving a
false sense of safety.

**Beneficiaries.**
- **Method developers & open-source cancer-tool maintainers** who need realistic data to build,
  demo, and **continuously test** software (CI fixtures) without a data-use agreement.
- **Students, educators, and self-learners** in bioinformatics / computational oncology who need
  realistic-but-shareable datasets for coursework and tutorials.
- **Low-resource and Global-South researchers** for whom controlled-access approval is slow or
  inaccessible, widening who can participate in method development.
- **Reproducibility & benchmarking efforts** that need a stable, openly-redistributable substrate so
  results can be re-run by anyone (controlled-access data cannot be shipped with a paper).
- **The cancer-research commons** broadly: a vetted, privacy-audited synthetic substrate reduces the
  temptation to mishandle or over-share real patient data.

**Verified need.** The *gap* is real and well-documented: controlled-access friction is a genuine
barrier and most "synthetic" datasets ship without any privacy audit. However, a **named partner or
steward who will adopt and use the output** — a benchmark consortium, a bioinformatics course, or a
specific open-source cancer tool that will wire the fixtures into CI — is **TO BE SECURED**. The
proposal's need is credible, but per the Hee-Lee Oss quality bar ("delivered, not merged"), securing a
committed downstream adopter is a first-class M0/M1 objective and a precondition for declaring the
project *shipped*. `verifiedNeed` stays `false` until then.

**Partner org.** TO BE SECURED. Candidate stewards: an open cancer-bioinformatics benchmark effort,
a university computational-oncology course, a maintained open-source cancer tool (e.g. an expression
or variant-analysis package) that adopts the synthetic fixtures, or an open-data archive (Zenodo /
an institutional repository) that hosts and DOIs the releases.

## Goals and non-goals

**Goals**
- Publish openly-licensed **synthetic** cancer datasets that are useful for method development and
  teaching, starting with **tabular clinical** data and expanding to **genomic/transcriptomic**.
- Ship a **privacy-and-utility evaluation harness** and make **passing a quantitative privacy gate**
  (MIA / DCR / duplicate) a hard precondition for publishing any dataset.
- Attach a **provenance-complete data card** to every dataset (sources + licenses, generation method,
  seeds, privacy results, utility results, limitations, and the SYNTHETIC label).
- Generate **only** from open-access / aggregate / de-identified sources, with per-source license
  verification recorded in an allow-list; **exclude controlled-access and non-commercial sources from
  the generative pipeline entirely**.
- Provide **drop-in CI test fixtures** so open-source cancer tools can test without a data agreement.
- Secure at least one downstream adopter (steward) who uses the synthetic data in real method work.

**Non-goals**
- **Not** a source of, or trained on, **controlled-access** (dbGaP, EGA, individual-level biobanks)
  or **any identifiable patient data** — categorically out of scope (see Data & compliance).
- **Not** a substitute for real data in drawing **biological or clinical conclusions**. Synthetic
  data is for *method development and testing only*; no result computed on it is a finding about
  cancer biology or any patient.
- **Not** medical advice and **not** patient-facing in its core scope. Any patient-facing derivative
  escalates to `high` risk with oncologist + advocate review (see Scope).
- **Not** a "realism at any cost" project — fidelity is always subordinate to the privacy gate.
- **Not** a hosted inference service or a for-profit data product.
- **Not** a re-publication or laundering of any real dataset under a "synthetic" label.

## Success metrics (outcomes)

Outcome-based and adopter-centric. Baselines are zero at project start unless noted. **Dataset count,
rows generated, PRs merged, and commits are explicitly NOT success metrics** — a large synthetic
corpus that leaks, or that no one uses for real method work, is a failure under this plan.

| Metric | Baseline | Target (first 12 months) |
| --- | --- | --- |
| Synthetic datasets published that **passed the privacy gate** | 0 | ≥ 3 across ≥ 2 modalities (tabular clinical + genomic) |
| Share of published datasets with a **complete, provenance-complete data card** | n/a | 100% (hard CI gate; no card → not published) |
| Membership-inference attack (MIA) AUC on each release (lower is safer) | n/a | ≤ 0.60 on every published release (gate; ideal ≈ 0.50 = random) |
| Synthetic records within the duplicate/near-copy threshold of a real training record | n/a | **0** (hard gate; any near-copy blocks the release) |
| Distance-to-closest-record (DCR) ratio vs. a real holdout | n/a | synthetic↔train ≈ synthetic↔holdout (no closer-to-train signal; gate) |
| Utility — Train-on-Synthetic / Test-on-Real (TSTR) vs. real baseline | n/a | TSTR within a declared, per-dataset tolerance of train-on-real (reported, not gated to a single number) |
| Independent privacy audit per release (auditor ≠ generator author) | n/a | 100% of releases audited and signed off |
| Downstream **adopters** using the synthetic data in real method/teaching/CI work | 0 | ≥ 1 committed steward; ≥ 1 documented downstream use |
| Controlled-access / identifiable data entering the pipeline | n/a | **0** (categorical; verified by attestation + input-provenance check) |
| Non-commercial (COSMIC/OncoKB) data entering the **generative** training set | n/a | **0** (kept out so output stays openly licensable) |
| Reuse: dataset downloads / fixture installs | 0 | tracked from M2; trend reported quarterly |

**Privacy-evaluation sampling frame (pins the privacy metrics).** Privacy attacks are run against a
**real holdout that the generator never saw** (split protocol fixed in M0). MIA uses balanced
member/non-member sets drawn from the train split and the holdout; DCR compares synthetic↔train vs.
synthetic↔holdout distributions; duplicate detection runs exhaustively (or via blocking) over the
full release. The **auditor who runs the privacy gate is independent of the person who built the
generator** (no self-grading), mirroring an external-review discipline.

## Scope

**In scope**
- Source allow-list with per-source license + open-access/de-identified determination recorded.
- A privacy-by-design **generation pipeline** for synthetic **tabular clinical** data (M1), then
  **genomic/transcriptomic** matrices (M2).
- A **privacy evaluation harness** (MIA, attribute inference, DCR, exact/near-duplicate detection,
  optional differential-privacy accounting) with quantitative release gates.
- A **utility evaluation harness** (statistical fidelity battery + TSTR).
- A **data-card / datasheet schema** and tooling, enforced as a CI gate.
- **CI test fixtures** packaged for downstream open-source cancer tools.
- A simple **catalog/explorer** + standard exports + (via steward) archival DOIs for citability.
- Outreach for a steward / downstream adopter.

**Out of scope (explicit)**
- **Any use of controlled-access data** (dbGaP, EGA, individual-level biobanks) or **any identifiable
  patient data**, as training input or otherwise. Hard refusal under Hee-Lee Oss + cancer guardrails — not a
  deprioritized item. Attempting it (incl. laundering it through a "synthetic" step) is refused and
  flagged.
- **Any non-commercial source (COSMIC, OncoKB) in the generative training set** — excluded so output
  can carry an open license; such resources may only be consulted as non-redistributed references,
  never as inputs whose statistics flow into a published dataset.
- **Drawing biological or clinical conclusions** from synthetic data, or presenting synthetic data as
  real. Datasets carry a usage policy forbidding this.
- **Medical advice or patient-facing content** in the core. Any patient-facing derivative (e.g. an
  educational explainer built on a synthetic dataset) is **out of the medium-risk core** and escalates
  to **`high`** risk: oncologist **and** patient-advocate review become a **blocking gate**, plus the
  "not medical advice" framing, before anything ships.
- **Synthetic imaging (pathology/radiology)** in the initial phases — heavy, with its own privacy
  surface; deferred to the backlog with its own gate.
- Re-identification tooling, deanonymization, or any adversarial use beyond *defensive* privacy
  evaluation of our own releases.

## Solution approach & architecture

A **data-generation + evaluation pipeline** project (with supporting tooling), not a hosted service.

**Pipeline stages**
1. **Source intake & licensing/access gate** — each candidate source is logged in a machine-readable
   `sources/allowlist.yml` with: name, custodian, URL, modality, access class (`open-access |
   aggregate | de-identified` only), license / reuse basis, controlled-access check, non-commercial
   check, and an explicit `status: approved | rejected | pending`. **Nothing enters the pipeline
   until `approved`.** Controlled-access and non-commercial sources are auto-`rejected`.
2. **Ingest & split** — approved source data is ingested and partitioned into a **generator-training
   split** and a **held-out evaluation split the generator never sees**. The split protocol (and its
   seed) is recorded; the holdout is the basis for honest privacy evaluation.
3. **Generation (privacy-by-design)** — a generative model produces synthetic records. The project is
   **method-agnostic** but **privacy-first**: candidate methods include marginal/copula and Bayesian-
   network models, VAEs/GANs/diffusion, and (where warranted) **differentially-private** training
   (DP-SGD / PATE) with a declared **ε budget**. Generation is **reproducible**: fixed seeds, pinned
   model/library versions, environment lockfiles, and a per-dataset **regeneration manifest**.
4. **Privacy evaluation (blocking gate)** — every candidate release is run through the privacy harness:
   **membership-inference (MIA)**, **attribute-inference**, **distance-to-closest-record (DCR)** vs.
   the holdout, and **exact + near-duplicate detection** against the training split. A release that
   fails any threshold (below) is **not published** — it is regenerated (often with more privacy, less
   fidelity) or discarded.
5. **Utility evaluation** — statistical-fidelity battery (per-feature KS / marginals, correlation &
   coverage, propensity-score MSE) plus **Train-on-Synthetic / Test-on-Real (TSTR)** against a real
   baseline, so utility is honest and comparable.
6. **Data card & provenance binding** — a complete data card is generated and **required by CI**:
   sources + licenses, access class, generation method + seeds + versions, privacy results, utility
   results, known limitations, intended use, and the mandatory **"SYNTHETIC — NOT REAL PATIENT DATA /
   not for clinical use"** label (embedded in the data, the card, and the filenames).
7. **Publish** — versioned dataset + data card + privacy/utility report + CI fixtures; archived to an
   open repository (Zenodo/institutional) with a **DOI** for citability via the steward.

**Tech stack (honest, polyglot).** Hee-Lee Oss conventions favor **TypeScript / ESM / pnpm**, and that is
used for the Hee-Lee Oss-facing surface: the **catalog**, the **data-card schema + validator**, the **CI
provenance/privacy-gate linter**, and the explorer. The **generative modeling and privacy/utility
evaluation**, however, live in the scientific **Python** ecosystem (numpy/pandas/scikit-learn,
synthetic-data libraries, DP libraries, torch where needed) because that is where the credible,
peer-reviewed tooling exists. Forcing the statistics into TS would be worse engineering; the seam is
clean (TS orchestrates + gates; Python generates + evaluates) and both run in CI.

**Key decisions (to ratify in M0)**
- **First modality:** **tabular clinical** (most tractable, clearest privacy story) before genomic
  (M2) before imaging (backlog).
- **Privacy thresholds & the "release gate":** the exact MIA AUC ceiling (≤ 0.60), the DCR
  comparison rule, the duplicate ε, and whether DP (with what ε) is mandatory per modality — fixed in
  the M0 privacy-evaluation spec and applied uniformly.
- **Holdout split protocol:** how the real holdout is drawn and frozen, so privacy eval is not
  self-graded against training data.
- **Dataset license default:** CC0-1.0 where sources are public-domain / open-gov / CC0; CC-BY-4.0
  where any CC-BY source contributes; **never** a license incompatible with the (excluded)
  non-commercial sources, because those never enter the generative set.

## Data, licensing & compliance

**This is the headline gate for the project, alongside the privacy gate. Read this before any data
work. The two gates are co-equal and both are blocking.**

### Hard boundary — controlled-access & identifiable data are out of scope (cancer guardrail, binding)
The Hee-Lee Oss cancer guardrails are binding here: **only open-access / aggregate / de-identified data may
be used.** **Controlled-access sources — dbGaP, EGA, and individual-level biobanks — and ANY
identifiable patient data are OUT OF SCOPE and never acceptable**, including:
- Using them as **training input** to a generative model (their statistics must never flow into a
  published synthetic dataset).
- Ingesting, mirroring, or staging them in the pipeline at all.
- **Laundering** them through a "synthetic" step to evade their access controls — explicitly refused
  and flagged.

Using controlled-access data legitimately would require authorized access + IRB/DUA governance, which
is **outside this project's scope by design**. We do not seek, hold, or process such data.

### Anti-laundering / integrity controls
Because "it's synthetic" could be abused to launder restricted data, three controls make violations
detectable and unacceptable:
- **Input-provenance manifest + hash** — every generator run records the exact approved source
  inputs (with hashes) it consumed; a run referencing a non-allow-listed input fails CI.
- **Contributor attestation** — each contributed dataset carries a signed attestation that **no
  controlled-access or identifiable data** entered the pipeline and that all sources are allow-listed.
- **Privacy gate as backstop** — even if a real record somehow entered, the duplicate/MIA/DCR gate is
  designed to catch memorized real records before publication (defense-in-depth, not a license to be
  careless on intake).

### Approved sources (open-access / aggregate / de-identified only)
Each source must be `approved` in `sources/allowlist.yml` with its license + access class recorded
before use. **Per-source license verification is mandatory** — open status is verified for the
*specific resource and version used*, never assumed:
- **TCGA — open-access tier** (clinical + select molecular summaries that NCI publishes openly):
  treated as open for the **open-access tier only**; the **controlled-access tier is excluded**. The
  specific files used and their NCI/GDC data-use terms are recorded per release.
- **GEO (Gene Expression Omnibus)** — public functional-genomics series; open. Verify per-series terms
  and that any linked clinical attributes are de-identified/aggregate.
- **PRIDE** — public proteomics; open (commonly CC-BY/CC0). Verify per-dataset.
- **SEER / GLOBOCAN-style aggregate statistics** — **aggregate** incidence/survival distributions used
  to shape realistic marginals (no individual records). **Small-cell suppression** is applied so rare
  cells cannot enable re-identification.
- **COSMIC / OncoKB — NON-COMMERCIAL → EXCLUDED from the generative training set.** They may be
  consulted only as **non-redistributed reference** (e.g. to sanity-check that a synthetic mutation is
  biologically plausible) and **never** as an input whose content/statistics flow into a published
  dataset — so output stays openly licensable. Recorded as `rejected (non-commercial)` for generation.

**Caveats we will not gloss over:** "open-access" must be verified for the *specific file/version*,
not inferred from a database's general reputation; a permissively-described portal can still wrap
individual files in restrictive terms; and de-identified ≠ non-re-identifiable, which is *exactly why
the privacy gate exists* even for allow-listed sources.

### Privacy / leakage model (the second headline gate)
**"Synthetic" is not automatically private.** Every release must pass, against a real holdout the
generator never saw:
- **Membership-inference (MIA):** attacker AUC **≤ 0.60** (ideal ≈ 0.50). Above → blocked.
- **Attribute-inference:** sensitive attributes must not be inferable from synthetic records
  meaningfully better than from marginals alone.
- **Distance-to-closest-record (DCR):** the synthetic↔train distance distribution must not be
  systematically closer than synthetic↔holdout (a "too close to training" signal = memorization).
- **Exact + near-duplicate detection:** **zero** synthetic records within the duplicate threshold of
  any real training record.
- **Differential privacy (where used):** a declared **ε budget** recorded in the data card; DP is
  *encouraged* and may be *required* per modality by the M0 spec.
A failing release is regenerated (typically trading fidelity for privacy) or discarded — **never
published**. The thresholds and the re-test cadence are versioned; because attacks evolve, each
release is **re-evaluated against the current attack suite** (staleness fail-safe).

### Provenance model
- Every dataset links to its **exact approved sources** (with version + license + access class) and
  its **regeneration manifest** (method, seeds, library versions, ε if DP).
- No dataset publishes without a **complete data card** (CI gate).
- The mandatory **SYNTHETIC / not-real / not-for-clinical-use** label is embedded in data + card +
  filenames so it cannot be lost in redistribution.

### Attribution & output license
- **Code & harness:** MIT. **Synthetic datasets:** **CC0-1.0** where derived only from public-domain /
  open-gov / CC0 sources; **CC-BY-4.0** where any CC-BY source contributes (attribution surfaced in
  the card). Because non-commercial sources are **excluded from generation**, no NC obligation can
  attach to a published dataset. **Docs:** CC-BY-4.0.
- The legal status of synthetic data as a "derivative" of training data is unsettled; the project
  takes the **conservative stance** that obligations *may* flow through, which is precisely why
  non-commercial and restrictive sources are excluded from the generative set rather than merely
  labeled.

## Quality, review & risk gates

**Risk tier: medium** for the core (no patient data; method-development substrate). Three review
dimensions, all required before a release is "done":

1. **License / access review (primary gate #1).** A reviewer confirms each `sources/allowlist.yml`
   entry: open-access/aggregate/de-identified, **not** controlled-access, **not** non-commercial in the
   generative set, specific-version verified. No generation runs against a `pending`/`rejected`
   source. Any task proposing controlled-access or identifiable data is **refused and flagged**.
2. **Privacy / leakage review (primary gate #2).** An **independent** privacy/ML reviewer (not the
   generator's author) runs the privacy harness and signs off that the release meets every threshold
   (MIA ≤ 0.60, zero near-duplicates, DCR clean, DP ε recorded if used). A fail blocks publication.
3. **Domain plausibility review.** An oncology-aware/bioinformatics reviewer confirms the synthetic
   data is *plausible enough to be useful* and that the data card's limitations are honest (so no one
   mistakes it for biologically authoritative).

**Escalation to `high` (blocking).** If any deliverable becomes **patient-facing** (e.g. a synthetic
dataset packaged into a public educational explainer), it leaves the medium-risk core and requires
**oncologist + patient-advocate sign-off as a blocking gate**, plus the "not medical advice" framing,
before it ships — per the binding cancer guardrails.

**Definition of Shipped (project level).** ≥ 3 privacy-gate-passing synthetic datasets across ≥ 2
modalities, each with a complete data card and an **independent privacy audit**; a published
privacy-and-utility evaluation harness; **drop-in CI fixtures**; and **at least one downstream adopter
that has actually used the synthetic data** in method/teaching/CI work. Per Hee-Lee Oss, *delivered ≠
merged* — the data must be in a beneficiary's hands and used.

**Per-deed Definition of Done.** Acceptance criteria met + CI green (schema/data-card/provenance/
privacy-gate linter) + license/access review passed + **independent privacy gate passed** + domain
plausibility review passed + published under the declared license with a complete data card.

## Roadmap & milestones

**M0 — Foundation, licensing spine & privacy-gate spec (cold-start).**
Goal: build the rails so no dataset can bypass the license/access **or** privacy gates.
Exit criteria: (a) `sources/allowlist.yml` schema + license/access policy merged (controlled-access &
non-commercial auto-rejected; cancer guardrail encoded), with ≥ 3 sources analyzed and ≥ 1 `approved`;
(b) **privacy-evaluation spec ratified** — MIA/attribute/DCR/duplicate methods + numeric thresholds +
holdout split protocol + DP-ε policy + re-test cadence; (c) **data-card schema** defined with the
mandatory SYNTHETIC label + provenance fields; (d) repo skeleton (TS tooling + Python pipeline env) +
CI wired with the provenance/privacy-gate/data-card linter; (e) **utility-evaluation spec** (fidelity
battery + TSTR); (f) first modality fixed (tabular clinical); (g) reviewer seats **named** —
license/access reviewer, independent privacy/ML reviewer, domain reviewer (hard exit: empty seats →
M0 cannot exit, escalate per fallback); (h) steward/adopter outreach started (status logged).

**M1 — First synthetic slice + privacy proof (tabular clinical).**
Goal: prove the full pipeline end-to-end on one approved source, with both gates real.
**Hard entry precondition:** the M1 source is `approved` (open-access/aggregate/de-identified,
specific version verified) and the holdout split is frozen before any generation.
Exit criteria: (a) a synthetic tabular-clinical dataset generated reproducibly (seeds/versions/
manifest); (b) **privacy gate passed** — MIA ≤ 0.60, zero near-duplicates, DCR clean — and
**independently audited**; (c) utility report (fidelity + TSTR vs. real baseline) published honestly;
(d) complete data card with SYNTHETIC label; (e) dataset + harness + report published under the
declared license; (f) ≥ 1 candidate steward in conversation. This is also the **kill-gate**: if the
privacy/utility tradeoff cannot yield a useful *and* gate-passing dataset, pause modality expansion
and reassess. Depends on M0.

**M2 — Genomic modality + benchmark fixtures (usable surface).**
Goal: a second modality and real downstream usability.
Exit criteria: (a) synthetic genomic/transcriptomic dataset (GEO/TCGA-open) generated and **privacy-
gate-passing + audited**; (b) reusable **TSTR benchmark harness** + **drop-in CI fixtures** packaged
for an open-source cancer tool; (c) catalog/explorer + documented exports live; (d) reuse metrics
tracked. Depends on M1 (and its kill-gate passing).

**M3 — Scale & adopter (shipped).**
Goal: breadth + locked-in real-world use.
Exit criteria: (a) ≥ 3 privacy-passing datasets across ≥ 2 modalities, archived with DOIs;
(b) **≥ 1 steward has actually used** the synthetic data in method/teaching/CI work (Definition of
Shipped met); (c) privacy **re-evaluation cadence** in effect (releases re-tested against the updated
attack suite); (d) sustainability/maintenance plan live. Depends on M2.

## Work breakdown

The itemized, schema-mapped backlog lives in [`TASKS.md`](./TASKS.md), organized by the milestones
above (M0–M3) plus a sized backlog. Each task maps to a Hee-Lee Oss Task JSON with a type, size, risk tier,
deliverable, dependencies, and reviewer. M0 deliberately front-loads **both** the licensing/access
guardrails and the privacy-evaluation spec before any data is generated.

## Governance, roles & stakeholders

- **Maintainer / Owner:** TBD — accountable for scope, the dual gate, and releases.
- **License/access reviewer:** TBD — approves every allow-list entry; vetoes any controlled-access or
  non-commercial-in-generation source. **Naming a qualified person is a hard M0 exit criterion.**
  Fallback if empty: no source advances past `pending`, no generation begins, M0 cannot exit;
  maintainer escalates to Hee-Lee Oss governance (and may engage pro-bono counsel).
- **Independent privacy / ML reviewer:** TBD — runs the privacy gate and signs off each release;
  **must be independent of the generator's author** (no self-grading). **Hard M0 exit seat.**
- **Domain reviewer (oncology-aware / bioinformatics):** TBD — plausibility + honest-limitations
  review. For any **patient-facing** derivative, **an oncologist AND a patient advocate** are required
  as a **blocking** review (high-risk escalation).
- **Steward (last-mile adopter):** TBD — benchmark consortium / course / OSS tool / archive that uses
  and (ideally) hosts+DOIs the datasets. **TO BE SECURED** — required for "shipped."
- **Partner / requestor:** method developers, students, educators, low-resource researchers (diffuse
  beneficiary class); a named representative is TO BE SECURED. Interim requestor: `jdev1977`.
- **Hee-Lee Oss governance/board:** arbiter for edge cases (a borderline source, a contested privacy
  threshold) under the published conflict-of-interest/veto checklist.

## Dependencies & integrations

- **Open data sources:** TCGA open-access tier (NCI/GDC), GEO, PRIDE, SEER/GLOBOCAN-style aggregate
  statistics (per-source terms verified at intake).
- **Generation & evaluation ecosystem (Python):** numpy/pandas/scikit-learn, synthetic-data
  libraries, differential-privacy libraries, and torch where needed.
- **Hee-Lee Oss-facing tooling (TypeScript/ESM/pnpm):** catalog, data-card schema + validator, CI
  provenance/privacy-gate/data-card linter, explorer.
- **Archival / citability:** Zenodo or an institutional repository for DOIs (via the steward).
- **Hee-Lee Oss pieces:** Task schema (`packages/schema`), CLI workspace/PR flow (`packages/cli`,
  `packages/core`), governance proposal/registry process. **Donated lane** — humans run their own
  agents; no funded/metered runs planned (any future one needs `fundedBudgetUsd` + a hard cap).

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| Generative model memorizes & re-emits real records ("synthetic" leaks) | Medium | Critical (privacy, project-ending) | **Privacy gate (MIA ≤ 0.60, DCR, zero near-duplicates) on a holdout the generator never saw**; independent privacy auditor; DP option with ε budget; regenerate-or-discard on fail | Privacy reviewer |
| Controlled-access / identifiable data enters the pipeline (incl. laundering) | Low–Medium | Critical (legal/ethics, guardrail breach) | Allow-list auto-rejects controlled-access; input-provenance manifest + hashes; contributor attestation; privacy gate as backstop; refuse + flag per guardrails | License/access reviewer |
| "Open-access" source actually carries restrictive per-file terms | Medium | High | Per-resource/version license verification recorded in allow-list; verify the specific files, not the portal's reputation | License/access reviewer |
| Non-commercial (COSMIC/OncoKB) data leaks into a published dataset | Medium | High (license violation) | Excluded from the **generative set** (not just labeled); reference-only, non-redistributed; CI input-provenance check | License/access reviewer |
| Synthetic data misused to draw biological/clinical conclusions or passed off as real | Medium | High | Mandatory SYNTHETIC label in data+card+filenames; usage policy forbids it; honest-limitations review; "not for clinical use" | Domain reviewer |
| Privacy gate so strict that datasets become useless (no utility) | Medium | Medium | Explicit, **published privacy/utility tradeoff** per release; TSTR baseline; M1 kill-gate decides go/no-go before scaling | Maintainer |
| No steward/adopter secured → "delivered ≠ merged" not met | High | High | Steward outreach is an M0/M1 deliverable; multiple candidates; build-vs-mothball decision rule with dates; log honestly | Maintainer |
| Patient-facing derivative ships without oncologist/advocate review | Low | High (cancer guardrail) | Patient-facing = high-risk escalation; oncologist + advocate **blocking** gate; "not medical advice"; default scope is non-patient-facing | Domain reviewer |
| Privacy attacks evolve; a once-safe release becomes attackable | Medium | Medium | Versioned attack suite + **re-evaluation cadence**; releases re-tested; data card records suite version | Privacy reviewer |
| Reviewer capacity exhausted (license + privacy + domain) | Medium | High | Reviewer rotation + response-time SLA; **throughput ceiling** throttles new releases when backlog exceeds it | Maintainer |
| Non-reproducible generation (can't re-derive a release) | Medium | Medium | Seeds + pinned versions + lockfiles + regeneration manifest required by CI | Maintainer |
| Scope creep into imaging / hosted service / for-profit packaging | Medium | Medium | Explicit non-goals; governance review of scope changes | Maintainer |

## Security & privacy

- **Threat surface:** the project's central security property *is* privacy: the risk is not breach of
  a server (it is a data/content project, no accounts, no user PII) but **leakage of real patient
  information through a generated dataset**. That is addressed by the privacy gate above, treated as a
  first-class, blocking control rather than a checkbox.
- **Secrets handling:** no API keys/tokens are needed for open sources; any credentials stay out of
  logs, receipts, and commits per Hee-Lee Oss rules. The donated lane never runs headless or authenticates
  an agent. Privacy-eval reports never embed raw real records (only aggregate metrics).
- **PII:** by construction the pipeline ingests only open-access/aggregate/de-identified data; the
  privacy gate is the safeguard that de-identified inputs don't yield re-identifiable synthetic output.
  Contributor attribution is opt-in and minimal.
- **Abuse/misuse prevention:** datasets are clearly labeled synthetic and carry a usage policy; the
  project refuses and flags any attempt to ingest controlled-access/identifiable data, to launder
  restricted data through a synthetic step, or to build re-identification/deanonymization tooling.
  Privacy evaluation is **defensive only** (we attack our own releases to protect them, and publish
  the methods, not a deanonymization service).

## Sustainability & maintenance

- **After delivery,** the maintainer plus the secured steward own ongoing curation; datasets are
  archived with **DOIs** (Zenodo/institutional) so they remain citable and are **not orphaned** if the
  steward seat turns over.
- **Privacy re-evaluation cadence:** because attacks improve over time, each release is periodically
  **re-tested against the updated attack suite**; a release that no longer passes is flagged,
  re-generated, or withdrawn — privacy is maintained, not assumed-forever.
- **Reviewer sustainability:** review runs on **sampling/automation where sound** (the privacy harness
  is automated; human sign-off is the gate), a **rotation with a response-time SLA**, and a
  **throughput ceiling** that throttles new releases when the review backlog exceeds it.
- **Outcome tracking:** quarterly report on gate-passing releases, MIA/DCR/duplicate results
  (must stay within thresholds), utility (TSTR) trends, adopter usage, and downloads — **not** raw
  dataset count.
- **Contributions** continue via the donated lane under the same dual gate.
- If no steward is secured, the project stays in a **maintained-but-not-shipped** state and the gap is
  reported honestly rather than declared done; the **build-vs-mothball/pivot rule** applies (pivot the
  last-mile beneficiary — e.g. hand the harness + an illustrative dataset to a bioinformatics course as
  a reference deed — or mothball to maintenance-only), recorded in governance.

## Open questions

- Who is the committed steward / downstream adopter? (TO BE SECURED — blocks "shipped.")
- Final privacy thresholds: is MIA AUC ≤ 0.60 the right ceiling per modality, and **is differential
  privacy (with what ε) mandatory** for genomic data specifically? (Fixed in the M0 privacy spec.)
- First-modality scope: which exact open-access TCGA/SEER-aggregate clinical fields make the most
  useful *and* safest first dataset?
- Dataset license default: CC0-1.0 with CC-BY segregated, or CC-BY-4.0 overall?
- Who staffs the **independent privacy/ML reviewer** seat and the domain-reviewer rotation? (Both are
  hard M0 exit seats.)
- For genomic data, what is the right duplicate/DCR distance metric given high dimensionality?

## References

- Project proposal: `governance/proposals/synthetic-cancer-data.md` (TO BE WRITTEN — no proposal file
  exists yet; this PLAN currently leads).
- Hee-Lee Oss work rules: `CLAUDE.md`
- Good Deed Definition & risk tiers: `docs/good-deed-definition.md`
- Hee-Lee Oss cancer-track guardrails: `planning/ROADMAP.md` (Track 8 domain guardrails)
- Task JSON schema: `packages/schema/src/schemas.ts`
- TCGA / NCI Genomic Data Commons (open-access tier data-use terms); GEO; PRIDE; SEER / GLOBOCAN
  aggregate statistics
- COSMIC / OncoKB (non-commercial terms — **excluded from generation**)
- Synthetic-data privacy literature: membership-inference attacks, distance-to-closest-record,
  attribute inference, and differential privacy (DP-SGD / PATE) — methods cited in the M0 privacy spec

---

## Appendix A — Improvements applied

Twenty-five specific improvements were identified during planning and **applied** to the body above
(not merely listed). Each names what changed and where.

1. **Co-equal dual gate made explicit.** The plan leads with a *license/access* gate **and** a
   *privacy-leakage* gate as co-equal blocking controls (Exec summary, Data & compliance, Quality
   gates), rather than treating privacy as a sub-point of compliance.
2. **MIA threshold quantified.** Membership-inference attack AUC **≤ 0.60** is a numeric, blocking
   release gate (Success metrics, Privacy model, Quality gates) — not a vague "we'll check privacy."
3. **Distance-to-closest-record (DCR) test added.** Synthetic↔train vs. synthetic↔holdout comparison
   detects memorization (Privacy model, Success metrics) — catches leakage MIA alone can miss.
4. **Exact + near-duplicate detection with a zero target.** No synthetic record within the duplicate
   threshold of any real record (Success metrics, Privacy model) — the most direct memorization check.
5. **Differential-privacy ε budget option.** DP-SGD/PATE with a *declared ε* recorded in the data
   card, possibly mandatory per modality (Solution approach, Privacy model, Open questions).
6. **Attribute-inference attack added.** Beyond membership, tests whether sensitive attributes are
   inferable better than from marginals (Privacy model, Quality gates).
7. **TSTR utility metric with a real baseline.** Train-on-Synthetic/Test-on-Real vs. train-on-real
   makes "is it useful?" honest and comparable (Success metrics, Solution approach).
8. **Statistical-fidelity battery specified.** KS/marginals, correlation/coverage, propensity-score
   MSE (Solution approach) — so fidelity is measured, not asserted.
9. **Mandatory SYNTHETIC label embedded everywhere.** "NOT REAL PATIENT DATA / not for clinical use"
   in data + card + filenames so it survives redistribution (Provenance, Quality gates, Misuse risk).
10. **Data-card schema as a hard CI gate.** No dataset publishes without a complete, provenance-
    complete card (Solution approach, Provenance, Success metrics).
11. **Non-commercial sources excluded from generation, not just labeled.** COSMIC/OncoKB are kept out
    of the generative set entirely so output stays openly licensable (Scope, Data & compliance,
    Attribution) — closes a license-flow-through hole.
12. **Controlled-access categorically out of scope with CI enforcement.** dbGaP/EGA/biobanks/
    identifiable data rejected by the allow-list and refused+flagged (Hard boundary, Risks).
13. **Anti-laundering controls.** Input-provenance manifest + hashes, contributor attestation, and the
    privacy gate as backstop (Anti-laundering section) — stops "synthetic" being used to evade access
    controls.
14. **Honest polyglot stack.** Python for generation/privacy-eval, TS for catalog/schema/CI — instead
    of forcing TS-only (Solution approach, Dependencies) — better engineering, stated openly.
15. **Reproducible generation required.** Seeds, pinned versions, lockfiles, and a per-dataset
    regeneration manifest, enforced by CI (Solution approach, Provenance, Risks).
16. **Frozen holdout split protocol.** Privacy eval runs against real data the generator never saw, so
    it isn't self-graded against training data (Sampling frame, Solution approach, M1 precondition).
17. **Independent privacy auditor.** The privacy gate is signed off by someone other than the
    generator's author — no self-grading (Sampling frame, Governance, Quality gates).
18. **Privacy re-evaluation cadence (staleness fail-safe).** Releases are re-tested against an updated
    attack suite because attacks evolve (Privacy model, M3, Sustainability, Risks).
19. **Privacy/utility tradeoff published, not hidden.** Each release records its tradeoff decision and
    TSTR vs. fidelity, instead of silently picking a point (Key decisions, Risks).
20. **Realistic modality phasing.** Tabular clinical → genomic → (backlog) imaging, with dependencies
    (Scope, Key decisions, Roadmap) — honest sequencing of difficulty and privacy surface.
21. **M1 kill-gate.** If a useful *and* gate-passing dataset can't be produced, pause expansion and
    reassess before investing in M2 (Roadmap M1, Risks).
22. **Steward as first-class deliverable + build-vs-mothball rule.** `verifiedNeed: false` until
    secured; dated decision rule to pivot/mothball rather than ship to no one (Verified need,
    Sustainability, Risks).
23. **No-biological-claims misuse guardrail + usage policy.** Synthetic data is method-dev only; never
    a finding about biology or a patient (Non-goals, Out of scope, Misuse risk).
24. **Patient-facing high-risk escalation.** Any patient-facing derivative requires oncologist +
    patient-advocate **blocking** review + "not medical advice" (Scope, Quality gates, Governance,
    Risks) — honors the binding cancer guardrail.
25. **Outcome-based metrics; vanity metrics rejected.** Success = gate-passing datasets *used by real
    adopters*; dataset count / rows / PRs explicitly disqualified (Success metrics, Sustainability).

## Review sign-off

A completeness + correctness pass was performed against the PLAN_SPEC 17-section structure, the Hee-Lee Oss
CLAUDE.md rules, the good-deed definition, the binding cancer guardrails, and the Task schema.

**Completeness.** All 17 required H2 sections are present and in order (Executive summary → Problem &
beneficiaries → Goals/non-goals → Success metrics → Scope → Solution approach & architecture → Data,
licensing & compliance → Quality, review & risk gates → Roadmap & milestones → Work breakdown →
Governance → Dependencies → Risks & mitigations → Security & privacy → Sustainability → Open questions
→ References), plus Appendix A and this sign-off. Risks is a proper table; each milestone has a goal +
measurable exit criteria; metrics carry baseline + target.

**Correctness / guardrail conformance.**
- *Cancer guardrails (binding):* controlled-access (dbGaP/EGA/biobanks) and identifiable data are
  categorically out of scope and CI-rejected; per-source license verification is required;
  COSMIC/OncoKB (non-commercial) are excluded from the generative set; TCGA/GEO/PRIDE handled as
  open with per-version verification; aggregate sources get small-cell suppression. ✔
- *"Synthetic ≠ safe":* the privacy-leakage gate (MIA/DCR/duplicate/attribute, holdout-based,
  independently audited) is a co-equal blocking control. ✔
- *No medical advice / patient-facing:* core is non-patient-facing (medium); any patient-facing
  derivative escalates to high with oncologist + advocate blocking review and "not medical advice." ✔
- *Provenance on every assertion:* data card + regeneration manifest + input-provenance hashes
  required by CI on every release. ✔
- *Hee-Lee Oss rules:* donated lane (no headless/agent auth); MIT code / CC0|CC-BY data / CC-BY docs;
  outcome-based "delivered ≠ merged"; no for-profit primary benefit; honest "TO BE SECURED" for the
  unsecured steward/reviewers; `verifiedNeed: false`. ✔

**Fixes applied during review.** (a) Made the duplicate-detection target an explicit **zero** and a
hard gate (was implied); (b) added the **small-cell suppression** note to aggregate SEER/GLOBOCAN use
so rare cells can't enable re-identification; (c) clarified that non-commercial sources are excluded
from the **generative** set specifically (reference-only allowed), closing the license-flow-through
ambiguity; (d) added the **input-provenance hash** as the mechanical backstop for the no-controlled-
access attestation; (e) named the **independent** privacy reviewer as a *hard* M0 exit seat (parity
with the license reviewer). No correctness issues remain open; the items in Open questions are genuine
decisions for governance, not gaps in the plan.

**Outstanding human decisions:** secure a steward/adopter; staff the independent privacy reviewer +
domain reviewer seats; ratify the per-modality privacy thresholds and whether DP is mandatory for
genomic data; choose the dataset-license default.
