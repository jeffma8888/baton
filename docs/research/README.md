# Research (Phase 0)

| Doc | Question | Owner model | Status |
|---|---|---|---|
| R1-market-landscape.md | What Conductor is, who is building conductors, who needs one, what exists today | Opus 5.5 | DRAFT v4, parts 1 and 2 (2026-11-29): applies all 13 findings of the re-check of v3 by a different model (REVISE; 8 blocking, 5 advisory findings); the same reviewer's confirmation round (2026-11-29) returned REVISE with 9 blocking and 5 advisory findings, so a v5 follows; the findings and their exact fixes are the last section of the review file. Among them: a competitor's host-enforced checks, task gates and diff export are not credited in the second gap; team price anchors mix a flat price with per-user prices; one vendor is closed to new customer signup; a phrase quoted from a page that has since moved is no longer on it; and an option to build the missing features on an existing open hub is not compared. In v4 the first gap reads as covered in part (Paseo Hub, Orca); what remains uncovered is that dispatch combined with open change gates, audit and a headless API in one open edition. APPROVED v2 (2 review rounds) stays the approved version until a later draft is confirmed, with one known defect found by that re-check: its Analysis lists a self-hosted, cross-vendor, open control plane as an uncovered gap, while Paseo Hub (already in its own table) documents that coverage. Read that gap as under revision |
| R2-technical-landscape.md | How conductors work; isolation, sandboxes, agent protocols, durability, multi-tenancy, extensibility precedents | GPT-6.1 Sol | APPROVED v2 (2 review rounds; F13-F15 advisory open) |
| R3-business-case.md | Will companies adopt a white-label/self-hosted conductor; positioning, wedge, licensing, risks, naming | Fable 5.1 | APPROVED v4 (2 review cycles) |

Rules: primary sources only, every claim with a URL, `## Facts` section first, confidence
labelled, no fabricated links. Each doc is reviewed by a different model than its author
(see `docs/process/BRIEF.md`).
