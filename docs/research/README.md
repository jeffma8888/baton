# Research (Phase 0)

| Doc | Question | Owner model | Status |
|---|---|---|---|
| R1-market-landscape.md | What Conductor is, who is building conductors, who needs one, what exists today | Opus 5.5 | DRAFT v3, re-checked 2026-11-29 by a different model: REVISE (8 blocking, 5 advisory findings); a revision is in progress. APPROVED v2 (2 review rounds) stays the approved version until a revision is approved, with one known defect found by that re-check: its Analysis lists a self-hosted, cross-vendor, open control plane as an uncovered gap, while Paseo Hub (already in its own table) documents that coverage. Read that gap as under revision |
| R2-technical-landscape.md | How conductors work; isolation, sandboxes, agent protocols, durability, multi-tenancy, extensibility precedents | GPT-6.1 Sol | APPROVED v2 (2 review rounds; F13-F15 advisory open) |
| R3-business-case.md | Will companies adopt a white-label/self-hosted conductor; positioning, wedge, licensing, risks, naming | Fable 5.1 | APPROVED v4 (2 review cycles) |

Rules: primary sources only, every claim with a URL, `## Facts` section first, confidence
labelled, no fabricated links. Each doc is reviewed by a different model than its author
(see `docs/process/BRIEF.md`).
