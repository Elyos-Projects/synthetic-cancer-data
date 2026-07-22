# Competitive + Improvement Analysis — `synthetic-cancer-data`

Scope: OPEN, openly-licensed **synthetic** cancer datasets (clinical → genomic → later imaging) for
safe method development, CI testing, and teaching — generated only from open-access / aggregate /
de-identified sources, each release gated on a quantitative privacy-leakage evaluation. Reviewed
against `PLAN.md` v0.2.0 and `TASKS.md`. Web-researched competitors cited inline.

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually strong on governance, the dual (license/access + privacy) gate, anti-laundering
controls, and honest "delivered ≠ merged" outcome framing. The gaps below are real and several are
load-bearing.

**1.1 The MIA AUC ≤ 0.60 gate is an average-case metric, and average-case metrics are known to
under-state privacy risk.** The headline privacy gate (MIA AUC ≤ 0.60) is exactly the kind of
aggregate score that the canonical critique literature warns against. Stadler, Oprisanu & Troncoso
("Synthetic Data – Anonymisation Groundhog Day", USENIX Security 2022,
https://www.usenix.org/system/files/sec22summer_stadler.pdf) show that synthetic data "either does not
prevent inference attacks or does not retain data utility," and that average-case evaluations
**severely underestimate** the per-record risk to outliers — and cancer data is full of outliers
(rare tumour types, unusual molecular profiles, long-tail demographics). A generator can post AUC ≈
0.55 overall while a handful of rare records are near-perfectly identifiable. **Fix:** report
worst-case attack success, specifically **TPR at low FPR** (the Carlini et al. standard), not just
AUC; run attacks per-subgroup and per-outlier; and use a shadow-model / ensemble MIA testbed (e.g.
Synth-MIA, https://arxiv.org/pdf/2509.18014; "Ensembling Membership Inference Attacks",
https://arxiv.org/pdf/2509.05350) rather than a single distance attack. A flat 0.60 number is also
modality-arbitrary — justify it per modality or replace with a worst-case rule.

**1.2 DCR + near-duplicate gates are necessary but not sufficient — and are known to be gameable.**
The plan leans heavily on distance-to-closest-record and zero-near-duplicate as the memorization
backstop. Distance-based privacy metrics are precisely the metrics shown to be weak: relying on a
single real↔synthetic distance "may be insufficient to reliably assess privacy leakage"
(apxml / Data Plagiarism Index, https://arxiv.org/html/2406.13012v1), and a generator can pass DCR
while still leaking through attribute inference. The plan's two-distance (synth↔train vs
synth↔holdout) framing is the right instinct, but it should be stated explicitly that **DCR/duplicate
are sanity checks, not the privacy guarantee**, and not be allowed to substitute for adversarial MIA.

**1.3 Differential privacy is the only formal guarantee, yet the plan treats it as optional
("encouraged… may be required").** Everything else (MIA, DCR, duplicate) is an empirical, evolving,
attack-dependent test — which is why the plan rightly adds a re-evaluation cadence. But without DP,
"passed today's attack suite" is not a privacy guarantee, only a "no-evidence-of-leakage-yet"
statement. The literature's **"no free lunch"** result (Stadler et al.) is that meaningful DP costs
real utility. The plan never confronts the quantitative tradeoff: **for individual-level open-access
TCGA clinical/genomic inputs, a non-DP generator that passes a weak MIA gate may still be unsafe, and
a DP generator strong enough to be safe may produce near-useless genomic data.** This tension should
be resolved per modality in the M0 spec with a *concrete* ε range and an explicit "if DP-required
utility is below X, we don't ship this modality" rule — not deferred to an open question.

**1.4 Utility (TSTR) is "reported, not gated" — which lets a useless dataset pass every gate.** The
success-metrics table makes privacy gates hard-blocking but explicitly does **not** gate TSTR to any
number. Combined with the plan's own definition of failure ("a corpus that no one uses … is a
failure"), this is a logical hole: a maximally-private noise dataset passes MIA/DCR/duplicate
trivially and ships, yet is worthless. **Fix:** add a *floor* — e.g. TSTR AUROC must reach a declared
fraction of train-on-real (TRTR) for the dataset's named downstream task, or the release is "private
but not useful → not published as a method-dev fixture." TSTR also requires a **defined downstream
task and a labeled real holdout**; for a genomic expression matrix with no obvious supervised label,
"TSTR" is undefined as written (see 1.6).

**1.5 Pairwise fidelity is too weak for genomic/clinical correlation structure.** The fidelity battery
(per-feature KS, correlation, propensity MSE) captures marginals and pairwise structure but misses the
**higher-order biological structure** that makes oncology data useful: gene co-expression modules,
mutual-exclusivity / co-occurrence among driver mutations, pathway-level constraints, copy-number ↔
expression coupling, and stage ↔ survival ↔ treatment dependencies. A synthetic set that matches every
marginal but breaks driver co-occurrence will silently mislead method developers. **Fix:** add
multivariate / structural fidelity tests (e.g. co-expression network similarity, mutation
co-occurrence matrices, detection/utility on known biological signals) to the M0 utility spec.

**1.6 "Train on Synthetic, Test on Real" is underspecified for genomics, and clinical is modeled as
static.** The plan's first modality (tabular clinical) is treated as a flat table, but real clinical
value — and the key cancer comparator, Simulacrum — is in **longitudinal treatment pathways** (SACT
chemo, RTDS radiotherapy sequences). Static tabular synthetic clinical data may be too thin to attract
the steward. The genomic TSTR task is undefined. **Fix:** name the concrete downstream task(s) per
modality in M0 (e.g. survival-model AUROC, variant-caller recall on synthetic reads, subtype
classifier accuracy) so "useful" is measurable.

**1.7 Open-access TCGA clinical/genomic inputs are still derived from real people.** The plan's framing
("never touching real patient data") is slightly loose: open-access TCGA individual-level clinical
records, GEO sample-level expression, and PRIDE runs **are real measurements from real (consented)
individuals**, just de-identified/open. That is exactly why the holdout-based MIA is needed — but the
plan's own language ("contains no real patient records," "by construction… aggregate/de-identified")
risks under-stating that the *generative training inputs are real* whenever the source is
individual-level rather than aggregate (SEER). State plainly: **aggregate sources (SEER/GLOBOCAN) carry
near-zero leakage risk; individual-level open sources (TCGA-open, GEO, PRIDE) carry real memorization
risk and are the reason the privacy gate exists.**

**1.8 The eval harness reinvents existing, peer-reviewed tooling.** The plan builds a privacy+utility
harness from scratch with no reference to SDMetrics / the SDV evaluation ecosystem
(https://github.com/sdv-dev/sdv), Synth-MIA (https://arxiv.org/pdf/2509.18014), the NIST SDNist
toolkit (https://github.com/usnistgov/Differential-Privacy-Temporal-Map-Challenge-assets), or the
emerging consensus privacy-metrics framework (https://arxiv.org/pdf/2503.04980). Credibility and speed
both argue for **adopting/wrapping** these rather than re-deriving them; the differentiator should be
the *cancer-specific* utility battery and the open audit discipline, not a new generic MIA
implementation.

**1.9 High-dimensional DCR is flagged as an open question but is actually a known failure mode.** The
plan correctly asks "what distance metric for genomic high-dimensionality?" — but under the curse of
dimensionality, raw DCR becomes near-meaningless (all pairwise distances concentrate). This should be
treated as a *design constraint* (embed/feature-select before distance, or rely on DP) rather than a
TBD, because it directly threatens M2's privacy gate.

**1.10 Smaller gaps.** (a) No named **first dataset / cohort** (which TCGA cohort, which fields) —
M1's scope is abstract. (b) **No positioning against prior art** anywhere in the plan; a reviewer will
ask "why not just use Synthea/SDV/Simulacrum?" and the plan has no answer on the page (see §2–4).
(c) **No machine-readable per-record SYNTHETIC flag mandate** beyond filename/data-card embedding —
recommend a required boolean column + dataset-level signed manifest so the label survives a CSV being
sliced. (d) **Attribute-inference baseline** ("better than marginals") needs a concrete estimator and
threshold, currently qualitative. (e) The **steward risk is rated High likelihood / High impact** and
is genuinely the project's biggest risk — the plan is honest about this, but M0 should pre-commit a
named adopter category (e.g. a specific OSS variant-caller's CI) rather than "outreach started."

---

## 2. Competitive landscape (researched, cited)

**Simulacrum (Health Data Insight + NHS England NDRS/NCRAS) — THE cancer-specific comparator.**
Synthetic data mirroring England's national cancer registry; v2 adds SACT chemotherapy, RTDS
radiotherapy, and genomic testing data, modeling the patient *treatment pathway*
(https://www.cancerdata.nhs.uk/simulacrum, https://healthdatainsight.org.uk/project/simulacrum-v2/;
peer-reviewed model: https://pmc.ncbi.nlm.nih.gov/articles/PMC12446092/). *Strengths:* genuinely
cancer-specific; same data model as the real registry so code written on it runs on real data after
approval; longitudinal pathways; governed by the data custodian; published methodology. *Weaknesses /
gaps:* it is **trained on real confidential registry data** under a controlled governance partnership
— a route Hee-Lee Oss categorically refuses; England-only; release cadence is slow and institutional;
fidelity validation and per-record privacy metrics are not transparently published as a reusable
harness; not packaged as drop-in CI fixtures for OSS tools. Crucially, Simulacrum's higher fidelity
exists *because* it uses the real data Hee-Lee Oss won't touch — so Hee-Lee Oss cannot win on fidelity, only on
openness/redistributability/audit-transparency.

**Synthea / SyntheticMass (MITRE).** Rules-and-model-based synthetic patient generator; 1M+ MA
residents, FHIR/C-CDA/CSV, no PHI, unrestricted reuse (https://synthetichealth.github.io/synthea/,
https://synthea.mitre.org/about). *Strengths:* fully open, huge, standards-based, no privacy risk
(mechanistic, not trained on real records), mature community. *Weaknesses:* general primary-care EHR,
**not oncology-depth** (no molecular/genomic, shallow cancer modeling); rule-based realism diverges
from real statistical structure; not designed for genomic method development.

**SDV / CTGAN / TVAE (DataCebo, ex-MIT DAI Lab).** The dominant open tabular synthesis + evaluation
library (GaussianCopula → CTGAN/TVAE), with SDMetrics for fidelity/privacy
(https://github.com/sdv-dev/sdv, https://github.com/sdv-dev/CTGAN). *Strengths:* mature, multi-table,
constraints, large eval ecosystem — exactly the engine Hee-Lee Oss should *use*. *Weaknesses:* domain-
agnostic (no cancer biology), no built-in formal privacy guarantee, default privacy metrics are the
distance-based ones the literature critiques; not a cancer dataset, a toolkit.

**MDClone (ADAMS platform).** Commercial self-service synthetic-derivative platform over real health
systems' data, enabling IRB-free exploration (https://mdclone.com/services/synthetic-data/). *
Strengths:* enterprise-grade, statistically faithful, integrated with EHRs. *Weaknesses:* **proprietary,
closed, behind health-system walls**; trained on real patient data; not redistributable, not open, not
a public good — the opposite of Hee-Lee Oss's positioning.

**OMOP / OHDSI / EHDEN synthetic ecosystem.** Synthea→OMOP CDM datasets (1k/100k/2.8M) on AWS Open
Data, plus dbt-synthea ETL (https://registry.opendata.aws/synthea-omop/,
https://github.com/OHDSI/dbt-synthea). *Strengths:* standardized CDM, open, network-scale tooling.
*Weaknesses:* inherits Synthea's general-EHR (non-oncology) content; OMOP is a structural standard,
not a cancer fidelity guarantee.

**Genomic / sequencing simulators (VarSim, NEAT, ART, DWGSIM, Xome-Blender, SomatoSim, MOV&RSim).**
Mechanistic simulators that synthesize tumour reads/variants from reference genomes with germline +
somatic mutations (VarSim: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4410653/; survey:
https://academic.oup.com/narcancer/article/5/3/zcad051/7280539; SomatoSim:
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7936459/). *Strengths:* zero privacy risk (reference-
based, not trained on patients), gold-standard truth sets for benchmarking variant callers, strong in
the genomic lane. *Weaknesses:* simulate *reads/variants*, not realistic *cohort-level* clinical+
molecular joint distributions; tuning to realistic tumour heterogeneity is hard; no clinical/outcome
linkage. This is a partial competitor for M2 — Hee-Lee Oss should **complement** (cohort-level joint
clinical+expression), not re-implement read simulation.

**Differential-privacy synthetic-data research (NIST challenges, SDNist, academic DP-SGD/PATE/
marginals).** NIST's Differential Privacy (Temporal Map) Challenges produced DP synthesizers and the
SDNist evaluation toolkit (https://drivendata.co/blog/differential-privacy-winners-sprint3/,
https://github.com/usnistgov/Differential-Privacy-Temporal-Map-Challenge-assets); broad survey "SoK:
Privacy-Preserving Data Synthesis" (https://arxiv.org/pdf/2307.02106). *Strengths:* formal guarantees,
benchmarked, public toolkits. *Weaknesses:* general-domain, non-oncology; DP utility cost is steep
(esp. high-dim genomics) — methods to borrow, not a cancer product.

---

## 3. Gaps we can fill

1. **An OPEN, redistributable, privacy-audited *cancer-specific* synthetic corpus.** Simulacrum is the
   only deep cancer comparator, but it is England-only, trained on real confidential data, and not
   packaged for OSS reuse. **Nobody offers cancer-domain synthetic data generated purely from open
   sources, with a published privacy audit, redistributable under CC0/CC-BY.** That exact cell is
   empty.
2. **Drop-in CI fixtures for open-source cancer tools.** Synthea/SDV/VarSim are engines or general
   data; none ship as "wire this into your variant-caller / survival-model CI, no DUA required"
   oncology fixtures. High-leverage, concrete, low-fidelity-tolerant.
3. **A transparent, reusable cancer privacy+utility *evaluation* harness.** Simulacrum and MDClone do
   not publish a reusable MIA/DCR/TSTR harness; SDMetrics/Synth-MIA/SDNist exist but are
   domain-agnostic. Hee-Lee Oss can publish the **cancer-tuned** battery (driver co-occurrence fidelity,
   survival-TSTR, subgroup/outlier worst-case MIA) — itself a citable contribution.
4. **Teaching-grade datasets with honest limitation cards.** Bioinformatics courses currently improvise
   on tiny TCGA slices or restricted data; a labeled, documented, "safe to share in a classroom"
   synthetic oncology set with a datasheet is unmet.
5. **Cohort-level joint clinical+molecular synthesis** (vs read-level simulators that lack clinical
   linkage and vs general EHR generators that lack molecular depth).

**Honest constraint:** because Hee-Lee Oss refuses controlled/real individual data, it *cannot* match
Simulacrum/MDClone fidelity. The winnable territory is **openness + redistributability + audit
transparency + CI/teaching utility**, not maximal realism.

---

## 4. Differentiators to win

- **Single strongest differentiator: the published, independently-audited *dual gate* + reusable
  privacy/utility harness on a 100%-open, redistributable cancer corpus.** No competitor combines
  (open sources only) × (transparent per-record privacy audit) × (cancer-specific utility battery) ×
  (CC0/CC-BY redistribution) × (drop-in CI fixtures). Simulacrum has fidelity but not openness/audit-
  transparency; SDV has tooling but no cancer data; Synthea has openness but no oncology depth.
- **"Privacy you can verify, not trust."** Ship the attack code and audit report with every dataset;
  invite adversarial re-testing. Counter-positions the entire "trust us, it's synthetic" market.
- **Method-dev / CI niche, explicitly not clinical truth.** Owning the "test your code, don't draw
  biology" lane sidesteps the fidelity arms race and the high-risk clinical gate.
- **Reproducible-by-manifest releases** (seeds, pinned versions, regeneration manifest, DOIs) — research
  reproducibility that controlled-access data structurally cannot offer.
- **Cancer-tuned fidelity** (driver co-occurrence, co-expression, stage↔survival) that generic
  generators don't measure.

---

## 5. Claude API leverage

**Where Claude clearly helps (assistive, human/stat-verified):**
1. **Schema, data-card, and scenario generation.** Draft the `sources/allowlist.yml` schema, the
   datasheet/data-card template, realistic-but-fake clinical *field definitions and value vocabularies*
   (staging systems, treatment regimens, plausible field ranges) and teaching scenarios — structure and
   documentation, not the statistical fitting.
2. **Test-harness and CI scaffolding.** Generate the TS data-card validator + provenance/privacy-gate
   linter, glue code wrapping Python eval libraries (SDMetrics/Synth-MIA/SDNist), and the CI that fails
   on missing card / non-allow-listed input — high-volume boilerplate Claude is strong at.
3. **Teaching materials + limitation narratives.** Turn raw privacy/utility metrics into honest,
   readable data-card "limitations" and course notebooks/tutorials; draft the "how to wire fixtures
   into your CI" docs; summarize per-source license terms into plain-language allow-list notes (for
   human verification). Also useful: drafting steward-outreach materials.

**Where Claude must NOT decide (hard boundaries):**
- **Privacy/leakage validation is not an LLM judgment.** Memorization, MIA TPR-at-low-FPR, DCR, and DP
  accounting require rigorous statistical methods and shadow-model attacks; **Claude's say-so is never
  a privacy clearance.** No "Claude reviewed it, looks private."
- **Never present synthetic data as real**, and never let Claude narrate synthetic results as
  biological/clinical findings.
- **No real patient data in prompts, ever** — including "just to fit a generator." Open-access
  individual-level records (TCGA-open/GEO/PRIDE) must not be pasted into Claude for modeling; keep them
  in the audited Python pipeline.
- **License / controlled-access calls are human-verified.** Claude may *summarize* terms; a qualified
  human license/access reviewer makes the binding determination (esp. COSMIC/OncoKB exclusion, per-file
  open-access verification).
- **The independent privacy auditor is a human** and must be independent of any Claude-assisted
  generation step (no self-grading, including no LLM self-grading).

---

## 6. Ten concrete optimizations

1. **Replace the flat MIA-AUC≤0.60 gate with worst-case + per-subgroup attack reporting** (TPR at fixed
   low FPR; outlier/rare-cancer subgroups attacked separately), per the Carlini/Stadler critique.
2. **Add a TSTR utility *floor* as a soft gate** (declared % of TRTR for a named task) so "private but
   useless" datasets are not shippable as fixtures — closing the §1.4 hole.
3. **Adopt, don't rebuild, the eval stack:** wrap SDMetrics + Synth-MIA + SDNist; spend the saved effort
   on the **cancer-specific** battery (driver co-occurrence, co-expression modules, survival TSTR).
4. **Make differential privacy the default for individual-level sources** with a per-modality ε set in
   M0, and a "if DP utility < floor, don't ship this modality" rule — resolve the no-free-lunch tension
   on the page.
5. **Name the M1 cohort and downstream task concretely** (e.g. TCGA-open BRCA clinical → 5-yr survival
   AUROC), so M1 is testable rather than abstract.
6. **Require a machine-readable per-record `is_synthetic=true` column + signed dataset manifest**, not
   just filename/card embedding, so the label survives slicing/redistribution.
7. **Pre-commit a steward category in M0** (a specific OSS cancer tool's CI, or a named course) instead
   of open-ended outreach — the steward is the top project risk.
8. **Define a high-dimensional privacy protocol for genomics now** (feature-selection/embedding before
   DCR, or DP-only for M2) rather than leaving the distance metric as an open question.
9. **Publish a "vs prior art" comparison table** (Simulacrum, Synthea, SDV, VarSim, MDClone) in the
   plan/README — pre-empts the obvious reviewer question and sharpens positioning.
10. **Ship the attack/audit code and report *with* each dataset** and invite external red-teaming —
    operationalizing "verifiable privacy" and the re-evaluation cadence.

---

## 7. Parallel & perpendicular spin-offs

- **`open-teaching-datasets`** — generalize the data-card + privacy-audit discipline into a small,
  classroom-safe synthetic dataset line across domains (the cancer set is the flagship).
- **`ml-oncology-benchmarks`** — pair the synthetic data with public leaderboards/benchmark tasks
  (survival, subtype, variant calling), where synthetic fixtures are the redistributable substrate
  controlled-access benchmarks can't ship.
- **`cancer-data-dictionaries`** — the field vocabularies/value sets produced for realistic generation
  are independently useful as an open oncology data dictionary (Claude-drafted, human-verified).
- **`bioinformatics-from-zero`** — a teaching track that uses the synthetic sets end-to-end (load →
  analyze → "now do it on real data with approval"), mirroring Simulacrum's "write code here, run on
  real later" model.
- **Generalized `synthetic-data-for-good` toolkit** — extract the dual-gate harness (license/access +
  privacy audit + datasheet CI) as a domain-agnostic open toolkit; cancer is the proving ground.
- **An MCP server** — expose the synthetic-data catalog + eval harness as MCP tools (search datasets,
  fetch a CI fixture, run the privacy/utility report) so agents can pull safe fixtures programmatically
  — *read/serve only; the privacy gate stays a human-audited offline step, never an agent-cleared one.*

---

## 8. Open questions for the maintainer

1. Will you accept that, by refusing real/controlled data, you **cannot match Simulacrum's fidelity** —
   and that the win is openness/audit/CI, not realism? Is that acceptable to a prospective steward?
2. Will the privacy gate move from average-case MIA-AUC to **worst-case TPR-at-low-FPR + subgroup**
   attacks, and is **DP mandatory** for individual-level sources (with what ε per modality)?
3. Will you add a **TSTR utility floor** so private-but-useless releases can't ship?
4. Which **exact M1 cohort, fields, and downstream task**? (Static tabular clinical may be too thin vs
   Simulacrum's longitudinal pathways — do you need treatment sequences early?)
5. Who is the **pre-committed steward** (named OSS tool CI or course), and the independent privacy and
   domain reviewers — all hard M0 exits currently empty?
6. Build vs **adopt** for the eval harness — wrap SDMetrics/Synth-MIA/SDNist, or roll your own?
7. For genomics, what is the **high-dimensional privacy protocol** (embedding-before-DCR vs DP-only)?

---

### Sources
Simulacrum: https://www.cancerdata.nhs.uk/simulacrum · https://healthdatainsight.org.uk/project/simulacrum-v2/ · https://pmc.ncbi.nlm.nih.gov/articles/PMC12446092/
Synthea/SyntheticMass: https://synthetichealth.github.io/synthea/ · https://synthea.mitre.org/about
SDV/CTGAN: https://github.com/sdv-dev/sdv · https://github.com/sdv-dev/CTGAN
MDClone: https://mdclone.com/services/synthetic-data/
OMOP/Synthea: https://registry.opendata.aws/synthea-omop/ · https://github.com/OHDSI/dbt-synthea
Genomic simulators: https://academic.oup.com/narcancer/article/5/3/zcad051/7280539 · https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4410653/ · https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7936459/
Privacy critique / metrics: https://www.usenix.org/system/files/sec22summer_stadler.pdf · https://arxiv.org/pdf/2509.18014 · https://arxiv.org/pdf/2509.05350 · https://arxiv.org/html/2406.13012v1 · https://arxiv.org/pdf/2503.04980
DP / NIST: https://drivendata.co/blog/differential-privacy-winners-sprint3/ · https://github.com/usnistgov/Differential-Privacy-Temporal-Map-Challenge-assets · https://arxiv.org/pdf/2307.02106
TSTR: https://apxml.com/courses/evaluating-synthetic-data-quality/chapter-3-evaluating-ml-utility/tstr-methodology · https://pmc.ncbi.nlm.nih.gov/articles/PMC10306449/
