# synthetic-cancer-data

> Cancer-method development has a chicken-and-egg problem. The realistic individual-level data that makes a new algorithm, pipeline, or teaching exercise credible (TCGA-scale clinical+genomic records) i  ·  **Risk tier:** med  ·  **Status:** planning

Cancer-method development has a chicken-and-egg problem. The realistic individual-level data that makes a new algorithm, pipeline, or teaching exercise credible (TCGA-scale clinical+genomic records) is overwhelmingly **controlled-access** — dbGaP, EGA, and individual-level biobanks — gated behind IRB approval, data-use agreements, and multi-month review. A student, a low-resource lab, a continuous-integration test suite for an open-source cancer tool, or a method developer who just wants to prototype cannot wait months (or qualify at all) for access they only need to *test code*. The result is that methods get developed and demonstrated on tiny, unrepresentative, or inappropriately-shared data — or not at all.

**Definition of shipped:** modalities, each with a complete data card and an **independent privacy audit**; a published privacy-and-utility evaluation harness; **drop-in CI fixtures**; and **at least one downstream adopter that has actually used the synthetic data** in method/teaching/CI work. Per Hee-Lee Oss, *

This is a **Hee-Lee Oss** good-deed project. Contributors pull a task, do it with their own coding agent, and open a PR. Get started: https://github.com/Hee-Lee-Oss-Projects/hee-lee-oss-downloads

## Plan
- [PLAN.md](./PLAN.md) — robust enterprise plan (vision, architecture, roadmap, risks; includes an applied-improvements appendix + review sign-off)
- [TASKS.md](./TASKS.md) — schema-mapped task backlog
- [tasks/](./tasks/) — ready-to-pull task JSON(s)

## Contribute
```bash
hee-lee-oss browse
hee-lee-oss next --repo Hee-Lee-Oss-Projects/synthetic-cancer-data --no-fork
```

## Licensing & review
- Open license (see PLAN.md).
- Risk tier **med** — deeds are *delivered, not merged*; a domain reviewer (and expert sign-off for any high-stakes content) must approve before merge.

> Planning stage; no adopting partner secured yet (`verifiedNeed: false` on delivery-dependent tasks).
