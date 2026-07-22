# TASKS — synthetic-cancer-data

> Status: Draft · Version: 0.2.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Itemized backlog for **synthetic-cancer-data** (slug: `synthetic-cancer-data`): open, openly-licensed
**synthetic** cancer datasets for safe method development — generated only from open-access / aggregate
/ de-identified sources, each release gated on a quantitative **privacy-leakage** evaluation. See
[`PLAN.md`](./PLAN.md) for full context, the **dual gate** (license/access **and** privacy), and the
roadmap (M0–M3).

This is a **medium** risk-tier project on two surfaces — **license/access compliance** and
**privacy-leakage**. **Controlled-access (dbGaP/EGA/biobanks) and any identifiable patient data are
categorically OUT OF SCOPE** and any task proposing them is **refused and flagged**. **Non-commercial
sources (COSMIC/OncoKB) are excluded from the generative set.** Any **patient-facing** derivative
escalates to **`high`** risk and requires **oncologist + patient-advocate blocking review**. No
steward/adopter or reviewer is yet secured, so all tasks carry `verifiedNeed: false` and (where the
beneficiary is the diffuse class) `requestor: jdev1977` / `TO BE SECURED`.

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against
`packages/schema/src/schemas.ts`. Field mapping:

- **id** — stable slug `synthetic-cancer-data-<area>-NNN` (the table ID).
- **title** — the table Title.
- **project** — `synthetic-cancer-data`.
- **type** — one of `code | research | writing | data | design-spec | maintenance` (table "Type").
- **lane** — `donated` for all tasks here (the proposal's lane). Any future metered generation run
  would be `funded` and **must** add `fundedBudgetUsd` with a hard cap.
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["cancer-research","synthetic-data","privacy","bioinformatics","software"]`.
- **riskTier** — `low | medium | high`. License/access + privacy + generation tasks are **medium**;
  pure scaffolding/docs are **low**; any **patient-facing** derivative is **high** (oncologist +
  advocate sign-off).
- **urgent** — boolean (default `false`; no urgent tasks at cold-start).
- **deliverable** — `pr | dataset | document | translation` (table "Deliverable").
- **tokenEstimate** — `small | medium | large` (table "Size").
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — `jdev1977` / beneficiary class until a named steward is secured (`TO BE SECURED`).
- **verifiedNeed** — **`false`** everywhere (no committed adopter/steward yet; the *gap* is real but
  the last-mile beneficiary is TO BE SECURED).
- **outputLicense** — `MIT` (code/harness), `CC0-1.0` (datasets from PD/open-gov/CC0 sources) or
  `CC-BY-4.0` (datasets incorporating CC-BY sources; also docs).

Size legend: small ≈ `small`, med ≈ `medium`, large ≈ `large`.
Reviewers: **License/access reviewer**, **Privacy reviewer** (independent ML/privacy; ≠ generator
author), **Domain reviewer** (oncology-aware/bioinformatics), **Maintainer**. For any patient-facing
item: **Oncologist + Patient advocate** (HIGH-tier, blocking — **TO BE SECURED**).

> **Standing guardrails on every data/generation task:** (1) no source is touched until its
> `sources/allowlist.yml` entry is `approved`; (2) controlled-access / identifiable data is refused +
> flagged, full stop; (3) non-commercial sources are excluded from the generative set; (4) **no
> dataset publishes until it passes the privacy gate (MIA ≤ 0.60, zero near-duplicates, DCR clean) and
> ships a complete data card with the SYNTHETIC label.**

---

## Milestone M0 — Foundation, licensing spine & privacy-gate spec (cold-start)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| synthetic-cancer-data-license-001 | Source allow-list schema + license/access policy (controlled-access & non-commercial auto-rejected) | design-spec | small | medium | document | — | License/access reviewer |
| synthetic-cancer-data-privacy-002 | Privacy-evaluation specification (MIA/attribute/DCR/duplicate + thresholds + holdout split + DP-ε policy + re-test cadence) | design-spec | medium | medium | document | — | Privacy reviewer + Maintainer |
| synthetic-cancer-data-datacard-003 | Data-card / datasheet schema (mandatory SYNTHETIC label + provenance + privacy/utility fields) | design-spec | small | low | document | — | Maintainer + Domain reviewer |
| synthetic-cancer-data-repo-004 | Repo skeleton (TS tooling + Python pipeline env) + CI with provenance/privacy-gate/data-card linter | code | medium | low | pr | 001, 002, 003 | Maintainer |
| synthetic-cancer-data-utility-005 | Utility-evaluation spec (fidelity battery + TSTR with real baseline) | design-spec | small | medium | document | 002 | Privacy reviewer + Domain reviewer |
| synthetic-cancer-data-sources-006 | Analyze & record first ≥3 candidate sources (≥1 approved open-access/aggregate) | research | medium | medium | document | 001 | License/access reviewer |
| synthetic-cancer-data-partner-007 | Steward/adopter outreach + reviewer-seat staffing (license + privacy + domain) | research | small | low | document | — | Maintainer |

**Acceptance criteria (key M0 tasks)**

- **synthetic-cancer-data-license-001** (allow-list + policy)
  - `sources/allowlist.yml` schema records: name, custodian, URL, modality, **access class
    (`open-access | aggregate | de-identified` only)**, license/reuse basis, controlled-access check,
    non-commercial check, specific-version, and `status: approved | rejected | pending`.
  - Policy text states **controlled-access (dbGaP/EGA/individual biobanks) and identifiable data are
    categorically `rejected`** and that any task proposing them is refused + flagged.
  - Policy states **non-commercial sources (COSMIC/OncoKB) are `rejected` for the generative set**
    (reference-only, non-redistributed allowed); records the per-version verification requirement
    ("open-access" verified for the specific file, not assumed).
  - Reviewed and signed off by the License/access reviewer.

- **synthetic-cancer-data-privacy-002** (privacy-evaluation spec — the second headline gate)
  - Defines the attack battery: **membership-inference (MIA)**, **attribute-inference**,
    **distance-to-closest-record (DCR)**, and **exact + near-duplicate detection**.
  - Sets numeric **blocking thresholds**: MIA AUC **≤ 0.60**; **zero** synthetic records within the
    duplicate threshold of a real record; DCR synthetic↔train not systematically closer than
    synthetic↔holdout; attribute-inference not better than marginals.
  - Fixes the **frozen holdout split protocol** (generator never sees the holdout) and the requirement
    that the auditor be **independent of the generator's author**.
  - States the **differential-privacy policy** (ε budget recorded; whether mandatory per modality) and
    the **re-evaluation cadence** (releases re-tested against an updated attack suite).
  - Reviewed and signed off by the Privacy reviewer.

- **synthetic-cancer-data-datacard-003** (data-card schema)
  - Required fields: sources + licenses + access class, generation method + **seeds + library
    versions + ε (if DP)**, privacy-gate results, utility results, known limitations, intended use,
    and the mandatory **"SYNTHETIC — NOT REAL PATIENT DATA / not for clinical use"** label.
  - Card is machine-validatable; a missing/incomplete card is a CI failure (no card → not published).
  - Includes the **no-biological/clinical-claims usage policy** statement.

- **synthetic-cancer-data-repo-004** (skeleton + CI gates)
  - TS/ESM/pnpm tooling workspace + a pinned Python pipeline environment (lockfiles) coexist; both run
    in CI; `pnpm build && pnpm test && pnpm lint` green.
  - CI **provenance/privacy-gate/data-card linter** fails the build if: a run references a
    non-allow-listed input; a dataset lacks a complete data card; or a release lacks recorded
    privacy-gate results.
  - Regeneration manifest (seeds/versions/inputs+hashes) emitted per generation run.

**M0 Definition of Done:** allow-list schema + license/access policy merged (controlled-access &
non-commercial auto-rejected; cancer guardrail encoded) with ≥ 3 sources analyzed and ≥ 1 `approved`;
**privacy-evaluation spec ratified with numeric thresholds + holdout protocol + DP/re-test policy**;
data-card schema defined with the SYNTHETIC label; repo skeleton + CI gates live and green;
utility-eval spec written; steward/adopter outreach started; **license/access reviewer AND independent
privacy reviewer AND domain reviewer seats named** (hard exit — empty seats mean M0 cannot exit;
escalate per the PLAN fallback).

---

## Milestone M1 — First synthetic slice + privacy proof (tabular clinical)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| synthetic-cancer-data-pipeline-008 | Privacy-by-design generation pipeline for tabular clinical (reproducible: seeds/versions/manifest) | code | large | medium | pr | 004, 006 | Maintainer + Privacy reviewer |
| synthetic-cancer-data-privacyharness-009 | Implement the privacy-evaluation harness (MIA/attribute/DCR/duplicate) per the M0 spec | code | large | medium | pr | 002, 004 | Privacy reviewer |
| synthetic-cancer-data-utilityharness-010 | Implement the utility-evaluation harness (fidelity battery + TSTR) | code | medium | medium | pr | 005, 004 | Domain reviewer + Maintainer |
| synthetic-cancer-data-dataset-011 | Generate synthetic tabular-clinical dataset v0 (passes the privacy gate) | data | large | medium | dataset | 008, 009, 010 | Privacy reviewer + Domain reviewer |
| synthetic-cancer-data-audit-012 | Independent privacy audit + utility report + complete data card for v0 | research | medium | medium | document | 011 | Privacy reviewer (independent) |
| synthetic-cancer-data-partner-013 | Identify & engage ≥1 candidate steward/adopter for the synthetic fixtures | research | small | low | document | 007 | Maintainer |

**Acceptance criteria (key M1 tasks)**

- **synthetic-cancer-data-pipeline-008** (generation pipeline)
  - Consumes **only** `approved` open-access/aggregate/de-identified inputs; CI input-provenance check
    blocks any non-allow-listed input.
  - **Holdout is frozen before generation**; the generator never sees it.
  - Generation is **reproducible**: fixed seeds, pinned versions, lockfiles, and a regeneration
    manifest (inputs + hashes) emitted per run.
  - Supports a privacy-by-design method (and a DP option with declared ε per the M0 spec).

- **synthetic-cancer-data-privacyharness-009** (privacy harness)
  - Implements MIA (balanced member/non-member from train vs. holdout), attribute-inference, DCR
    (synthetic↔train vs. synthetic↔holdout), and exact + near-duplicate detection.
  - Emits a machine-readable privacy report with pass/fail against the M0 thresholds; **no raw real
    records** are embedded in the report (aggregate metrics only).
  - Wired as a **blocking** CI gate: a failing dataset cannot be marked publishable.

- **synthetic-cancer-data-dataset-011** (first dataset, gate-passing)
  - Synthetic tabular-clinical dataset generated from the approved M1 source.
  - **Privacy gate passed:** MIA AUC ≤ 0.60, **zero** near-duplicates to any real record, DCR clean.
  - Carries the mandatory SYNTHETIC label and is reproducible from its manifest.
  - Does **not** publish until 012's independent audit signs off.

- **synthetic-cancer-data-audit-012** (independent audit + report + card — the kill-gate)
  - The privacy gate is **re-run / signed off by a reviewer independent of the generator's author**
    (no self-grading).
  - Utility report (fidelity + **TSTR vs. a real baseline**) published honestly, with the
    privacy/utility **tradeoff stated** rather than hidden.
  - Complete data card attached; dataset published under the declared license.
  - **Kill-gate:** if no useful *and* gate-passing dataset can be produced, M2 expansion **pauses** and
    the approach is reassessed (recorded).

**M1 Definition of Done:** end-to-end pipeline proven on one approved open-access source; the privacy
harness + utility harness implemented and running in CI; a synthetic tabular-clinical dataset that
**passes the privacy gate and an independent audit**, with an honest utility report and a complete
data card, published under the declared license; ≥ 1 candidate steward in conversation; the M1
**kill-gate** evaluated (go/no-go for M2).

---

## Milestone M2 — Genomic modality + benchmark fixtures (usable surface)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| synthetic-cancer-data-genomic-014 | Synthetic genomic/transcriptomic generator (GEO/TCGA-open) + privacy eval for high-dim data | code | large | medium | pr | 011, 012 | Maintainer + Privacy reviewer |
| synthetic-cancer-data-dataset-015 | Generate synthetic expression dataset v0 (passes privacy gate + independent audit) | data | large | medium | dataset | 014 | Privacy reviewer + Domain reviewer |
| synthetic-cancer-data-fixtures-016 | Package drop-in CI test fixtures + TSTR benchmark harness for an OSS cancer tool | code | medium | low | pr | 011, 015 | Maintainer |
| synthetic-cancer-data-explorer-017 | Catalog/explorer over datasets + data cards + documented exports (no accounts/PII) | code | medium | low | pr | 011, 015 | Maintainer |
| synthetic-cancer-data-metrics-018 | Reuse-metrics tracking (downloads/fixture installs) + quarterly outcome report template | maintenance | small | low | document | 017 | Maintainer |

**Acceptance criteria (key M2 tasks)**

- **synthetic-cancer-data-genomic-014** (genomic generator + high-dim privacy)
  - Generates synthetic expression/mutation matrices from `approved` GEO/TCGA-open sources only.
  - Defines an appropriate **duplicate/DCR distance metric for high-dimensional** data (per the PLAN
    open question) and applies the privacy gate with it.
  - Differential privacy applied if the M0 spec makes it mandatory for genomic data (ε recorded).

- **synthetic-cancer-data-fixtures-016** (CI fixtures + benchmark)
  - Fixtures install cleanly and run in an example open-source cancer tool's CI **with no data-access
    agreement**.
  - TSTR benchmark harness reusable by downstream projects; documented usage + license metadata.

- **synthetic-cancer-data-explorer-017** (catalog/explorer)
  - Browse each dataset with its **data card, privacy results, and license** surfaced; links to raw
    exports.
  - Static / no-account; collects **no** visitor PII.

**M2 Definition of Done:** a second (genomic) modality generated and **privacy-gate-passing +
independently audited**; reusable CI fixtures + TSTR benchmark packaged for a real OSS tool; catalog/
explorer + documented exports live; reuse metrics tracked.

---

## Milestone M3 — Scale & adopter (shipped)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| synthetic-cancer-data-scale-019 | ≥3 datasets across ≥2 modalities, archived with DOIs (privacy gate maintained) | data | large | medium | dataset | 015, 016 | Privacy + Domain reviewers |
| synthetic-cancer-data-adopter-020 | Secure steward adoption + ≥1 documented downstream use of the synthetic data | research | medium | low | document | 013, 016 | Maintainer |
| synthetic-cancer-data-recadence-021 | Privacy re-evaluation cadence: re-test published releases against the updated attack suite | maintenance | medium | medium | document | 015, 019 | Privacy reviewer |
| synthetic-cancer-data-sustain-022 | Sustainability/maintenance plan (reviewer rotation + throughput ceiling + outcome tracking) | writing | small | low | document | 020 | Maintainer |

**Acceptance criteria (key M3 tasks)**

- **synthetic-cancer-data-adopter-020** (closed loop — the deed)
  - A named steward (benchmark consortium / course / OSS tool / archive) **commits to adopt** and
    actually **uses** the synthetic data in method/teaching/CI work; `verifiedNeed` flips to `true`.
  - ≥ 1 concrete downstream use is documented.
  - Driven by a **dated partner-acquisition plan**; if no adopter is secured by the decision date, the
    **build-vs-mothball/pivot rule** (PLAN) is applied and recorded — pivot the last-mile beneficiary
    (e.g. hand the harness + an illustrative dataset to a bioinformatics course) or mothball to
    maintenance-only, rather than declare "shipped" with no real beneficiary.

- **synthetic-cancer-data-recadence-021** (privacy staleness fail-safe)
  - Published releases are **re-tested against the updated attack suite** on the defined cadence; a
    release that no longer passes is flagged, regenerated, or withdrawn.
  - The data card records the attack-suite version each release passed.

**M3 Definition of Done (project "shipped"):** ≥ 3 privacy-gate-passing datasets across ≥ 2 modalities
with DOIs; the privacy + utility harnesses and CI fixtures published; **≥ 1 steward has actually used**
the synthetic data (Definition of Shipped met); privacy re-evaluation cadence in effect; sustainability
plan live. *(Gated on a secured adopter — TO BE SECURED.)*

---

## Backlog / future (sized, unscheduled)

| ID | Title | Type | Size | Risk | Deliverable | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| synthetic-cancer-data-imaging-023 | Synthetic pathology/radiology patches | code | large | medium | pr | Heavy; own privacy surface; gate per PLAN before starting |
| synthetic-cancer-data-multiomics-024 | Linked multi-omics synthetic records (clinical + expression + mutation) | code | large | medium | pr | Correlated generation; harder privacy/utility tradeoff |
| synthetic-cancer-data-proteomics-025 | Synthetic proteomics dataset from PRIDE-open | data | medium | medium | dataset | Verify per-dataset PRIDE license |
| synthetic-cancer-data-notes-026 | Synthetic de-identified-style clinical notes (text) | code | large | medium | pr | High memorization risk; DP + strict privacy gate mandatory |
| synthetic-cancer-data-edu-027 | Patient-facing educational explainer built on a synthetic dataset | writing | medium | **high** | document | **Oncologist + patient-advocate blocking review + "not medical advice"** |
| synthetic-cancer-data-dp-028 | Formal differential-privacy training option (DP-SGD/PATE) with ε accounting across modalities | code | medium | medium | pr | Strengthens the privacy gate; ε recorded in data cards |

---

---

## Generated task index

> Auto-generated by Hee-Lee Oss task-decomposition on 2026-06-29. All 28 files in `tasks/` are schema-valid.

| File | Title | Type | Size | Risk | Deliverable | Priority | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [synthetic-cancer-data-license-001.json](tasks/synthetic-cancer-data-license-001.json) | Source allow-list schema + license/access policy | design-spec | small | medium | document | high | M0 |
| [synthetic-cancer-data-privacy-002.json](tasks/synthetic-cancer-data-privacy-002.json) | Privacy-evaluation specification | design-spec | medium | medium | document | high | M0 |
| [synthetic-cancer-data-datacard-003.json](tasks/synthetic-cancer-data-datacard-003.json) | Data-card / datasheet schema | design-spec | small | low | document | high | M0 |
| [synthetic-cancer-data-repo-004.json](tasks/synthetic-cancer-data-repo-004.json) | Repo skeleton + CI gates | code | medium | low | pr | high | M0 |
| [synthetic-cancer-data-utility-005.json](tasks/synthetic-cancer-data-utility-005.json) | Utility-evaluation spec | design-spec | small | medium | document | high | M0 |
| [synthetic-cancer-data-sources-006.json](tasks/synthetic-cancer-data-sources-006.json) | Analyze & record first ≥3 candidate sources | research | medium | medium | document | high | M0 |
| [synthetic-cancer-data-partner-007.json](tasks/synthetic-cancer-data-partner-007.json) | Steward/adopter outreach + reviewer-seat staffing | research | small | low | document | high | M0 |
| [synthetic-cancer-data-pipeline-008.json](tasks/synthetic-cancer-data-pipeline-008.json) | Privacy-by-design generation pipeline (tabular clinical) | code | large | medium | pr | high | M1 |
| [synthetic-cancer-data-privacyharness-009.json](tasks/synthetic-cancer-data-privacyharness-009.json) | Privacy-evaluation harness (MIA/attribute/DCR/duplicate) | code | large | medium | pr | high | M1 |
| [synthetic-cancer-data-utilityharness-010.json](tasks/synthetic-cancer-data-utilityharness-010.json) | Utility-evaluation harness (fidelity + TSTR) | code | medium | medium | pr | high | M1 |
| [synthetic-cancer-data-dataset-011.json](tasks/synthetic-cancer-data-dataset-011.json) | Synthetic tabular-clinical dataset v0 | data | large | medium | dataset | high | M1 |
| [synthetic-cancer-data-audit-012.json](tasks/synthetic-cancer-data-audit-012.json) | Independent privacy audit + utility report + data card v0 | research | medium | medium | document | high | M1 |
| [synthetic-cancer-data-partner-013.json](tasks/synthetic-cancer-data-partner-013.json) | Identify & engage ≥1 candidate steward/adopter | research | small | low | document | medium | M1 |
| [synthetic-cancer-data-genomic-014.json](tasks/synthetic-cancer-data-genomic-014.json) | Synthetic genomic/transcriptomic generator (GEO/TCGA-open) | code | large | medium | pr | medium | M2 |
| [synthetic-cancer-data-dataset-015.json](tasks/synthetic-cancer-data-dataset-015.json) | Synthetic expression dataset v0 | data | large | medium | dataset | medium | M2 |
| [synthetic-cancer-data-fixtures-016.json](tasks/synthetic-cancer-data-fixtures-016.json) | Drop-in CI test fixtures + TSTR benchmark harness | code | medium | low | pr | medium | M2 |
| [synthetic-cancer-data-explorer-017.json](tasks/synthetic-cancer-data-explorer-017.json) | Catalog/explorer over datasets + data cards | code | medium | low | pr | medium | M2 |
| [synthetic-cancer-data-metrics-018.json](tasks/synthetic-cancer-data-metrics-018.json) | Reuse-metrics tracking + quarterly outcome report template | maintenance | small | low | document | medium | M2 |
| [synthetic-cancer-data-scale-019.json](tasks/synthetic-cancer-data-scale-019.json) | ≥3 datasets across ≥2 modalities, archived with DOIs | data | large | medium | dataset | medium | M3 |
| [synthetic-cancer-data-adopter-020.json](tasks/synthetic-cancer-data-adopter-020.json) | Secure steward adoption + ≥1 documented downstream use | research | medium | low | document | medium | M3 |
| [synthetic-cancer-data-recadence-021.json](tasks/synthetic-cancer-data-recadence-021.json) | Privacy re-evaluation cadence | maintenance | medium | medium | document | medium | M3 |
| [synthetic-cancer-data-sustain-022.json](tasks/synthetic-cancer-data-sustain-022.json) | Sustainability/maintenance plan | writing | small | low | document | medium | M3 |
| [synthetic-cancer-data-imaging-023.json](tasks/synthetic-cancer-data-imaging-023.json) | Synthetic pathology/radiology patches | code | large | medium | pr | low | Backlog |
| [synthetic-cancer-data-multiomics-024.json](tasks/synthetic-cancer-data-multiomics-024.json) | Linked multi-omics synthetic records | code | large | medium | pr | low | Backlog |
| [synthetic-cancer-data-proteomics-025.json](tasks/synthetic-cancer-data-proteomics-025.json) | Synthetic proteomics dataset from PRIDE-open | data | medium | medium | dataset | low | Backlog |
| [synthetic-cancer-data-notes-026.json](tasks/synthetic-cancer-data-notes-026.json) | Synthetic de-identified-style clinical notes (text) | code | large | medium | pr | low | Backlog |
| [synthetic-cancer-data-edu-027.json](tasks/synthetic-cancer-data-edu-027.json) | Patient-facing educational explainer (HIGH risk — oncologist + advocate required) | writing | medium | **high** | document | low | Backlog |
| [synthetic-cancer-data-dp-028.json](tasks/synthetic-cancer-data-dp-028.json) | Formal DP training (DP-SGD/PATE) with ε accounting | code | medium | medium | pr | low | Backlog |

> **Seed preserved:** `synthetic-cancer-data-license-001.json` existed prior to decomposition and is included unchanged.
> **Fan-out:** none — tasks map 1:1 to backlog rows with no explicit enumerated fan-out dimensions.
> **Guardrail note:** `synthetic-cancer-data-edu-027` is the only `high` risk-tier task; it requires oncologist + patient-advocate blocking review before any work begins, per the binding Hee-Lee Oss cancer guardrails.

---

## Example task JSON

Schema-valid Task JSON for the first M0 task (`synthetic-cancer-data-license-001`):

```json
{
  "id": "synthetic-cancer-data-license-001",
  "title": "Source allow-list schema + license/access policy (controlled-access & non-commercial auto-rejected)",
  "project": "synthetic-cancer-data",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["cancer-research", "synthetic-data", "privacy", "data-licensing", "software"],
  "riskTier": "medium",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "small",
  "status": "open",
  "context": "synthetic-cancer-data produces open, openly-licensed SYNTHETIC cancer datasets so researchers, students, and open-source tool-builders can develop and test methods without touching real patient data. The binding Hee-Lee Oss cancer guardrails require that ONLY open-access / aggregate / de-identified data be used: controlled-access (dbGaP, EGA, individual-level biobanks) and ANY identifiable patient data are out of scope, and non-commercial sources (COSMIC, OncoKB) must be kept out of the generative set so output stays openly licensable. Before any data is generated, the project needs a machine-readable source allow-list and a licensing/access policy that encodes these rules as a hard gate. This is one of two cold-start gates (the other is the privacy-evaluation spec). No steward, adopter, or reviewer is yet secured.",
  "objective": "Define the sources/allowlist.yml schema and the authoritative license/access policy that all later generation tasks must pass: the recorded fields (incl. access class and per-version license), the categorical rejection of controlled-access and identifiable data, the exclusion of non-commercial sources from the generative set, and the approved | rejected | pending status model that CI enforces.",
  "acceptanceCriteria": [
    "sources/allowlist.yml schema records name, custodian, URL, modality, access class (open-access | aggregate | de-identified only), license/reuse basis, controlled-access check, non-commercial check, specific-version, and status: approved | rejected | pending",
    "Policy states controlled-access (dbGaP/EGA/individual biobanks) and any identifiable patient data are categorically rejected, and any task proposing them is refused and flagged per Hee-Lee Oss guardrails",
    "Policy states non-commercial sources (COSMIC/OncoKB) are rejected for the generative training set (reference-only, non-redistributed allowed) so published datasets stay openly licensable",
    "Policy requires per-resource/version license verification ('open-access' verified for the specific file/version, never assumed from the database's reputation)",
    "Policy defines the anti-laundering controls (input-provenance manifest + hashes, contributor attestation) that CI and review enforce",
    "Reviewed and signed off by a qualified License/access reviewer (recorded in the reviewers ledger)"
  ],
  "resources": [
    "planning/projects/synthetic-cancer-data/PLAN.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "planning/ROADMAP.md",
    "packages/schema/src/schemas.ts"
  ],
  "output": "A reviewed allow-list schema (sources/allowlist.yml spec) plus a license/access policy document encoding the cancer guardrails as a hard gate - the contract that synthetic-cancer-data-sources-006 (source vetting) and synthetic-cancer-data-repo-004 (CI provenance/gate linter) implement and enforce.",
  "requestor": "jdev1977",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```
