# Independent review — PLAN-000 platform alpha

## Verdict

**REVISE.** The draft preserves the HLD HOLD, but it does not yet give agents a faithful, executable path after the maintainer lifts it. The blocking findings alone determine this verdict: the first PR can be opened without the required authorization and gate checks, several safety or compatibility requirements can be marked done without proving the specified behavior, and the dependency and release criteria omit required evidence. The advisory findings do not affect the verdict.

## Findings

1. **F1 [BLOCKING] — The walking skeleton can open a real PR without an authorized, fail-closed gate.** P112 says “Omitted on purpose until later milestones: roles, pre-PR checks (policy requires none here, so Checks passes with nothing to run)”; P139 accepts “a signed-in user's approval” and P337 confirms “until M3 any signed-in user can register a repo and approve.” P140 only checks “With approval current at the SHA”; P180 tests evaluation error for PR creation only, and P184 tests host-check failure, not an injected evaluation error at merge eligibility. H207 requires “A distinct authorised reviewer sees diff, SHA and checks and approves or rejects that SHA”; H208 says “With approval and checks current at that SHA and audit committed, the server opens exactly one PR”; H739 says “Every query is scoped by org and repo membership in the API layer”; R120 says “an injected gate evaluation error blocks PR creation and merge eligibility.” A development host and two signed-in users do not enforce those invariants. **Smallest fix:** put the minimum fixture member/reviewer and repo scopes in M1 via S0.4, require the authorized reviewer and a current same-SHA gate at PR effect time (atomic audit separately in F3), and use an explicit fixture policy with no required pre-PR checks (deny an unsupported nonempty requirement). Keep full administration and host status in M3, keep branch protection active on the M1 test repo (H154), and add merge-eligibility evaluation-error and SHA-change-before-PR assertions to the existing gate suite. Leave the submitter-exclusion detail to S0.9, not the reviewer role itself.
2. **F2 [BLOCKING] — Claims do not prove runner eligibility and fencing.** P130 accepts “A registered runner claims the Queued run”; P112 defers “lease expiry,” and P148 postpones rejecting “an older epoch”. H200 says “An eligible runner claims the run outbound under a fenced lease”; H441 requires “heartbeat-renewed leases with fencing epochs”; H583 says an ambiguous lease “enters NeedsReconciliation and never gets a second writer on that checkout”. **Smallest fix:** require a mismatched registered runner to leave the run queued; establish/verify the minimum expiring fenced lease and stale-write refusal on the M1 path, leaving fault recovery scenarios in M2.
3. **F3 [BLOCKING] — Tool grants and PR/decision transitions lack a fail-closed atomic-audit contract.** P206 accepts “the decision is audited” and “with policy evaluation unavailable the tool is denied”; it says nothing about an audit write failing before delivery of an allowed answer. Likewise P140 and P184 can pass without testing the audit outcome of the PR/eligibility transition; P177 tests read fields, not that task, permission and PR decisions appear. H157 requires “A privilege transition commits only with its audit event”; H550 says “One transaction appends the event, changes run state, writes audit and enqueues the next step”; R126 tests “with policy evaluation unavailable or the audit write rejected, a run cannot gain tools or pass a change gate”; R127 names “task, run, permission, policy, approval and PR decisions.” **Smallest fix:** make the existing permission and gate/outbox rows commit decision, state/audit and next work before answers/effects; add rejected-audit denial for granting a tool and preventing PR work to the existing fault suite, and exercise the named event kinds in S3.9. External host I/O stays at least once, outside the database transaction.
4. **F4 [BLOCKING] — AwaitingInput can report a successful stop without confirmation.** P206 says “cancel and the time limit end AwaitingInput as Cancelled and TimedOut”, with no unresolved case or return from permission resolution; P153 reserves “NeedsReconciliation when the stop is unconfirmed” for `Running`. H204 explicitly lists “NeedsReconciliation (stop unconfirmed)”; H559 shows `AwaitingInput --> Running`; R117 requires “cancelling an active run prevents new tool work and records cancellation or a named reconciliation state in the shared view.” H573–576 draw normal cancel/timeout transitions but do not draw the ambiguous path from AwaitingInput. **Smallest fix:** have S0.2/S0.6 resolve that diagram/detail against the HLD workflow before consuming code; test confirmed stop, unresolved stop and permission resolution without ever reporting a successful stop for an unconfirmed writer. Keep the existing states.
5. **F5 [BLOCKING] — Lower-trust eligibility can be bypassed before the pilot decision.** P196 only asks for a container volume; P200 checks sandbox-required selection and unknown tier/executor; P201 gates the *default* only; P247 already requires “the FR-3 scenario on a pilot repo” with no AI-3 dependency. H391 says “The container tier takes cooperative and controlled work on the org's own repos; hostile code is refused in P0, not downgraded” and “the pilot tier is unresolved (Assumption 2), and approval waits for it (Action Item 3).” H886 explicitly blocks “pilot eligibility”; H138 says “If strict no-egress is required, vendor CLIs are ineligible”. **Smallest fix:** in existing admission/tier stories and S0.7/S0.9 require affirmative approved eligibility, deny ineligible/unknown work without falling back, and restrict synthetic container tests to controlled fixtures until AI-3. Gate actual pilot tests/rollout on the recorded tier/egress decision, and on AI-12 wherever relying on the default. If the decision invalidates this plan, re-plan rather than add a microVM or substitute a tier here.
6. **F6 [BLOCKING] — Adapter acceptance can stop at one credential path for a shipped agent.** P99 specifies “per-run scoped API keys with no consumer login”; P132 tests “a per-run scoped key and no consumer login”; P207 permits “a permitted API-key or enterprise path with no consumer login”. P208 disables subscription login, but no row owns support for both paths. R110 says “Support API-key and enterprise-billing credential paths for each shipped agent; do not require consumer-subscription login”; its Accept line is “each shipped adapter completes a run on a permitted non-consumer billing path with subscription login disabled.” H542 leaves the pair to the written check. **Smallest fix:** have S0.8 record how each selected adapter satisfies the exact R110 support obligation (a permitted integration may serve both billing paths); keep the stated non-consumer run test and check the documented path support in the existing adapter matrix. If vendor results make the written requirement infeasible, use AI-4's selection/fallback and resolve it with the PRD owner before code, not by inventing an unsupported login path.
7. **F7 [BLOCKING] — Upgrade acceptance does not tie rollback to the frozen upgrade backup.** P238 accepts “One documented backup step captures Postgres and the artifact store”; P240 “refuses to proceed without a backup” and freezes writes “from backup until the operator accepts the new version”; P242 verifies restoring a test backup, not rollback of that exact frozen upgrade under refused writes. A prior ordinary backup can satisfy the letter of the upgrade criterion without preserving writes up to the upgrade boundary. H803 says “from backup until the operator accepts the new version the server refuses writes and claims, so a rollback restore loses no committed write, audit included”; H585 separates rollback from disaster restore. **Smallest fix:** S6.4/6 must establish the write-and-claim freeze before taking the specific upgrade backup, test that writes/claims are refused through acceptance or rollback, then restore that backup and verify the last pre-freeze committed audit/state. Keep S6.3's disaster restore case separate.
8. **F8 [BLOCKING] — The build-check bootstrap can add an unadmitted dependency.** P55 says “S1.3 and every later story that adds a dependency”; P116–117 introduce the checks before S1.3 with only AI-1, while P92 chooses a “dependency-licence tool with its allow-list”. If those checks introduce a dependency, P55 leaves that addition outside the gate. H894 blocks “admission of each core dependency under I2 (NFR-9)”; H258 says “dependencies still pass the licence check”. **Smallest fix:** require explicit maintainer approval before either bootstrap story adds any core dependency (or implement the check using already-admitted tooling); don't require the completed check as a prerequisite for writing that same check.
9. **F9 [BLOCKING] — The DAG omits specifying documents and executable test prerequisites.** P84 says “each takes them from the DOC story in its Deps”; S3.4 at P172 tests “S0.6's operation list” with only `S3.2` in Deps and no path to S0.6. The subject audit found five more missing DOC paths (check 5), including S2.9→S0.7 for executor ceilings. P267 claims the M2 fault suite covers “cancel, time limit”, yet P163's suite neither tests those cases nor depends on S2.7/S2.9. H441 fixes the operation boundary, H687 says “the runner enforces time, CPU, memory and storage ceilings locally, even disconnected,” and H204 defines the observable cancel/timeout results. **Smallest fix:** add the subject-specific predecessor edges in check 5 (or an explicit equivalent approved-spec barrier), and require only the actual implementation dependencies for each suite. For M2, either list and run the existing cancel/time-limit story tests at exit or include them in S2.17 with those edges. Tie M4/M6 claims to the tests that really exercise them; do not blindly add unrelated prerequisite edges.
10. **F10 [BLOCKING] — The Compose criterion leaves the image topology and success boundary ambiguous.** P120 says “starts server, Postgres and one runner from one image” and “nothing else is needed”. The acceptance can require Postgres to be embedded in the product image or treat the documented external credentials/runtime as unacceptable, neither dictated by H795 (“One Compose file: server, Postgres, one runner; more runners from the same image”) or R144 (“assumes a supported host, container runtime, runner resources, Git and agent credentials, a reachable OIDC provider with a test client, and documented Compose prerequisites”). **Smallest fix:** have S1.5 test that S0.13's one Compose command starts the three services and the server reports healthy on documented prerequisites, with no separate workflow cluster; leave image layout to the install LLD, preserving the same-image remote runner rule.
11. **F11 [BLOCKING] — Release exit can pass without required measured and conditional evidence.** P248 allows a completed report where “a miss reads FAIL”; P74 lists first run, upgrade/restore and FR-3 but no evidence verdict, despite P50 stating that AI-6 blocks “S6.12 and the alpha release.” P230 says S5.16 “exists only if the partner repo survey resolves PRD option set 3 to A” but omits the approval timing that P298 itself quotes. R103 says “**P0** must pass before the 12-week alpha”; R144 says “A miss fails this NFR and triggers a VISION target review, not a waiver”; R124 says “becomes P0 if option set 3 resolves to A before HLD approval”; H889 blocks “alpha release and §10.1's install target.” **Smallest fix:** make release exit require the S6.12 NFR-1 PASS and NFR-2 evidence, and completion of P0 and applicable gates, not merely a report artifact. Make the M5/release exit require S5.17 only under the exact recorded pre-approval FR-20 condition; otherwise retain the seam. Nothing in this fix authorizes release or code while the relevant gates stand.
12. **F12 [ADVISORY] — Source gate blockers and abridged decision quotations are not literal.** P43 labels the last column “Blocks in this plan”; for example, P53 says “No story: §3.2 Option 4 and a Wasm host are outside P0”, while H892 says “Blocks: reassessing §3.2 Option 4 and an out-of-process Wasm host under §9.1 Option 1.” All 12 owner strings match, but all 12 source blocker strings are replaced by plan impacts. P22's `` `trusted-local` ... `` and P13's inputs are not literal contiguous matches at H356/H8. **Smallest fix:** preserve the plan-impact column, add verbatim HLD subject/blocker text, and either quote exact source spans in P13/P22 or mark deletions as editorial. Operational gate failures are tracked separately in F5/F8/F11, not raised here again.
13. **F13 [ADVISORY] — The trace table sometimes overclaims or omits the actual proof.** P275 says “"Verified by" names the story whose acceptance repeats the PRD's Accept line.” P306 lists only S6.11, whose acceptance P247 says “CLI results equal API reads”; R132 explicitly says “the CLI starts and cancels a run, shows its diff/gate state and links to its PR, with results matching API reads.” The behavior is separately covered at P135/P154/P187. P281 also leaves out non-M0 S5.17 and S6.7 from the literal mapping, and P62 mentions S5.16/S5.17 only, missing the FR-20 spec trace in S0.10. **Smallest fix:** list the actual S1.20/S2.8/S3.19 CLI checks, and separate specifying, delivery and supplemental/conditional evidence labels so the matrix does not claim a full check from a partial acceptance. Keep intentional M0 omissions explicitly distinguished from missing evidence.
14. **F14 [BLOCKING] — Checkout confinement accepts a weaker path policy than the HLD.** P161 rejects “A checkout path that leaves the runner's checkout root by symlink or traversal”; that lets symlink/traversal paths pass if they resolve inside the root. H356 says “Checkout paths are confined; symlinks and traversal are rejected”. **Smallest fix:** use S0.7 semantics and require symlink and traversal rejection in S2.15 as distinct cases, even for paths that appear to remain under the root.
15. **F15 [ADVISORY] — The runner LLD shorthand hides the allowed runtime alternative.** P98 says “container hardening (rootless, dropped capabilities, seccomp, no daemon socket, quotas, egress policy)”; P197 instead tests “rootless or user-namespaced”; H795 says “it drives a rootless or user-namespaced container runtime, and no executor gets the daemon socket”. S0.7 owns the runtime choice and records the Assumption 8 evidence, so the apparent inconsistency in shorthand does not force a specific runtime if that choice is respected. **Smallest fix:** write “rootless or user-namespaced” in S0.7 as well and record which eligible mode the AI-6 owner measured.
16. **F16 [BLOCKING] — No story owns the client-to-server TLS boundary.** P121 tests “A member of the test OIDC provider obtains a user token and calls the API”; P124 uses “a user-delegated token”; S0.4 and S0.13 cover identity/secret provisioning (P95/P104) but neither assigns TLS. H818 says “client to server (OIDC, TLS)”; H238 shows HTTPS. The plan can mark sign-in, CLI and release install done on a plaintext connection. **Smallest fix:** have the install/API LLDs allocate TLS termination and have the existing sign-in/install acceptance require the token-bearing API path over TLS. Do not decide a termination library or topology in the CODE row.
17. **F17 [BLOCKING] — Orphan cleanup uses a list mismatch as authority to dispose.** P158 says the reconciler “disposes the unmatched” after comparing recorded IDs against the provider's orphan list. H350 assigns “failure ownership (provider reports, reconciler decides)”; H841 describes “Reconciler matches recorded executor IDs” and “Dispose and record”. An unexplained mismatch does not prove baton ownership or that the executor is no longer assigned to an active run. **Smallest fix:** require the S0.7/S0.2 reconciliation criteria for a confirmed baton-owned orphan and test that an active executor survives. Don't make ID mismatch by itself the disposal condition.
18. **F18 [BLOCKING] — A protocol-number test does not prove previous-runner compatibility.** P241 accepts “A runner on the previous protocol version registers and completes a run against the upgraded server”; the current binary can be made to speak that version and pass while the previous binary does not. H803 explicitly says “the server accepts the previous runner version; old runs stay readable.” **Smallest fix:** run the actual previous runner build in S6.5 against the upgraded server, retaining the old-run read assertion; describe the compatibility artifact in S0.14.

## Check tables

### 1. Requirement coverage

Sources: [plan](PLAN-000-platform-alpha.md), [HLD](../design/HLD-000-platform-overview.md), [PRD](../design/PRD-000-platform.md), [format](README.md). Below, `P`, `H` and `R` with a line number denote these three documents; review judgments are based on these sources, not on outside claims.

Script: parsed only the two PRD requirement sections, parsed story titles/Traces/acceptance before reading the plan matrix, then diffed the resulting literal IDs with the union of its Delivered/Verified columns. Output: **44 IDs; 39 unconditional P0; P0 without a literal story: `[]`; unknown IDs: `[]`.** A literal match is not acceptance evidence. `−` = row reference omitted from the matrix; no matrix-only IDs were found. Its stated omission of specifying M0 DOCs (P275) explains most deltas; no priority is substantively different.

| ID | PRD line; exact priority/withdrawal | Recomputed story IDs | Against matrix at P279–322 | Acceptance review |
|---|---|---|---|---|
| FR-1 | 105; P0 | S0.3, S1.7, S1.8, S1.9 | −S0.3 | ID/state and CLI equality S1.8–9; auth sequencing F1. |
| FR-2 | 106; P0 | S0.3, S1.11, S1.18, S1.19, S1.20, S2.10, S2.16 | −S0.3 | Concurrent outcomes S2.16; eligibility F2. |
| FR-3 | 107; P0 | S0.17, S1.26, S4.14, S5.17, S6.7, S6.11 | −S0.17, S5.17, S6.7; `all P0 stories` is not an ID | S6.11 calls full case; gate holes F1. |
| FR-4 | 108; P0 | S0.8, S1.17, S4.12, S4.13 | −S0.8 | Cross-tier matrix and local CLI S4.13, subject to AI-4. |
| FR-5 | 109; P0 | S0.8, S4.9, S4.10, S4.11 | −S0.8 | S4.9–10 unavailable/denied, not silent success. |
| FR-6 | 110; P0 | S0.8, S1.14, S1.17, S4.12, S4.13 | −S0.8 | S4.13 tests permitted non-consumer use, not support for both stated paths (F6). |
| FR-7 | 111; P1 | — | None | Seam only. |
| FR-8 | 112; P1 | — | None | Seam only. |
| FR-9 | 113; P0 | S0.7, S1.16, S2.11, S2.15, S2.16 | −S0.7 | Concurrent separate checkouts S2.16; branch S1.16. |
| FR-10 | 114; P0 | S0.7, S1.10, S1.16, S4.5, S4.8 | −S0.7 | Label/denial S4.5 and S4.8. |
| FR-11 | 115; P0 | S0.7, S4.1, S4.2, S4.6, S4.8 | −S0.7 | Own checkout and absence S4.1, S4.8; eligibility F5. |
| FR-12 | 116; P0 | S0.6, S1.12, S1.15, S2.1, S2.17, S6.1 | −S0.6 | Offline/online covered; ineligible registered runners and lease sequencing F2. |
| FR-13 | 117; P0 | S0.6, S2.5, S2.7, S2.8, S4.11 | −S0.6 | Running cancel S2.7; unconfirmed wait cancellation F4. |
| FR-14 | 118; P0 | S0.2, S0.6, S2.1, S2.2, S2.4, S2.5, S2.6, S2.12, S2.17 | −S0.2, S0.6 | Fault suite S2.17 and stale epoch S2.2; sequencing F2/F9 and orphan guard F17. |
| FR-15 | 119; P0 | S0.3, S1.21, S1.22, S1.23, S3.19 | −S0.3 | S1.23 and S3.19 check files/diff/exact SHA. |
| FR-16 | 120; P0 | S0.9, S1.24, S3.11, S3.12, S3.16, S3.17, S3.22, S4.7 | −S0.9 | Cases split; pre-PR/new-SHA and exit-test gaps F1. |
| FR-17 | 121; P0 | S0.9, S1.24, S3.4, S3.13, S3.22 | −S0.9 | Final permissions tested; M1 admits unauthorized approvals (F1). |
| FR-18 | 122; P0 | S0.10, S1.25, S2.13, S3.14, S3.15, S3.16, S3.22 | −S0.10 | One PR and later protection evidence; M1 gate F1. |
| FR-19 | 123; P0 | S0.10, S1.25, S6.11 | None | Pilot repo on selected host in S6.11. |
| FR-20 | 124; P1; becomes P0 if option set 3 resolves to A before HLD approval | S0.10, S5.16, S5.17 | −S0.10; condition quoted in matrix, no priority change | Both hosts on same rules if selected; timing/exit wiring F11. |
| FR-21 | 125; P0 | S0.9, S1.10, S3.5, S3.6, S4.3 | −S0.9 | Different decisions on two repos S3.6. |
| FR-22 | 126; P0 | S0.9, S0.11, S1.11, S3.7, S3.12, S3.20, S4.11 | −S0.9, S0.11 | Audit failure at approval tested; at tool grant not tested (F3). |
| FR-23 | 127; P0 | S0.11, S3.5, S3.8, S3.9 | −S0.11 | Reconstructs fields S3.9; full event coverage and authorization before commit F3. |
| FR-24 | 128; P0 | S0.9, S2.9, S4.4, S5.1 | −S0.9 | Disconnected timeout S2.9; excess queue S5.1. |
| FR-25 | 129; P0 | S0.9, S5.2, S5.3, S5.4, S5.5, S5.6 | −S0.9 | Warning, cap and opaque cases S5.4–6. |
| FR-26 | 130; P0 | S0.4, S3.1, S3.2, S3.4, S3.22 | −S0.4 | Final role checks S3.2/S3.4; M1 sequencing F1. |
| FR-27 | 131; P0 | S0.3, S1.6, S1.19, S1.23, S3.21, S6.9 | −S0.3 | Scripted workflow S3.21, docs-only replay S6.9. |
| FR-28 | 132; P0 | S0.5, S1.9, S1.20, S2.8, S3.19, S6.11 | −S0.5 | Distributed: start S1.20, cancel S2.8, diff/gate/PR S3.19; S6.11 alone isn't the full comparison. |
| FR-29 | 133; P0 | S0.12, S5.7, S5.8, S5.9 | None | Unsupported version and unknown executor checked; packaging fidelity below. |
| FR-30 | 134; P1 | — | Matrix appends `Enterprise, contingent on PRD Assumption 1` | No story; PRD condition in R134, no scope change. |
| FR-31 | 135; P0 | S0.13, S1.3, S1.5, S6.1, S6.8, S6.11 | −S0.13 | Guided clean Compose first run S6.11. |
| FR-32 | 136; P0 | S0.16, S5.14, S5.15 | −S0.16 | Negative network test and positive counters/status/fields. |
| FR-33 | 137; withdrawn, see Review log | — | Matrix wording `withdrawn in PRD-000` | No story, as required. |
| FR-34 | 138; P0 | S0.4, S1.6, S3.2 | −S0.4 | S1.6 plus role behavior S3.2. |
| NFR-1 | 144; P0 | S0.13, S6.8, S6.10, S6.12 | −S0.13 | Correct measured rule in stories; release exit does not require it (F11). |
| NFR-2 | 145; P0 | S0.15, S5.12, S5.13, S6.12 | −S0.15 | Per-stage cold/warm median/tail plus pilot report. |
| NFR-3 | 146; P0 | S0.2, S0.17, S1.8, S2.17, S3.18 | −S0.2, S0.17 | Restore task/recovery S2.17 and no auto-pass S3.18. |
| NFR-4 | 147; P0 | S0.7, S4.1, S4.2, S4.5, S4.8 | −S0.7 | S4.8 verifies mounts and policy denial on runner. |
| NFR-5 | 148; P0 | S0.4, S0.11, S1.13, S1.14, S2.3, S3.4, S3.10, S5.15 | −S0.4, S0.11 | Credential denials S3.4, redaction S3.10; unscoped earlier builds F1; missing client TLS F16. |
| NFR-6 | 149; P0 | S0.4, S3.3 | −S0.4 | S3.3 tests cross-team reads; absent before M3 (F1). |
| NFR-7 | 150; P0 | S4.14, S6.11 | None | S6.11 no paid account or licence. |
| NFR-8 | 151; P0 | S0.14, S1.4, S2.14, S6.2, S6.3, S6.4, S6.5, S6.6 | −S0.14 | S6.6 drill; pre-backup freeze sequencing F7. |
| NFR-9 | 152; P0 | S0.1, S1.1, S1.2, S6.7, S6.11 | −S0.1 | S6.11 clean, S6.7 release licence boundary; AI-11 sequencing F8. |
| NFR-10 | 153; P0 | S0.11, S1.11, S3.8, S3.20, S5.10, S5.11 | −S0.11 | S3.20 matches direct test; event atomicity outside approval F3. |

### 2. Decision fidelity

Script: literal substring search of every double-quoted decision; semicolon-separated results follow quote order. HLD search excludes its review log; source-status rows checked against the identified doc (P12 script also found PRD review-log occurrences, irrelevant to the status).

| Item | Plan line | Literal search result | Story fidelity |
|---|---|---|---|
| Source status | P11/P12 | H3; H3; H3 / R3; R3 | Holds, see check 4. |
| Source inputs/format | P13/P16 | P13 **NOT FOUND** as a contiguous quote (ellipsis; underlying words H8); P16 **NOT FOUND in HLD**, found README 10 | No architecture change. |
| D1 | P20 | H217; H267 | First-party baseline retained; AI-2 before approvals. |
| D2 | P21 | H42 | S1.3/S1.5/S6.1: single server/runner binary, Postgres in Compose, remote runner. Image detail under check 3. |
| D3 | P22 | **NOT FOUND** verbatim (ellipsis replaces H356 parenthetical) | S1.16/S4.1/S4.5 retain tier separation and no host mount; S2.15 only tests escapes, not all forbidden path forms (F14). |
| D4 | P23 | H389; H391; H391; H391 | Conditional default/egress retained; eligibility omission F5. |
| D5 | P24 | H439; H441; H441 | Outbound runner claims correctly; eligibility and partial lease sequencing F2. |
| D6 | P25 | H489; H491; H542 | Baton-owned D6 via S0.8, then S1.17/S4.12; permission behavior F3–F4, billing F6. |
| D7 | P26 | H548; H550; H550 | Postgres and at-least-once outbox retained; no competing store/queue; atomicity F3. |
| D8 | P27 | H583; diagram first hits: Queued H554, Claimed H555, Preparing H556, Running H557, AwaitingInput H558, Candidate H560, Checks H561, Review H562, PROpen H563, MergeEligible H564, NeedsReconciliation H568, Cancelled H573, TimedOut H575, Failed H572, Rejected H580 | Canonical names preserved; cancellation/timeout semantics F4. |
| D9 | P28 | H585 | S5.10–11 separate payloads, purge audited, no basic audit deletion, exact retention default left to S0.9/AI-7. |
| D10 | P29 | H649; H649; H649 | SHA-bound two phases intended, early PR gate/staleness acceptance F1. |
| D11 | P30 | H662; H662 | S3.5–7 retain declarative override/hash/deny. |
| D12 | P31 | H677; H677 | Database role negative test S3.8; transaction coverage F3. |
| D13 | P32 | H687; H687 | S2.9/S4.4/S5.1–6 place limits on runner and concurrency/accounting on server. |
| D14 | P33 | H710; H712 | S0.10/S5.16–17 conditional; release wiring F11. |
| D15 | P34 | H720; H720 | S1.13, S1.21–22 server-only writable identity. |
| D16 | P35 | H739; H737; H737; H737 | S0.2/4 and S3.1–4 keep single org + scoped reads; S0.2 says every record has org identifier, not a schema name. M1 permissive user path F1. |
| D17 | P36 | H764; H764; H774; H774 | S0.12/S5.7–9/S6.7 versioned/admin-granted seam and no runtime server loads, no build of later optional host; explicitly require the H764 compiled-in rule in the LLD (check 6). |
| D18 | P37 | H795; H803; H803; H803 | Compose, explicit forward migration, dry-run/backup/restore. Freeze acceptance can still admit a backup-window write (F7); version compatibility uses a protocol rather than a build (F18). |

### 3. Decisions reserved for LLDs

Script: scan of all 125 story rows (title, Traces, acceptance) for technology/mechanism names, protocol/credential/record words and path/literal candidates, followed by manual review of every row for unlabelled commitments. Logical records and display values below are not SQL identifiers or configuration keys.

| Candidate / script match IDs | HLD source or disposition |
|---|---|
| Implementation language, framework, library: `NONE` | Stack reserved by S0.1. No concrete schema/table/column names or config keys found. `schema`: S0.2, S0.14, S1.4; `schema version`: S0.14, S1.4 (H803); schema choice remains S0.2. |
| Compose: S0.13, S1.5, S1.26, S6.8, S6.11; Postgres: S0.14, S1.5, S6.2 | H42, H550, H795. S1.5 `from one image` (P120) is ambiguous: H795 specifies the same image for additional **runners**, not for Postgres. If one product image for server+runner is meant, name those two; packaging decision belongs to S0.13 (F10). |
| DCO S0.1/S1.2; GitLab S5.16; outbox S0.2/S1.22/S1.25; skip-locked S0.2 | H760; H710 conditional/AI-5 and AI-8; H550 for both Postgres mechanisms. |
| rootless and seccomp S0.7/S4.2; user-namespaced S4.2; runtime/OS choice S0.7 | H137, H387, H795; exact runtime/runner OS open and assigned to S0.7. `rootless` alone in S0.7 drops H795's allowed alternative, see F15. |
| OIDC S0.4/S0.17/S1.6; delegated token S0.5/S1.9; install token S0.4/S3.1; API key/secret references S0.4/S1.14/S4.12 | H31, H491, H737; exact OIDC flow/storage delegated to S0.4. H818 also fixes TLS, not a cipher/library; TLS is absent from the story rows (F16). |
| Webhook(s) S0.10/S3.14/S3.15, polling S0.10/S3.15; versioning S0.6/S6.5 | H710, H803; no concrete payload format in a code row. |
| Wire format S0.3; commit-transfer format S0.6; extension protocol S0.12; metrics exposure format S0.15; heartbeat destination S0.16, fields S6.8 | Open; inventoried as topics assigned to DOCs, not invented concrete values (H441/H764/H843/R136). |
| Org identifier S0.2; idempotency keys S0.2; sequence numbers S0.2/S1.18; fencing/epoch S1.15/S2.2/S2.4; lease expiry S2.3 | H739, H550, H441/H583. |
| Actor/action/decision/reason S3.9; candidate SHA S0.11/S1.24/S3.9/S3.11/S4.7; policy version/hash S0.11/S1.10/S3.9 | H677, H649, H662. No physical column spellings mandated. |
| Executor IDs S2.12; queue depth, lease expiries, gate outcomes, ready-to-prompt S0.15/S5.12 | H841/H843. |
| Display literals `trusted-local` S1.16/S4.5/S4.6; `unknown` S5.6 | H356/391; H687/R129. State list in check 2. |
| Path scan: no literal file paths in any story row; `checkout root` S2.15 | H356 requires confinement; root location from S0.7. P81 paths are format conventions, not product paths. No script selected a concrete path or wire format. |
| Allow-list/tool S0.1/S1.1; allowlists S4.3; command surface S0.5; config/secrets S0.13; retention values S0.9; threshold S5.4/cap S5.5 | Open values assigned to DOCs; mechanisms H760, H391, H662/H687, H585. No hard-coded names or values. |
| Other implementation-level readings from manual review | `unmatched` orphan disposal (S2.12) is an unsupported algorithmic condition, not an identifier (F17); treating `distinct` as a choice in S0.9 is legitimate only beyond the fixed authorized reviewer invariant (F1). `protocol version` used as proxy for `runner version` (S6.5) requires an actual previous-build check (F18). |

### 4. HOLD and gates

Script compared `Owner`, subject and `Blocks` text parsed from H884–895 to P45–56. Output: owner is **exact for 12/12**, blocker wording differs **12/12** (plan uses its own downstream-impact column). Corrective distinction: the exact source blocker and downstream plan mapping are different columns (F12). No executable lacking direct AI-1: `[]`.

| Gate | P/H lines | Owner / subject / source Blocks literal | Direct story gates printed by script | Operational result |
|---|---|---|---|---|
| AI-1 | 45/884 | exact / exact / different: “HLD-000 approval (VISION §How we will know) and every UNRUN assumption.” | Every CODE, TEST, OPS | PASS: P3/P82/P330 retain hold. P3 requires maintainer to lift it, not merely an experiment starting. |
| AI-2 | 46/885 | exact / different / different: “§2 choice among Options 1, 3 and 4.” | S0.1, S0.6, S0.7 | Drafting allowed; inherited for runner work; P331 explicitly replans. |
| AI-3 | 47/886 | exact / different / different: “approval of §3.2's conditional default, pilot eligibility and whether the microVM tier enters the alpha (Assumption 2).” | S4.6, S6.12 | Pilot scenarios S4.14/S6.11 can start without this result if settings/fixtures do not inherit S4.6; split dev-only and actual pilot evidence (F5/F11). |
| AI-4 | 48/887 | exact / different / different: “§4 first agent pair (PRD option set 2).” | S0.8, S1.17, S4.12 | Correct selection gate; adapter tests inherit. |
| AI-5 | 49/888 | exact / exact / different: “approval of §7.1 Option 1 or 2 and FR-20 priority (PRD option set 3).” | S0.10, S5.16, S5.17 | Gates first-host spec and second-host work; source's timing needs explicit carry-through (F11). |
| AI-6 | 50/889 | exact / exact / different: “alpha release and §10.1's install target.” | S6.12 | Rootless-spike evidence is in S0.7 itself, inherited by M4; don't gate the producer on itself. NFR-1/2 report can be missed by exit (F11). |
| AI-7 | 51/890 | exact / exact / different: “the §5 retention default.” | S5.11 | Correct: S0.9 owns/defaults and closes; purge waits. |
| AI-8 | 52/891 | exact / exact / different: “§7.1 Option 1's GitLab mapping (FR-20).” | S5.16, S5.17 | Correct: S0.10 owns mapping closure and the two consumers wait. |
| AI-9 | 53/892 | exact / different / different: “reassessing §3.2 Option 4 and an out-of-process Wasm host under §9.1 Option 1.” | none | Deferred options, not an omitted alpha gate. |
| AI-10 | 54/893 | exact / different / different: “whether §5 Option 5 may ship as an optional backend under I2.” | none | Optional backend not built. |
| AI-11 | 55/894 | exact / exact / different: “admission of each core dependency under I2 (NFR-9).” | S1.3 | P55 also globally applies to later dependency additions. No gate on its two producers is right; any dependencies of the producers themselves need the maintainer's admission first (F8). |
| AI-12 | 56/895 | exact / different / different: “closing PRD Open question 5 and VISION Open question 4.” | S4.6 | Does not displace AI-3. S4.6 waits on both, as intended. |

### 5. Dependency graph

Script: parsed `Deps` and `Blocked`, checked references and depth-first cycles, then computed transitive predecessors. A second pass assigned each CODE row one or more subject-specific M0 specs before checking reachability. A generic stack DOC is not a substitute for the relevant spec.

| Probe | Script output / assessment |
|---|---|
| Counts | **125**: DOC 20, CODE 86, TEST 14, OPS 5. |
| M0 | 17 DOC = 17. |
| M1 | 22 CODE, 1 TEST, 3 OPS = 26. |
| M2 | 15 CODE, 2 TEST = 17. |
| M3 | 19 CODE, 3 TEST = 22. |
| M4 | 11 CODE, 3 TEST = 14. |
| M5 | 14 CODE, 3 TEST = 17 (15 if second-host branch omitted). |
| M6 | 5 CODE, 2 TEST, 2 OPS, 3 DOC = 12. |
| Structural errors | Unknown story/gate `[]`; later milestones `[]`; later rows within same milestone `[]`; cycles `[]`. |
| Any transitive DOC | CODE without any predecessor DOC `[]`. Direct DOC: **17/86**: S1.4, S1.6, S1.7, S1.9, S1.10, S1.11, S1.12, S1.16, S1.17, S4.1, S4.12, S5.7, S5.12, S5.14, S5.16, S6.1, S6.2. P84 inaccurately implies direct edges throughout. |
| Subject-specific DOC closure | **80/86** have all assigned links; six missing pairs: S2.4→S0.7, S2.7→S0.8, S2.9→S0.7, S3.4→S0.6, S4.5→S0.5, S5.4→S0.5. S2.7 needs the adapter stop semantics, not selection of a specific vendor for all cancellation logic. F9. |
| Explicit acceptance IDs absent in closure | `[(S3.4, S0.6)]`. Its operation allowlist is unresolved without the runner LLD. F9. |
| Semantic dependency probes | S1.26 reaches S1.17/S1.24/S0.17, not S3.2/S3.11 (F1); S2.17 reaches neither S2.7 nor S2.9; S4.13 reaches S4.12 but not the completed candidate read S1.23; S4.14 reaches neither S4.8 nor S3.17/S3.18; S6.11 reaches neither S2.8 nor S3.19; wire only prerequisites of the test's actual cases (F9). |
| Effective release-gate links | S4.14 and S6.11: AI-1, AI-2, AI-4, AI-5, AI-11; **no AI-3/AI-12**. S6.12: AI-1, AI-2, AI-3, AI-4, AI-5, AI-6, AI-11. Neither S6.11 nor S6.12 reaches S6.6, S6.9, or conditional S5.17; those are milestone completion requirements, not inherently prerequisites for one clean-install test. F11. |

### 6. Story quality

Script sampled the first, one-third, two-thirds and last story in each milestone (28); defects in S2.12/S2.17/S3.22/S4.14/S6.12 prompted widening to **all 125**. The second pass read every acceptance for one behavior, one scenario suite/artefact or one DOC; the marker screen found **0/100 CODE/TEST missing `tests pass`**. No exact `as appropriate`, `robust`, or `properly` in the story rows. Script candidates and manual adjudication follow; multiple assertions on the same behavior are not independent stories. Every ID in each continuous milestone range was checked; rows without a flagged exception passed the quality screen (this is not an architecture or gate pass).

| Milestone | Initial IDs | Final tally / population | Quality result after widening |
|---|---|---|---|
| M0 | S0.1, S0.6, S0.12, S0.17 | 17/17 (S0.1–17) | Each one document with DOC-OK. `supported` in S0.7 delegates a platform choice, not subjective success; retain the allowed runtime alternatives (F15). S0.12 should state the compiled-in provider boundary and locations for the out-of-process seam (H764), not build the deferred host; the summary at P36 sets the correct rule. |
| M1 | S1.1, S1.9, S1.18, S1.26 | 26/26 (S1.1–26) | `clean` (S1.1) = allow-list compliant; `current` (S1.25) needs an actual SHA at effect time (F1). `nothing else is needed` (S1.5) is unbounded and conflicts with documented prerequisites if literal; clarify topology instead (F10). S1.26 references a runnable harness; its security acceptance is too weak (F1). |
| M2 | S2.1, S2.6, S2.12, S2.17 | 17/17 (S2.1–17) | `unmatched` (S2.12) does not say what counts as an orphan (F17); `authorised` on artifact reads (S2.14) should resolve to the LLD policy. Independent fault injections can be a suite, but the suite/exit does not provide matching cancel/timeout proof (F9). Confinement scope F14. |
| M3 | S3.1, S3.8, S3.15, S3.22 | 22/22 (S3.1–22) | `authorised` audit query (S3.9) is observable using repo membership; `current` checks (S3.16) are explicitly tied to SHA. S3.22 is one suite; attach the exact missing/errored gate cases (F1) and external gate dependency (F9). |
| M4 | S4.1, S4.5, S4.10, S4.14 | 14/14 (S4.1–14) | `supported` runner (S4.8) is defined by S0.7. S4.11 combines tool holds, allow/deny, audit failure coverage and terminal handling; use one permission suspension/resolution behavior with its existing cancel/timeout cases/ties (F3/F4). S4.14 references an observable PRD scenario but could run against ungated pilot scope (F5). |
| M5 | S5.1, S5.6, S5.12, S5.17 | 17/17 (S5.1–17) | Individual budget assertions, negative extension cases and telemetry checks are observable; S5.12's metric inventory is one metric surface (H843); S5.13 is one command; S5.17 has two host runs of one conditional suite, not two independent behaviors. |
| M6 | S6.1, S6.5, S6.9, S6.12 | 12/12 (S6.1–12) | `clean` host (S6.11) and `representative` repos (S6.12) must use the PRD prerequisites/AI-6 inputs, not reviewer discretion. S6.8–10 each one document with a reviewer exercise or explicit record fields. Upgrade sequence, prior-runner proof and release evidence need tightening (F7/F18/F11). |

### 7. Scope

Script crossed each story's title, Traces and acceptance against P1/withdrawn IDs, perimeter terms and conditional words; manual sweep covered every excluded item in H106–124 and R157–166.

| Source boundary | Script hits and result |
|---|---|
| P1/withdrawn | `S0.10, S5.16, S5.17` reference FR-20; no story hit for FR-7, FR-8, FR-30 or FR-33. No build of those P1 seams. |
| Second host | S0.10 AI-5; S5.16/S5.17 AI-1/5/8. R124: “becomes P0 if option set 3 resolves to A before HLD approval”. P298 copies it, but P230 only conditions on resolving to A; H710/888 place confirmation before approval. Require explicit approval record and conditional release evidence (F11). |
| First pair | S1.17/S4.12 `selected pair`, both AI-4; S0.8 waits for written check, downstream tests inherit. H542 first pair remains conditional; use permitted paths, with FR-6 obligations (F6). |
| Pilot tier | S4.6 explicitly conditional; AI-3/AI-12. S6.12 `pilot tier` AI-3/6. S6.11 `pilot repo` only direct AI-1, no AI-3 in closure; see F5/F11. H131/H138 and H391 can require redesign, not a microVM or no-egress build in this plan. |
| Tenancy/edition/plugins | Hits: S0.12, S4.12, S6.7, S6.8, S6.11. S4.12 `enterprise` is agent billing, not Enterprise module; other hits enforce packaging/exclusions. No hosted, embedding, multi-org, branding, marketplace or in-server untrusted plugins. P0 versioned seam does not require a shipped external host (R162). |
| Isolation/agent interaction | Hits: S0.8, S1.17, S2.17, S4.10, S4.12, S4.13, S6.8. No ACP/MCP ingestion, parity or consumer login; `resume`/`steering` are recovery or capability denials. No shipped hostile/microVM, extra OS, provider matrix or guaranteed exfiltration/opaque dollar cap; refusal needs to be enforced (F5). |
| Merge/clients/ops | Hits: S3.4, S3.16, S3.21, S6.8, S6.11. Negative merge/no desktop/no workflow cluster, not those features. No HA, air-gap, single-user no-Postgres, audit signing/export or alternate clients found. |

### 8. Milestones

Script joined P68–74 with P265–271 by milestone, and enumerated H198–211. Output: 7 matched exits, 14 source workflow steps, 12.0 estimated post-HOLD weeks, M1 claims steps `1 to 5, 8, 10, 11`; P112 expressly omits roles, pre-PR checks, lease expiry, container tier, second adapter and budgets. Manual coverage below distinguishes an intentional thin slice from an invariant violation.

| Milestone / §1 step | Lines | Observability, prerequisite or coverage result |
|---|---|---|
| M0 | P68/P265 | Runnable by human status/review search; external gate closure may delay approvals; no code needed. |
| M1 | P69/P266 | Compose+S1.26 with test OIDC identities and one test repo/agent/runner; measurable one PR. Current thin slice permits unauthorized approval; cannot assume M3 to validate it (F1). |
| M2 | P70/P267 | Faults and outcomes observable; S2.16/S2.17 do not test the listed cancel/time-limit exits, and no path from S2.17 to their implementations. Test by S2.7/S2.9 or include them in existing suite (F9). |
| M3 | P71/P268 | Staleness, audit failure, denied runner and reconstructable query are observable; claimed steps 9–13 need actual authorized reviewer/check/status/protection fixtures (F1). No later-milestone implementation required on trusted-local. |
| M4 | P72/P269 | Isolation+adapter matrix are measurable; “Both agents complete a run on both tiers” is stronger than “produce event streams and diffs” unless termination is also asserted. Full container FR-3 remains testable on a controlled fixture; a pilot needs AI-3 (F5/F9). |
| M5 | P73/P270 | All explicit outcomes measurable with S5.1/S5.4/S5.9/S5.15; `A reviewer runs` lists extension/telemetry/latency, not the budget proof. Conditional host proof belongs to M5 or release only when eligible (F11). |
| M6 | P74/P271 | Install and restore observable, using existing stories; proof column names S6.12 but runnable exit omits its benchmark verdict and does not require S5.17 if selected. Complete all required stories and gates (F11). |
| §1.1 | H198 | Yes: S1.7–9/S1.20, configured repo plus task/run, member role only nominal before M3 (F1). |
| §1.2 | H199 | Partial: S1.10–11 policy/audit/enqueue; money reservation intentionally in S5.2. |
| §1.3 | H200 | Partial: outbound claim/spec/epoch/credentials S1.12–15; eligibility and lease safety F2. |
| §1.4 | H201 | Yes for one tier: S1.16 worktree; container intentionally M4. |
| §1.5 | H202 | Yes: S1.17–19 adapter and ordered events. |
| §1.6 | H203 | Deferred to S4.11; happy-path fixture need not prompt. |
| §1.7 | H204 | Deferred to M2/M4; happy-path fixture need not cancel or time out. |
| §1.8 | H205 | Yes: S1.21–23 runner commit transfer, server push, diff and recorded SHA. |
| §1.9 | H206 | No: P112 sets zero required checks; qualify it as a synthetic no-check policy, not a bypass where checks are required (F1). |
| §1.10 | H207 | Partial: SHA and second identity S1.24/exit, but role authorization omitted, rejection deferred (F1). |
| §1.11 | H208 | Partial: S1.25 deduplicates PR and requires approval; fail-closed gate bit beyond user approval not established until M3 (F1). |
| §1.12 | H209 | Outside task→PR exit; S3.14–17 add host checks/status and staleness. |
| §1.13 | H210 | Outside task→PR exit; host-only human merge in M3 scenario, no baton merge. |
| §1.14 | H211 | Deferred: S2.11 disposal and S3.9 audit query; do not claim M1 reports whole lifecycle. |

### 9. Format and hygiene

| Probe | Command or script output | Result |
|---|---|---|
| README format | headings: P5 Source design docs; P39 Gates before code; P58 Milestones; P76 Stories; P250 Verification strategy; P324 Risks; P340 Review log | All README 7–8 sections in order; additional gate section does not displace any. Story table has IDs, titles, acceptance and dependencies. README 10 read with H3's express draft permission. |
| Body byte cap | `LC_ALL=C awk '/^## Review log/{exit} {print}' <plan> \| wc -c` → `54340`; file `54441` bytes, 342 lines | PASS ≤60,000 bytes. |
| HTML comments | delimiter `rg`: exit 1; no stdout | PASS. |
| Review log | P341–342 header and separator only; data rows: `0` | PASS. |
| Required private-token scan | specified case-insensitive `rg`: exit 1; no stdout | PASS. |
| Required absolute-home scan | specified path `rg`: exit 1; no stdout | PASS. |
| Milestone names/counts and story IDs | mismatches `[]`; undefined references `[]`; duplicate story definitions `[]` | PASS across milestone table, story headings, story references and verification. |
| Run states | `Near state forms: []`; all 15 diagram state spellings present; `merged` stays lowercase, as in H583 | PASS. Lower-case casefold hits like `candidate`, `failed`, `running` and `review` were inspected as ordinary prose, not alternate state labels. |
| Tiers | scan hits: `trusted-local` (P22/23/69/131/200/201/266); `hardened container` and `container tier`; `microVM` and `microVM tier` | PASS on identifier spelling; the latter two labels vary only as prose, as in H356/391/820–824. No different runtime tier identifier is assigned. |

## What is strong

- P3/P82/P330 carry H3's HOLD expressly; all 105 executable stories carry direct AI-1, and DOC drafts are distinguished from permission to execute code.
- The plan makes most provisional choices visible: written vendor check before the pair, survey and primary-source verification before the second Git host, and pilot threat review/PRD question before the default. Runtime, wire and schema choices are mostly left to named LLDs.
- The DAG is structurally clean and spans a coherent task-to-PR slice through CLI/API, Postgres, runner, executor, adapter and host. Red/green verification, golden fixtures, real Postgres privilege tests, and named fault cases are concrete.
- All PRD entries have an accounting, and all unconditional P0 IDs have a named story. The plans for idempotent host effects, separate purgeable payloads, no runtime extension loading, and a clean core-only build preserve important constraints.

## Learnings / mistakes

- My first whole-plan view omitted text. I caught both truncation markers, then re-read contiguous ranges through line 342; never infer completeness from a rendered full-file command.
- A graph pass initially showed every CODE story reached some DOC. Checking the relevant document instead exposed missing paths such as S3.4→S0.6; reachability to any DOC is not specification coverage.
- The hygiene-table insertion emitted a Python invalid-escape warning for a Markdown pipe. I verified the saved text and used raw strings or literal shell input for such snippets thereafter.
- My first evidence pass found punctuation added inside several quotation marks. I moved it outside and checked exact source spans; a faithful fragment must match the source bytes, not just its meaning.

## Re-verification of DRAFT v2 (2026-11-27)

### Verdict on v2

**REVISE (HIGH confidence: exact source, graph and byte checks).** Of F1–F18, 16 are CLOSED, F2 and F9 are PARTLY, and none is NOT CLOSED; new F19 is BLOCKING. The verdict follows from BLOCKING items alone: M1 candidate upload lacks lease-expiry refusal, one CODE story misses its specifying CLI document, and release NFR-2 evidence no longer requires representative pilot repos. The revised reviewer/SHA/audit contracts are sufficient on M1's own path; its remaining fencing gap does not require renewal or a later milestone. The byte-neutral F2/F9 corrections and byte-saving F19 correction fit the cap; with the recommended status below the body is 59,952 bytes. The HOLD and maintainer-owned decisions remain intact, and neither this review nor a future plan-quality APPROVE authorizes code. **Exact recommended status line:** `> Status: DRAFT v2 — REVISE (re-verified 2026-11-27; F2/F9 PARTLY; F19 BLOCKING open). HOLD inherited from HLD-000: the seven R3 §G experiments are UNRUN; no CODE, TEST or OPS story may start until the maintainer lifts that hold. Drafted under the HLD's "plans may be drafted" clause.`

### Findings F1 to F18

V denotes the DRAFT v2 plan; H and R denote HLD-000 and PRD-000, with the same source line numbering as review 1. Historic P citations above remain v1 citations. Closure is checked against the source requirement, not the author's disposition label or my preferred wording.

| Finding | Tag | Result (CLOSED / PARTLY / NOT CLOSED) | Evidence in v2 (line number and exact quote) | Source line it now satisfies | What remains, if anything |
|---|---|---|---|---|---|
| F1 | BLOCKING | CLOSED | V83: “signed-in users holding that role with membership of the repo”; V141: “the outbox worker opens one PR only if, at that moment, a reviewer's approval is still current at the candidate head SHA”; V140: “a policy naming one stays ineligible (no check runs before M3)”; V185: “an injected evaluation error blocks it” | H207–208 (authorised reviewer and current-SHA gate), H739 (repo scoping), R120 (both evaluation-error phases). | S0.4's fixture roles plus the M1 negative tests suffice; S1.26 need not reach S3.2 or S3.11, since role administration and running nonempty pre-PR checks are not M1's claimed behavior. V69/V142 keep branch protection active; S3.12/S3.16 own the later full gate cases. |
| F2 | BLOCKING | PARTLY | V131: “only an ineligible one, the run stays Queued”; V134: “or sent after the lease expired, is refused”; V137: “an upload under a stale epoch is refused”; V113: “until S2.1 an M1 run fits one lease interval” | H200 (eligible fenced claim), H441 (fencing and credential expiry with lease), H583 (no second ambiguous writer). | Eligibility, second-claim refusal and event fencing are closed, and deferring renewal for a bounded M1 fixture is sufficient. Candidate-upload expiry is not tested: expiry and an old epoch are distinct (V134 itself tests both), and a slow or interrupted run can outlive its lease even without a second claim. S2.3 postpones credential-expiry refusal to M2. Smallest fix: V137 replace `stale epoch` with `stale epoch or expired lease` (+17 bytes); V131 reorder `a lease with S0.6's expiry and per-run credentials` to `a lease and per-run credentials with S0.6's expiry` (0 bytes) so the claim grants lease-bound credentials. Equal safe trim at V18: replace `Quoted in HLD-000's words; ` with `HLD-000's words; ` (−10 bytes) and `a bare § is an HLD-000 Design section` with `a bare § is an HLD-000 section` (−7 bytes). Net 0; body remains 59,958 bytes. |
| F3 | BLOCKING | CLOSED | V141: “The gate decision, its audit event and the PR outbox entry commit in one transaction before any host call”; V185: “the transition commits only with its audit event”; V209: “decision, state change, audit event and the answer for the runner commit in one transaction before the answer is delivered”; V209: “with policy evaluation unavailable or the audit write rejected the tool is not granted” | H157 (audit before privilege), H550 (transaction and outbox), R126–127 (denied grants and complete audit). | The M1 PR transition has its own atomic audit contract, without a later-milestone dependency. S3.20 tests failed audit at approval, PR and merge eligibility; S4.11 adds permission decisions to S3.9's query. Host I/O remains outside the transaction. |
| F4 | BLOCKING | CLOSED | V94: “resolving against §1 step 7, with no new state, the path an unconfirmed stop takes from AwaitingInput”; V209: “an unconfirmed stop shows NeedsReconciliation by the path S0.2 specifies, never a completed stop”; V209: “the run returns to Running” | H204 (unconfirmed stop), H559/H573–576 (state paths), R117 (observable unresolved cancellation). | No remaining condition. S0.2 owns resolving the diagram/detail ambiguity before code; S0.6 specifies stop confirmation. |
| F5 | BLOCKING | CLOSED | V203: “ineligible or unknown work is denied, never moved to another tier”; V212: “On a controlled fixture repo”; V250: “on a tier the recorded AI-3 result makes that repo eligible for”; V250 Blocked: “AI-1, AI-3, AI-12” | H391 (bounded envelope; hostile code refused), H886 (pilot eligibility), H138 (strict no-egress). | S4.14 need not carry AI-3 or AI-12: V195 explicitly confines pre-decision container runs to controlled fixture repos, S0.7/S0.9 specify affirmative eligibility, and S6.11 carries both pilot gates. V335 sends an invalidated tier/egress assumption to re-planning rather than substitution. |
| F6 | BLOCKING | CLOSED | V100: “records how each selected adapter meets FR-6's API-key and enterprise-billing path support”; V211: “each adapter's credential-path support is as S0.8 records” | R110 (both support paths and non-consumer execution), H542 (written vendor selection). | No remaining condition. S4.13 retains the non-consumer run checks and checks the specified support; V48 escalates infeasibility to the PRD owner before S1.17. The requirement is not changed to one arbitrary path. |
| F7 | BLOCKING | CLOSED | V243: “it freezes writes and claims, then takes that upgrade's own backup”; V245: “a rollback restores that upgrade's own backup in a test environment, and the last audit event and run state committed before the freeze are present” | H803 (freeze and no committed-write loss), H585 (rollback versus disaster restore), R151 (upgrade/restore). | No remaining condition. S6.4 keeps refusal through acceptance or rollback; S6.6 tests both a write and a claim during the freeze. S6.3 remains the separate disaster-restore case. |
| F8 | BLOCKING | CLOSED | V117/V118: “the check adds no core dependency the maintainer has not admitted on record (AI-11)”; V55: “a core dependency either needs is admitted by the maintainer, on record, before it is added” | H894 (each core dependency admitted), H258 (licence check). | No self-dependency is introduced: the maintainer admits any bootstrap dependency before it is added; the checks need not already exist to be written. |
| F9 | BLOCKING | PARTLY | V173 Deps: “S0.6, S3.2”; V270: “The fault suite, then the S2.7 and S2.9 tests”; V85: “directly or through an earlier story” | H441 (runner operation boundary), H687 (local ceilings), H204 (cancel/timeout cases). | S2.17 need not reach S2.7/S2.9: the M2 verification row explicitly runs their story tests in addition to the fault suite. The six cited DOC edges and five test prerequisites are closed, but the same missing-spec cause also affects S4.9: V207 promises “a feature the agent lacks shows unavailable before dispatch in API and CLI”, with only “S1.17” in Deps and no path to S0.5, the specifying CLI LLD (V97; H221; R109). Missed in review 1; merged here to preserve one cause, one finding. Smallest fix: add `S0.5, ` to S4.9's Deps (+6 bytes); equal safe trim V7: `Statuses are quoted from each file as read on` → `Each file's status is quoted as read on` (−6 bytes). Net 0; body stays 59,958 bytes. S5.6 promises no CLI behavior and does not need that edge. |
| F10 | BLOCKING | CLOSED | V121: “with its documented prerequisites in place, starts server, Postgres and one runner”; V121: “no separate workflow cluster runs” | H795 (Compose topology and same-image runners), R144 (external prerequisites). | No remaining condition. Image layout stays with S0.13 rather than mandating Postgres inside the product image; S6.1 retains the same-image additional runner. |
| F11 | BLOCKING | CLOSED | V74: “S6.12 reads NFR-1 PASS and holds the NFR-2 report”; V74: “every P0 story (S5.17 if FR-20 is P0) is accepted and every applicable gate closed”; V233: “P0 only if the maintainer records, before HLD-000 approval, that the partner repo survey resolves PRD option set 3 to A” | R103 (all P0 before alpha), R144 (miss is not waived), R124 (FR-20 timing), H889 (release benchmark gate). | Release now requires the measured verdict, report, applicable gates and conditional test; producing a FAIL report cannot pass M6. The changed sampling criterion in S6.12 is assessed separately as a revision-introduced cause. |
| F12 | ADVISORY | CLOSED | V13: “VISION APPROVED v2; PRD-000 APPROVED v2; R2 APPROVED v2; R3 APPROVED v4; R1 APPROVED v2”; V22: “Every run gets its own checkout and branch (FR-9). Tier is a policy attribute shown before dispatch (FR-10)”; V53: “reassessing §3.2 Option 4 and an out-of-process Wasm host under §9.1 Option 1.” | H8 (Inputs), H356 (tier statement), H884–895 (all action-item subjects, owners and blockers). | Literal source columns are now distinct from the plan-impact column; all 12 owner, subject and blocker comparisons pass. Exact fragments, not ellipses presented as source text, suffice. |
| F13 | ADVISORY | CLOSED | V278: “the stories whose acceptance lines together cover the PRD's Accept line”; V309 Verified by: “S1.20, S2.8, S3.19, S6.11”; V284: “supplemental: S6.7, core-only build; conditional: S5.17”; V301: “conditional; specification: S0.10” | R132 (distributed CLI acceptance), R107 (core-only workflow), R124 (conditional second host). | Four columns suffice: parentheses explicitly distinguish specification, supplemental and conditional evidence from full acceptance. The corrected FR-28 set covers start/cancel/diff/gate/PR. The recomputed matrix comparison below accounts for all remaining literal deltas. |
| F14 | BLOCKING | CLOSED | V162: “A checkout path containing a symlink and one containing a traversal segment are each rejected”; V162: “even when the path would stay inside the runner's checkout root” | H356 (symlinks and traversal rejected). | No remaining condition: the weaker outside-root-only policy is gone. |
| F15 | ADVISORY | CLOSED | V99: “rootless or user-namespaced”; V99: “which of the two modes it used” | H795 (runtime alternative), H137 (measured runner support). | S0.7 retains both permitted modes and records the AI-6 owner's measured mode; it does not select a concrete runtime. |
| F16 | BLOCKING | CLOSED | V95: “each carried over TLS”; V105: “where client-to-server TLS terminates”; V122: “a token sent to the documented endpoint without TLS is denied”; V250: “CLI results, read over TLS, equal API reads” | H818 (client/server TLS), H238 (HTTPS). | API/install LLDs allocate the boundary; M1 and release tests enforce it. No library or termination topology is invented. |
| F17 | BLOCKING | CLOSED | V159: “only an executor meeting S0.2's criteria for a confirmed baton-owned orphan”; V159: “an executor assigned to an active run and one baton did not create both survive”; V99: “failure ownership: provider reports, reconciler decides” | H350 (provider/reconciler ownership), H841 (reconciliation then disposal). | A list mismatch is no longer the disposal authority; both protected negative cases are observable. |
| F18 | BLOCKING | CLOSED | V106: “the compatibility artefact (the previous release's runner build) that the upgrade test runs”; V244: “The previous release's runner build, unmodified”; V244: “runs from before the upgrade stay readable” | H803 (previous runner version and old-run reads). | The actual prior build, not a protocol-number surrogate, is now required. |

### New findings

1. **F19 [BLOCKING] — The alpha report can accept an unrepresentative pilot sample.** Introduced by the revision: v1 P248 required representative pilot repos; V251 now accepts results “on the pilot repos the AI-6 owner names”. R145 explicitly requires “on representative pilot repos”. The owner must choose and measure the sample, but that does not remove the required sampling property; naming arbitrary convenient pilot repos can satisfy the new acceptance while building the wrong NFR-2 evidence artifact. S0.15 merely specifies the NFR-2 report and S5.13 calculates stages, so neither restores that testable criterion. **Smallest fix:** V251 replace `on the pilot repos the AI-6 owner names` with `on representative pilot repos` (−10 bytes). It saves rather than costs bytes, so no compensating deletion is required; AI-6's owner remains stated earlier in the same cell. With this fix alone the body is 59,948 bytes; with F2/F9's byte-neutral fixes it is still 59,948 bytes.

### Check tables (v2)

#### 1. Requirement coverage, independently recomputed

Script parsed the 44 PRD requirement entries and story title/Traces/acceptance before comparing with Delivered/Verified columns; output: **39 unconditional P0; P0 without a story `[]`; unknown requirement IDs `[]`; matrix-only story mappings `[]`.** All 44 priority/withdrawal dispositions match the source, including the literal FR-20 condition. Omitted M0 specifications are intentional under V278; the only other literal delta is NFR-1→S6.11, because that test consumes the prerequisites but does not perform the three-attempt benchmark. It is not missing NFR-1 proof. These are literal mappings, not claims that an ID mention itself proves acceptance; F2/F9/F19 qualify the safety, dependency and NFR evidence.

| Requirement | Source line; exact priority/withdrawal | Recomputed story IDs | Difference from matrix | Result |
|---|---|---|---|---|
| FR-1 | R105; P0 | S0.3, S1.7, S1.8, S1.9 | omitted M0: S0.3 | Mapped |
| FR-2 | R106; P0 | S0.3, S1.11, S1.18, S1.19, S1.20, S2.10, S2.16 | omitted M0: S0.3 | Mapped |
| FR-3 | R107; P0 | S0.17, S1.26, S4.14, S5.17, S6.7, S6.11 | omitted M0: S0.17 | Mapped |
| FR-4 | R108; P0 | S0.8, S1.17, S4.12, S4.13 | omitted M0: S0.8 | Mapped |
| FR-5 | R109; P0 | S0.8, S4.9, S4.10, S4.11 | omitted M0: S0.8 | Mapped; F9 dependency open |
| FR-6 | R110; P0 | S0.8, S1.14, S1.17, S4.12, S4.13 | omitted M0: S0.8 | Mapped |
| FR-7 | R111; P1 | — | none | No alpha story; P1 |
| FR-8 | R112; P1 | — | none | No alpha story; P1 |
| FR-9 | R113; P0 | S0.7, S1.16, S2.11, S2.15, S2.16 | omitted M0: S0.7 | Mapped |
| FR-10 | R114; P0 | S0.7, S1.10, S1.16, S4.5, S4.8 | omitted M0: S0.7 | Mapped |
| FR-11 | R115; P0 | S0.7, S4.1, S4.2, S4.5, S4.6, S4.8 | omitted M0: S0.7 | Mapped |
| FR-12 | R116; P0 | S0.6, S1.12, S1.15, S2.1, S2.17, S6.1 | omitted M0: S0.6 | Mapped; F2 open |
| FR-13 | R117; P0 | S0.6, S2.5, S2.7, S2.8, S4.11 | omitted M0: S0.6 | Mapped |
| FR-14 | R118; P0 | S0.2, S0.6, S1.15, S1.18, S1.21, S2.1, S2.2, S2.4, S2.5, S2.6, S2.12, S2.17 | omitted M0: S0.2, S0.6 | Mapped; F2 open |
| FR-15 | R119; P0 | S0.3, S1.21, S1.22, S1.23, S3.19 | omitted M0: S0.3 | Mapped |
| FR-16 | R120; P0 | S0.9, S1.24, S3.11, S3.12, S3.16, S3.17, S3.22, S4.7 | omitted M0: S0.9 | Mapped |
| FR-17 | R121; P0 | S0.9, S1.24, S3.4, S3.13, S3.22 | omitted M0: S0.9 | Mapped |
| FR-18 | R122; P0 | S0.10, S1.25, S2.13, S3.14, S3.15, S3.16, S3.22 | omitted M0: S0.10 | Mapped |
| FR-19 | R123; P0 | S0.10, S1.25, S6.11 | none | Mapped |
| FR-20 | R124; P1; becomes P0 if option set 3 resolves to A before HLD approval | S0.10, S5.16, S5.17 | none | Mapped |
| FR-21 | R125; P0 | S0.9, S1.10, S3.5, S3.6, S4.3 | omitted M0: S0.9 | Mapped |
| FR-22 | R126; P0 | S0.9, S0.11, S1.11, S1.25, S3.7, S3.12, S3.16, S3.20, S4.11 | omitted M0: S0.9, S0.11 | Mapped |
| FR-23 | R127; P0 | S0.11, S3.5, S3.8, S3.9, S4.11 | omitted M0: S0.11 | Mapped |
| FR-24 | R128; P0 | S0.9, S2.9, S4.4, S5.1 | omitted M0: S0.9 | Mapped |
| FR-25 | R129; P0 | S0.9, S5.2, S5.3, S5.4, S5.5, S5.6 | omitted M0: S0.9 | Mapped |
| FR-26 | R130; P0 | S0.4, S1.24, S3.1, S3.2, S3.4, S3.22 | omitted M0: S0.4 | Mapped |
| FR-27 | R131; P0 | S0.3, S1.6, S1.19, S1.23, S3.21, S6.9 | omitted M0: S0.3 | Mapped |
| FR-28 | R132; P0 | S0.5, S1.9, S1.20, S2.8, S3.19, S6.11 | omitted M0: S0.5 | Mapped |
| FR-29 | R133; P0 | S0.12, S5.7, S5.8, S5.9 | none | Mapped |
| FR-30 | R134; P1 | — | none | No alpha story; P1 |
| FR-31 | R135; P0 | S0.13, S1.3, S1.5, S6.1, S6.8, S6.11 | omitted M0: S0.13 | Mapped |
| FR-32 | R136; P0 | S0.16, S5.14, S5.15 | omitted M0: S0.16 | Mapped |
| FR-33 | R137; withdrawn, see Review log | — | none | No story; withdrawn |
| FR-34 | R138; P0 | S0.4, S1.6, S3.2 | omitted M0: S0.4 | Mapped |
| NFR-1 | R144; P0 | S0.13, S6.8, S6.10, S6.11, S6.12 | omitted M0: S0.13; other: S6.11 | Mapped |
| NFR-2 | R145; P0 | S0.15, S5.12, S5.13, S6.12 | omitted M0: S0.15 | Mapped; F19 sample condition open |
| NFR-3 | R146; P0 | S0.2, S0.17, S1.8, S2.17, S3.18 | omitted M0: S0.2, S0.17 | Mapped |
| NFR-4 | R147; P0 | S0.7, S4.1, S4.2, S4.5, S4.8 | omitted M0: S0.7 | Mapped |
| NFR-5 | R148; P0 | S0.4, S0.11, S1.6, S1.13, S1.14, S2.3, S3.4, S3.10, S5.15 | omitted M0: S0.4, S0.11 | Mapped |
| NFR-6 | R149; P0 | S0.4, S1.19, S3.3 | omitted M0: S0.4 | Mapped |
| NFR-7 | R150; P0 | S4.14, S6.11 | none | Mapped |
| NFR-8 | R151; P0 | S0.14, S1.4, S2.14, S6.2, S6.3, S6.4, S6.5, S6.6 | omitted M0: S0.14 | Mapped |
| NFR-9 | R152; P0 | S0.1, S1.1, S1.2, S6.7, S6.11 | omitted M0: S0.1 | Mapped |
| NFR-10 | R153; P0 | S0.11, S1.11, S3.8, S3.20, S5.10, S5.11 | omitted M0: S0.11 | Mapped |

#### 2–3. Changed decisions and reserved implementation choices

Script: literal substring search of every double-quoted span in V13 and all D1–D18 rows, restricted to the HLD body; row-by-row source comparison for the action items. Results are in quotation order. This also checks shortened D1/D4/D15/D16 spans, not only the seven singled out in the handoff.

| Item | V line | Script output (H lines) | Result |
|---|---|---|---|
| Inputs | 13 | `[8]` | Exact contiguous source span. |
| D1 / D2 | 20 / 21 | `[217]` / `[42]` | Exact; AI-2 reversibility and Compose remain. |
| D3 | 22 | `[356, 356]` | Both spans exact; removed parenthetical is not represented by a false ellipsis. |
| D4 | 23 | `[389, 391, 391]` | Exact; bounded eligibility/default condition retained. |
| D5 | 24 | `[441, 441]` | Exact; eligibility/fencing acceptance is assessed in F2. |
| D6 | 25 | `[491, 542]` | Exact; vendor selection still owns the first pair. |
| D7 | 26 | `[548, 550, 550]` | Exact; at-least-once deduplication retained. |
| D8 / D9 | 27 / 28 | `[583]` / `[585]` | Exact; canonical states and separate retention retained. |
| D10 | 29 | `[649, 649]` | Exact; both gate phases and error/ineligible condition retained. |
| D11 / D12 | 30 / 31 | `[662, 662]` / `[677, 677]` | Exact. |
| D13 | 32 | `[687]` | Exact; local/disconnected ceilings retained. |
| D14 / D15 | 33 / 34 | `[710, 712]` / `[720, 720]` | Exact; survey condition and server-only writable identity retained. |
| D16 / D17 | 35 / 36 | `[739, 737, 737]` / `[764, 764, 774, 774]` | Exact; tenancy, contracts and edition boundary retained. |
| D18 | 37 | `[803, 803, 803]` | Exact; Compose remains in D2/S0.13/S1.5/S6.1, not lost by shortening D18. |
| Gate subjects/blockers | 45–56 | 12/12 subjects and 12/12 blockers exact at H884–895 | Passed; owners separately 12/12 exact. |

Changed-acceptance script: 42 cells; added/removed/renumbered story IDs `[]`; technology scan `[]`; literal-path scan `[]`. Manual reading of all 42 cells finds **no concrete language, library, schema/table/column name, wire format, configuration key or file path**, and no newly selected choice reserved by the HLD. The schema/wire/protocol/configuration terms occur as topics for S0.2/S0.3/S0.6/S0.7/S0.8/S0.12/S0.13/S0.14, not decided identifiers. Logical state, actor/SHA fields, Postgres/Compose, TLS, fencing, rootless/user-namespaced and secret references are source-fixed mechanisms (H550/H441/H795/H818/H737), not invented technologies. S2.15's checkout-root rule is H356's policy, not a path. S4.11's reconciliation path is explicitly assigned to S0.2. The missing approved CLI-spec predecessor is F9, not an invented concrete choice in the revised cell.

#### 4. HOLD and gates

Script parsed H884–895's owner, subject and Blocks into separate fields and compared them byte-for-byte with V45–56: **12/12 owner, 12/12 subject, 12/12 blocker exact**. Direct AI-1 on every executable story: **105/105**; exceptions `[]`. V3, V82 and V333 keep the maintainer-controlled HOLD and also bind TEST/OPS; documentation may be drafted, not used to authorize execution. A re-verification APPROVE would not close an action item or authorize code.

| Gate | V / H lines | Source-field comparison | Direct story gates from script | Operational result |
|---|---|---|---|---|
| AI-1 | 45 / 884 | owner/subject/blocker exact | every CODE/TEST/OPS | HOLD retained, no executable exception. |
| AI-2 | 46 / 885 | all exact | S0.1, S0.6, S0.7 | Document approvals wait; runner work inherits; Risk 2 re-plans a changed baseline. |
| AI-3 | 47 / 886 | all exact | S4.6, S6.11, S6.12 | Default/pilot blocked; S4.14 is controlled-fixture-only. |
| AI-4 | 48 / 887 | all exact | S0.8, S1.17, S4.12 | Vendor selection and FR-6 owner escalation occur before first adapter code. |
| AI-5 | 49 / 888 | all exact | S0.10, S5.16, S5.17 | Survey owns host selection and exact pre-HLD-approval priority condition. |
| AI-6 | 50 / 889 | all exact | S6.12 | S0.7 itself records runner mode evidence; M6 requires benchmark PASS/report. No producer self-gate. |
| AI-7 | 51 / 890 | all exact | S5.11 | S0.9 specifies/closes default; purge waits. |
| AI-8 | 52 / 891 | all exact | S5.16, S5.17 | Mapping is checked in S0.10; conditional consumers wait. |
| AI-9 | 53 / 892 | all exact | none | Deferred runtime/host reassessments remain outside P0. |
| AI-10 | 54 / 893 | all exact | none | Optional backend not built. |
| AI-11 | 55 / 894 | all exact | S1.3; global every dependency addition | S1.1/S1.2 explicitly require recorded admission of any dependency they add. |
| AI-12 | 56 / 895 | all exact | S4.6, S6.11 | Default and pilot carry both owner decisions, not only the security review. |

#### 5. Dependency graph and specifying-document closure

Script parses Deps/Blocked, checks undefined references and DFS cycles, then computes transitive predecessors. Relevant-spec mapping covers all 86 CODE rows, assigning API/identity/CLI, state/audit, runner/provider/adapter, policy/host, install/upgrade or observability/heartbeat documents by behavior. Direct DOC edges are not required when the relevant DOC is reached transitively; unrelated stack reachability is insufficient.

| Probe | Script output | Result |
|---|---|---|
| Total | 125: DOC 20, CODE 86, TEST 14, OPS 5 | IDs unchanged. |
| M0 | DOC 17 = 17 | Design only. |
| M1 | CODE 22, TEST 1, OPS 3 = 26 | First executable milestone. |
| M2 | CODE 15, TEST 2 = 17 | Count matches. |
| M3 | CODE 19, TEST 3 = 22 | Count matches. |
| M4 | CODE 11, TEST 3 = 14 | Count matches. |
| M5 | CODE 14, TEST 3 = 17 | Two stories conditional. |
| M6 | CODE 5, TEST 2, OPS 2, DOC 3 = 12 | Count matches. |
| Structural | unknown story/gate `[]`; later milestone `[]`; later same-milestone row `[]`; cycles `[]` | Clean structural DAG. |
| DOC coverage | CODE with no DOC `[]`; direct M0 DOC **23/86** | Generic coverage passes, not the relevant-spec test below. |
| Relevant-spec coverage | map count 86; unmapped CODE `[]`; **85/86** complete; missing `[(S4.9, S0.5)]` | F9 remains PARTLY. A provisional overbroad S5.6→S0.5 assignment was rejected: it names no CLI behavior. |
| Original six pairs | S2.4→S0.7, S2.7→S0.8, S2.9→S0.7, S3.4→S0.6, S4.5→S0.5, S5.4→S0.5: all `True` | All originally listed subject gaps closed. |
| Explicit acceptance references | references absent in closure `[]` | No dangling specifying-ID reference. |
| S1.26 | S1.17/S1.24/S0.17/S0.4 `True`; S3.2/S3.11 `False`; later-milestone predecessors `[]` | Minimum fixture roles/current-SHA/audit are M1-owned; no later dependency is needed for them. Expired-upload refusal remains F2, not a dependency on M2 renewal. |
| S2.17 | S2.7/S2.9 both `False` | Sufficient alternative: V270 explicitly runs both story-test sets at M2 exit; the suite does not claim those cases. |
| S4.13 | S4.12/S1.23 both `True` | Both adapters to Candidate with API-read diff now have prerequisites. |
| S4.14 | S4.8/S3.17 `True`; S3.18 `False` | Isolation/staleness reached; restart-gate case is not this suite's acceptance. No unrelated edge needed. |
| S6.11 | S2.8/S3.19 both `True` | Full CLI comparison prerequisites reached. |
| Effective S4.14 gates | AI-1, AI-2, AI-4, AI-5, AI-11 | Sufficient for controlled fixture; not pilot eligibility evidence. |
| Effective S6.11 gates | AI-1, AI-2, AI-3, AI-4, AI-5, AI-11, AI-12 | Both pilot decisions inherited/direct. |
| Effective S6.12 gates | AI-1, AI-2, AI-3, AI-4, AI-5, AI-6, AI-11, AI-12 | Release checks all applicable gates and every P0 story at V74. |

#### Prose/acceptance preservation and extra changes

| Probe | Script output / evidence | Result |
|---|---|---|
| All acceptance cells that got shorter | Only S2.2: v1 P148 **123** bytes → V149 **114** bytes (−9). V149: “Terminal status carrying an older epoch is rejected, as events (S1.18) and commits (S1.21) already are; tests pass”. | Read in full. Earlier event/commit cases moved to S1.18/S1.21, second-claim refusal to S1.15; Deps now reaches S1.21. No v1 assertion is lost in this shortening. Post-expiry upload testing is the still-open F2 condition, not a removed v1 test. |
| Longer cells and prose trims | All 41 other changed acceptance cells grew; S6.12's growth replaced the representative-sample requirement. Only changed story gate: S6.11 `AI-1` → `AI-1, AI-3, AI-12`; no gate removed. | Cannot confirm the author's blanket preservation claim: F19 loses one NFR condition despite net growth. Sources' removed use column is redundant with stories; estimates retain LOW confidence, rate/rounding, conditional omission and HOLD/clock; review's removed LLD-stop sentence survives in strengthened Risk 7 (V339). Other condensed risk/scope prose removes no acceptance or gate. |
| Extra S0.12 | V104: “compiled-in P0 providers with out-of-process extensions only on runners or as separate services”; H764. | Faithful boundary clarification, no scope creep and no optional host implementation added. |
| Extra S2.14 | V161: “a user S0.4 authorises reads them back”; S1.18 already reaches S0.4. | Makes authority explicit without deciding a role; no scope creep or invented decision. |
| Extra Verification M5 | V273 adds running S5.1/S5.4 story tests, already in its Proved by cell. | Correct evidence wiring, not new behavior. |
| Extra fault-level citations | V260 cites S2.13, S2.17, S3.7, S3.15, S3.20. | Host outage, death/duplicate/restart, policy failure, webhook loss and audit failure now point to their actual owning stories; no scope expansion. |
| Plan-defined quoted terms | V41 defines “Closed”; V278 defines “Delivered by” and “Verified by”. | Acceptable: clearly definitions of this plan's controls/table labels, not assertions of literal HLD wording. |

#### 6–8. Changed-story quality, scope and milestone exits

| Probe | Output / reviewed population | Result |
|---|---|---|
| Changed acceptance tally | M0 10; M1 14; M2 4; M3 4; M4 4; M5 1; M6 5 = **42/42** | All changed cells read; no cell selects a concrete implementation reserved for its LLD. |
| Full population screen | M0 17; M1 26; M2 17; M3 22; M4 14; M5 17; M6 12 = **125/125** | All rows read in full; the v1 one-behavior/document/suite assessment remains unless changed. Missing `tests pass` on CODE/TEST `[]`; judgment-word scan `[]`. |
| Scope/conditional gates | V62, V204, V233–234, V48–49, V335 | No added story or P1 scope; first pair is vendor-gated, default is AI-3/AI-12 conditional, second host keeps R124's timing and AI-5/AI-8. Boundary fixes do not build the deferred runtime/host. |
| M1 §1 slice | Steps 1–5, 8, 10–11; step 9 only vacuous for an explicit no-required-check fixture policy | No later-milestone prerequisites. Full permission/cancel, nonempty checks, host status/merge and terminal cleanup remain later breadth. Roles/current-SHA/audit now present; lease-expired candidate upload is the remaining F2 invariant. |
| M2/M4 evidence | V270 explicitly runs cancel/timeout tests; S4.13 reaches diff-read; S4.14 reaches isolation and staleness | Evidence alternatives close the originally cited test gaps; controlled fixtures are not claimed as pilot evidence. |
| M5/M6 exits | V73 requires conditional S5.17; V74 requires NFR-1 PASS, NFR-2 report, every P0 and every applicable gate | Exit outcomes are observable and cannot substitute a report artifact for PASS. F19 still permits the wrong NFR-2 sample property. |

#### 9. Format and hygiene

| Probe | Command/script output | Result |
|---|---|---|
| README sections | V5 Source design docs; V58 Milestones; V76 Stories; V253 Verification strategy; V327 Risks; V343 Review log | Required sections in order; V39 Gates is supplemental. |
| Body limit | Required `LC_ALL=C awk` byte count: **59,958**; entire plan **67,078** bytes, **372** lines | PASS: 42 bytes headroom; Review log excluded as specified. |
| HTML comments | Delimiter scan exit **1**, stdout empty; Python matching lines `[]` | PASS. |
| Private-token scan | Required case-insensitive four-token `rg` scan exit **1**, stdout empty | PASS; exact supplied scan was used, not a weaker pattern. |
| Absolute-home scan | Required `/Users/` `rg` scan exit **1**, stdout empty | PASS. |
| Story and milestone names | duplicate definitions `[]`; undefined references `[]`; milestone name mismatches `[]`; count mismatches `[]` | PASS, including retained S2.2 ID and changed title. |
| States/tiers | near-state spellings `[]`; all 15 exact canonical names present; code-span tier token set `[trusted-local]`; alternate identifier spellings `[]` | PASS. Hardened container and reserved microVM are source-consistent prose labels, not invented identifiers. |
| Review log | 18 distinct finding dispositions, all `changed`, no rebuttal | Appropriate for v2; the v1 empty-log criterion does not apply to a revised plan. Dispositions are not closure proof. |
| Minimal-fix fit | In-memory exact-row simulation of F2/F9/F19 corrections plus safe trims: **59,948** body bytes, **52** bytes headroom | No plan write performed. F2 +17/−17; F9 +6/−6; F19 −10. No acceptance, gate or condition trimmed. |
| Recommended status fit | Exact verdict status replacement adds **4** bytes; all fixes and status yield **59,952** body bytes, **48** bytes headroom | Fits without another trim; no plan write performed. |

### What is strong in v2

- Minimum role/repo authority, same-SHA PR gating, atomic PR audit and TLS are now on M1's own path. Breadth is deferred without requiring M1 to implement all administration or CI execution.
- The bounded container envelope is explicit: affirmative eligibility, no fallback, hostile code refusal, controlled fixtures before the pilot decision, and both owner gates on the pilot.
- Upgrade freeze precedes the upgrade-specific backup; the drill tests rollback with the last pre-freeze audit/state. Previous-runner compatibility uses an unmodified prior release build.
- Gate source text is literal and separate from plan impacts; the four-column matrix labels specification/supplemental/conditional evidence clearly; measured release outcomes cannot be waived by merely producing an artifact.
- The revised graph is structurally clean, and all original six missing DOC links and five test prerequisite links were corrected. Remaining fixes are small and fit inside the byte cap without deleting safety or acceptance conditions.

### Learnings / mistakes

- I initially followed a compacted example using a quoted home-variable path; `view` treated it literally and failed. I used the resolved input path thereafter: built-in path parsing is not shell expansion.
- Conversation search snippets remained capped even when requesting a larger snippet. I recovered only this thread's two original task messages read-only from the local store; never infer omitted instructions or substitute the latest relay for the original source requirements.
- I drafted the missed CLI dependency as a new finding before the duplicate-free pass. It shares F9's cause, so I merged it into F9 and renumbered the sole revision-introduced finding F19; one cause, one finding.
- A byte calculation for a prose trim was initially off by three bytes. The UTF-8 calculation caught it; the recorded fixes now use measured equal trims and an exact targeted-row simulation, not character guesses.
- Audit scripts had a failed comprehension, a backtick regex crossing lines, and a final gate parser treating numbered HLD action items as table rows. I corrected each and reran the failed probe before relying on it; parser errors are not audit results.
- The first broad relevant-spec map over-assigned the CLI LLD to S5.6, which promises no CLI behavior. I rejected that pair on the acceptance text and kept only S4.9's actual CLI dependency; dependency audits must follow promised behavior, not proximity.
- Several read-only calls automatically promoted despite the no-background-task instruction, including one requested with a longer foreground timeout. I did not launch, poll or delegate background work; incidental tool promotion is not permission to scaffold a later iteration.
- The author's longer S6.12 cell removed a required sampling property. Net growth and checking only shorter cells are not preservation proofs; compare changed clauses against their source requirement too.
- A post-compaction recovery first queried the legacy conversation database and the wrong message type; empty results exposed both errors. I recovered the exact task text read-only from this thread in the current store before writing the verdict; absence from one store is not absence of instructions.

## Final check of DRAFT v3 (2026-11-27)

### Verdict on v3

**REVISE (HIGH confidence: exact source and dependency checks).** Eighteen of F1–F19 are CLOSED; F9 is PARTLY; none are NOT CLOSED and there is no new numbered finding. F2 and F19 close, and both CLI LLD edges are now correct, but S3.3 still lacks the implemented read path needed to prove repo scoping, and other cases still lack prerequisites for behavior they explicitly promise. The verdict follows from that BLOCKING dependency defect alone, not from the optional F3 log clarification. The proposed APPROVED line would incorrectly say all findings are closed. Nothing in this review lifts the HOLD or authorizes implementation. **Exact recommended status line:** `> Status: DRAFT v3 — REVISE (final check 2026-11-27: F9 PARTLY; see PLAN-000-platform-alpha.review.md). Not approved for execution. HOLD inherited from HLD-000: the seven R3 §G experiments are UNRUN; no CODE, TEST or OPS story may start until the maintainer lifts that hold.`

### Open findings

W denotes DRAFT v3, V denotes DRAFT v2, P denotes DRAFT v1, and H and R denote HLD-000 and PRD-000. The source and test contract, not the author's disposition label, determines closure.

| Finding | Tag | Result (CLOSED / PARTLY / NOT CLOSED) | Evidence in v3 (line number and exact quote) | Source line it now satisfies | What remains, if anything |
|---|---|---|---|---|---|
| F2 | BLOCKING | CLOSED | W131: “a lease and per-run credentials with S0.6's expiry”; W137: “an upload under a stale epoch or expired lease is refused”; W134: “an event under any epoch but the run's current one, or sent after the lease expired, is refused” | H200, H441, H583, H835; H441: “Per-run credentials expire with the lease” | S1.15 still checks eligible claim, second-claim refusal and Queued on no eligible runner; S1.18/S1.21 cover both stale epoch and expiry. Neither M2 renewal nor simulating a second claim is needed to test a current-epoch, expired upload. |
| F9 | BLOCKING | PARTLY | W207: “a feature the agent lacks shows unavailable before dispatch in API and CLI”, Deps “S0.5, S1.17”; W172: “its tasks, runs or audit records by API or CLI”, Deps “S0.5, S3.2”; W270: “The fault suite, then the S2.7 and S2.9 tests” | H252 (thin CLI), H491 and R109 (capabilities); H737, H739 and R149 (scoped reads); H204 and H687 (stop/timeout) | **S4.9 CLOSED**: reaches S0.3/S0.5/S0.8. **S3.3 PARTLY**: the S0.5 CLI LLD edge is correct and present, but the promised task/run reads have no implemented CLI-read prerequisite, and its audit proof precedes the actual audit query and does not reach S0.11, which W103 says specifies “query scoping”. A generic deny for an absent endpoint cannot prove R149. Retain task/run scoping in S3.3 and require its real audit-path proof in S3.9 without a cycle. M2 remains sufficient as written. Same-cause executable gaps and exact repairs are below; do not duplicate F9 as a new numbered finding. |
| F19 | BLOCKING | CLOSED | W251: “on representative pilot repos”; W230: “median and tail duration per recorded stage for cold and warm worktree and container runs”; W251: “the AI-6 owner measured with S6.10 and S5.13” | R145: “on representative pilot repos”; H843 and H889 (measurement/report and owner) | Representation is again a release criterion without displacing the measured report or changing the owner. W251 acceptance is byte-identical to v1 P248. |

### Changes outside a numbered finding

| Item | Ruling | Exact evidence and source | Why |
|---|---|---|---|
| S6.11 clean host | FAITHFUL | W250: “On a clean reference host holding only the NFR-1 prerequisites”; R107: “a fresh unlicensed installation”; R152: “a clean Compose installation” | Reinstates a clean start while preserving prerequisites, no commercial additions, and both pilot gates. W74 already required a clean host. |
| S6.6 full rollback-audit check | FAITHFUL | W245: “every audit event and the last run state committed before the freeze are present”; H803: “a rollback restore loses no committed write, audit included”; H585: “losing no committed audit event” | F7 remains CLOSED on v3. V245 only sampled the last audit record; that evidence was too narrow to demonstrate the full audit promise. W243 and W245 tie the freeze and restore to the same upgrade backup and now test the full audit set, distinct from W242's disaster restore. |
| M1 distinct reviewer | FAITHFUL | W69: “a distinct reviewer of that repo approves”; H207: “A distinct authorised reviewer”; R121 | Makes the distinct actor an explicit exit criterion; W140 still denies a person S0.9 rules not distinct. W101 keeps the submitter-exclusion detail with the LLD. |
| Status HOLD scope | FAITHFUL | W3: “no CODE, TEST or OPS story may start”; W82: “a blocked CODE, TEST or OPS story may not start”; H3: “no code is written while the hold stands”; H884 | Aligns the opening with the existing AI-1 rule for executable artefacts; no new gate or exception for testing/operations. |
| W7 sources intro | FAITHFUL | W7: “If one changes, this plan is re-checked before use”; H3 and R3 (source statuses) | Still dates the status quotation and requires re-checking a changed source; no source quotation changed. |
| W13 inputs row | FAITHFUL | W13/H8: “VISION APPROVED v2; PRD-000 APPROVED v2; R2 APPROVED v2; R3 APPROVED v4; R1 APPROVED v2” | Only surrounding prose drops *here*; retains the indirect-source qualification and exact Inputs span. |
| W18 decision intro | FAITHFUL | W18: “a bare § is an HLD-000 section”; H145 and H162–816 (numbered sections under Design) | Removes redundant prose; all D1–D18 quote cells and section references are unchanged. |
| W41 gates intro | FAITHFUL | W41: “Owned as the HLD states, they are not agent stories”; H884–895 | Preserves ownership, recording and the gate/stories distinction; all 12 gate rows are unchanged. |
| W78 conventions heading | FAITHFUL | W78: “Conventions”; W80–85 and plan README 3–8 | Drops title filler; every actual convention stays unchanged. |
| W255 test levels | FAITHFUL | W255: “S0.17 decides each level's doubles or live accounts”; W109: “decides per test level”; H833–841 (faults the harness exercises) | Same owner and choice at every level; neither mandates a new live account nor drops any fault/test case. |

### Items the author left unchanged and flagged

| Item | Ruling | Basis / smallest change if requested |
|---|---|---|
| W271 M3 scenario summary omits the refused runner approval | NO ACTION | W71: “A runner credential is refused on approve”; W140/W173 enforce denial and W191 runs that full M3 exit, with S3.4 in Deps. R121, R148 and H441 are met. W271 is a summary, not the full acceptance gate. |
| W74 M6 exit summary names only the last audit event | NO ACTION | W74: “roll back with the last pre-freeze audit event present” is narrower as a summary, but W74 also requires “every P0 story (S5.17 if FR-20 is P0) is accepted” and W274 explicitly runs S6.6. The full W245 audit check is mandatory, so the operative exit is not weaker (H585, H803, R151). |
| W356 v2 F3 review-log shorthand | ADVISORY | W356: “S3.9's trail holds every decision kind” overstates W178 at M3; W209: “S3.9's query returns the decision” adds permission decisions in M4, meeting R127. Keep the historic row and append a later log line (optional): `- Clarification to the DRAFT v2 F3 disposition: S3.9 covers task, run, policy, approval and PR decisions; S4.11 adds permission decisions to the same query.` Add a blank separator and final LF: +158 log bytes, +0 body bytes, equal body trim 0. No change to F3 closure. |

### Removed-words sweep, v1 to v3

Word sweep: joined 125 story Acceptance cells and all 7 milestone Exit test cells by ID; for each, subtracted case-folded Unicode word multisets (internal hyphens/apostrophes/dots/slashes retained) rather than testing length or set membership alone. **132 compared; 46 textually changed; 17 with removals (15 stories, 2 exits); 67 removed occurrences: 12 moved, 55 reworded, 0 LOST**. The 115 cells not listed have an empty removal multiset (29 changed with no removals, 86 unchanged). Token differences are leads, not conclusions; each changed clause was read with its source. Reworded includes source-correcting replacements that deliberately do not preserve a weaker or unfixed v1 rule. Repeated tokens below are counted separately.

| Cell | Exact removed word occurrences (case-folded) | Source and classification |
|---|---|---|
| M1 P69→W69 | `signed-in; signed-in; second` | **Moved 2** sign-ins to W83/W96; **reworded 1** second person as distinct reviewer. H207, H737, R121. |
| M6 P74→W74 | `up; restore` | **Reworded 2** as upgrade from its own backup and rollback; the full restore contract remains W243/W245. H585/H803, R151. Summary's audit sampling is resolved above. |
| S1.5 P120→W121 | `one; from; image; nothing; else; is; needed` | **Reworded/source-corrected 7**: no required extra cluster, not no prerequisites or Postgres forced into one image; same-image extra runner remains W240. H795, R135/R144. Doubt about image wording resolved by install LLD W105. |
| S1.10 P125→W126 | `or` | **Reworded 1**: deny unless policy affirmatively allows both agent and tier; W101/W203 confirm ineligible/unknown tier is denied, not substituted. H391/H662, R114/R125. No changed Boolean rule. |
| S1.19 P134→W135 | `signed-in` | **Reworded 1** as a repo member, which W83 defines as signed-in. H737/H739, R106/R149. |
| S1.24 P139→W140 | `signed-in; user's; is` | **Reworded/source-corrected 3**: reviewer's approval includes authenticated repo role; non-reviewer, outsider, non-distinct actor and runner denied. W83, H207, R120–121/R130. |
| S1.25 P140→W141 | `an; without` | **Reworded 2**: with no approval or a SHA change no PR exists; outbox still deduplicates and uses current SHA. H208/H550, R120–122/R126. |
| S2.2 P148→W149 | `a; a; second; claim; on; claimed; run; fails` | **Moved 8**: second-claim refusal W131; stale events/commits W134/W137, with terminal status retained in W149. H441/H835, R118. |
| S2.12 P158→W159 | `the; unmatched; records; it` | **Reworded/source-corrected 4**: recorded disposal of only confirmed owned orphans, not every mismatch. H350/H841, R118. |
| S2.14 P160→W161 | `an; authorised` | **Reworded 2** as a user S0.4 authorises; no anonymous read. H441/H550/H737, R151. |
| S2.15 P161→W162 | `that; leaves; by; or; is` | **Reworded/source-corrected 5**: separately refuse symlink and traversal even inside the root; the outside cases still fail. H356, R113. |
| S4.11 P206→W209 | `audited; denied; end; as` | **Reworded/source-corrected 4**: atomic audit with decision/answer, tool not granted on either failure, confirmed-stop outcomes and named unconfirmed stop; permission leaves change gate pending. H157/H203–204/H677, R117/R126–127. |
| S4.13 P208→W211 | `both; agents; produce; event; streams; diffs; executors` | **Reworded 7**: each agent on each executor, ordered events, Candidate and API-read diff, with vendor local CLI still present. R108/R110, H491. |
| S5.16 P230→W233 | `exists` | **Reworded/source-corrected 1**: no alpha build if the exact pre-approval condition is unmet; maintain the LLD seam only. R124, H710/H888. |
| S6.4 P240→W243 | `a; refuses; refuses; to; backup; from` | **Reworded 6**: no upgrade without its own backup, written after freeze starts; refusal through acceptance or rollback. H803, R151. |
| S6.5 P241→W244 | `a; on; protocol; version` | **Reworded/source-corrected 4**: unmodified previous release runner replaces weaker protocol-number proxy; old-run reads stay. H803, R151. |
| S6.6 P242→W245 | `back; up; it; restore; no; is; lost` | **Moved 2** backup-action words to W243; **reworded 5** for same-backup rollback and *every* pre-freeze audit event. H585/H803, R151. Doubt about v2's last-event-only check resolved by W245. |

Cross-version semantic spot checks: W250 restores `clean`, which had no v1→v3 removal; W251 restores `representative` and exactly matches P248 acceptance. W69 and W245 demonstrate why a raw multiset alone is insufficient: their v2 and v3 removal lists are identical, but v3 restores the meaning of a distinct actor and the full audit set. No v1 acceptance or milestone condition remains LOST; dependency defects, if any, are classified separately under F9.

### Check tables (v3)

These are static document checks, not evidence of a build, test execution, gate closure, or an experiment result. The subject map was assigned from the acceptance promises and the LLDs' scope, then checked by transitive reachability through Deps—not inferred from whichever DOC happened to be reachable.

| Check | Script output on v3 | Ruling |
|---|---|---|
| Dependency order and counts | 125: 20 DOC, 86 CODE, 14 TEST, 5 OPS. M0 17 DOC; M1 22 CODE / 1 TEST / 3 OPS; M2 15 CODE / 2 TEST; M3 19 CODE / 3 TEST; M4 11 CODE / 3 TEST; M5 14 CODE / 3 TEST; M6 3 DOC / 5 CODE / 2 TEST / 2 OPS. Unknown story/gate, later milestone, later row in same milestone and cycle lists: all `[]`. | The DAG is structurally valid; structural validity does not establish useful prerequisites. |
| Specifying-document coverage | 108 post-M0 rows, 250 reviewed story→M0 DOC pairs, 248 reachable; 106/108 rows complete (84/86 CODE, 14/14 TEST, 5/5 OPS, 3/3 DOC). Missing `[(S3.3, S0.11), (S5.2, S0.11)]`. CODE without any DOC `[]`; 25/86 CODE have a direct M0 DOC; explicit acceptance story references absent in closure `[]`. | F9 PARTLY. Audit scoping at W172 and the admission transaction at W219 are different surfaces, but the same missing-prerequisite cause. S3.21 works without the product CLI; S4.13 means a vendor CLI, so neither needs S0.5 for those clauses. |
| Earlier executable probes | S1.26 reaches S1.17/S1.24/S0.17/S0.4, not S3.2/S3.11; S2.17 reaches neither S2.7 nor S2.9; S3.22 reaches S3.4/S3.9/S3.17/S3.20; S4.13 reaches S4.12/S1.23; S4.14 reaches S4.8/S3.17 but not S3.18; S6.11 reaches S2.8/S3.19. | These earlier probes pass as scoped; the newer failed probes are listed below. W270 separately runs S2.7/S2.9. S4.14 need not prove restart. A later milestone running all earlier suites does not supply a missing prerequisite to a story's own clean review. |
| Coverage and traceability | 44 source IDs: 39 unconditional P0, 4 P1 as written (FR-20 conditional), 1 withdrawn. P0 without any story `[]`; unknown story requirement IDs `[]`; matrix-only mappings `[]`; ID/priority mismatches `[]`. W282–325 and the recomputed literal differences are unchanged from v2. | The full v2 difference table still applies: 40 omitted M0 ID occurrences are specification, not missing runtime coverage. The only other literal difference is NFR-1→S6.11, which consumes prerequisites but does not do the benchmark. NFR-6 is mapped, but that mapping alone does not prove the CLI/audit test can run; see F9. NFR-2 sample fidelity is restored. |
| HOLD and source gate table | 105/105 executable stories name AI-1; all 12 owner/subject/Blocks triples at W45–56 match H884–895 (36/36 fields). Effective S4.14: AI-1/2/4/5/11; S6.11: AI-1/2/3/4/5/11/12; S6.12: AI-1/2/3/4/5/6/11/12. | W3/W82/W333 do not let an executable story start. W74 still requires applicable gates to close; AI-6 owner measurements and AI-3/AI-12 pilot decisions are not the reviewer's decisions. No HOLD lifted. |
| Hygiene | 70,096 bytes, 389 lines, 59,959 bytes before the log (41 bytes free); HTML comment delimiters `[]`. Both prescribed scans: exit 1 with empty stdout. All 125 story IDs equal v2 in set and order; changed story titles `[]`; no missing `tests pass` on CODE/TEST. | Required headings and source spellings preserved. The 15 canonical state names and the `trusted-local` tier token retain their source spellings; the milestone names/counts agree with the stories. No invented concrete choice in the revised acceptance cells. |

#### Remaining F9 prerequisites and smallest repairs

The two v3 CLI LLD edges are faithful. The additional checks below separate a real missing artifact or implementation from a stronger but unnecessary ordering preference. All repairs are recommendations, not changes made to W.

| Where | Missing prerequisite and source | Exact repair |
|---|---|---|
| S2.16 W163 | W163 requires “ordered events and independent outcomes visible to a second user”. Reaches the worktree via S2.15; reaches neither the adapter S1.17 nor the user-facing read S1.19. R106 and R113 require distinct, observable runs, not only isolated directories. Test doubles can substitute the vendor or host, not the product's run/observation path. | Deps `S1.17, S1.19, S2.15`. |
| S3.3 W172 / S3.9 W178 | S3.3 reaches S0.5 but not S1.20, S0.11 or S3.9. S3.9 reaches S0.11 but not S1.25, even though its completed-run trail includes “every task, run, policy, approval and PR decision made for it”. H737/H739 and R149 require a scoped, real read; R127 calls for a completed trace. Do not add a back-edge from S3.3 to S3.9. | W172 replace `its tasks, runs or audit records` with `its tasks or runs`; set Deps to `S1.20, S3.2` (still reaches S0.5). W178 Traces `FR-23, NFR-6; §6.3, §8`; replace `An authorised operator retrieves` with `By API and CLI an authorised operator retrieves`; replace `made for it; tests pass` with `made for it; a repo nonmember cannot read its audit by API or CLI; tests pass`; set Deps to `S1.25, S3.3, S3.8`. W83 replace `S3.3 extends it` with `S3.3 and S3.9 extend it`. W321 Delivered by `S1.19, S3.3, S3.9`; Verified by `S3.3, S3.9`. Both read paths must work for the authorised operator; a missing API operation or CLI command cannot count as a denial. |
| S3.11 W180 / S3.12 W181 | W180 requires “Required checks run at the candidate SHA”; its closure lacks S1.22, which records the candidate SHA. W181 requires the named conditions to “each block PR creation”; its closure lacks S1.25, the product's PR creation path. H206/H208 and R120 require those outcomes on the candidate/PR path. An absent PR effect cannot demonstrate fail-closed PR gating. | W180 Deps `S1.22, S2.11, S3.5`; W181 Deps `S1.25, S3.7, S3.11`. |
| S5.2 W219 | W219 requires reservation “in the admission transaction” but reaches neither S1.11, the admission transaction, nor S0.11, the same-transaction audit spec. H199: “reserves budget and writes run, audit event and queue entry in one transaction”; H550/H687 fix durability and reservation scope. | Deps `S1.11, S3.5`, carrying S0.11 transitively. |
| S5.15 W232 | W232 asserts “A fresh install watched at its network boundary”; reaches the install LLD but not S1.5, the runnable Compose install path. R136/R148 and W273 make this a packaged-stack proof, not a unit assertion against a heartbeat stub. | Deps `S1.5, S5.14`. |
| S6.1 W240 | W240 requires a runner “from the same image on a second host” that “executes a queued run”. Reaches S1.15 (claim), not S1.5 (reference deployment) or S1.17 (agent execution). H795 and R116/R135 require admission and a working remote runner, not registration alone. | Deps `S1.5, S1.17`, which still reach S0.13 and S1.15. The existing stories still own the initial deployment and execution path. |

**Byte fit:** these exact F9 edits add 134 UTF-8 bytes. Equal safe trims: W7 replace the whole line with `Statuses read 2026-11-27. Recheck the plan before use if a source changes.` (−29); W13 replace `not re-read, reached only through HLD and PRD citations` with `not re-read; HLD and PRD citations only` (−16); W64 replace `**Estimates.** ESTIMATES, LOW confidence (nothing is built; the stack is undecided, S0.1): about` with `**Estimates (LOW: unbuilt, stack open; S0.1).** About` (−43); W276 replace `The lead commits.` with `Lead commits.` (−4); W329 replace `Plan-level only. HLD-000's product risks are not restated.` with `Plan risks only.` (−42). These retain the date, source span and recheck rule, estimate basis/slack, commit owner and risk scope. The exact REVISE status alone saves 27 bytes, giving 59,932 bytes; the repairs plus equal trims and status also give 59,932 bytes (68 free). The simulated graph still has 125 rows with only earlier predecessors and all listed repaired probes reachable. No plan edits were made.

**New numbered findings:** none. The verified blockers are uncovered instances of F9, not new causes. The F3 shorthand is an optional Review log clarification, not a numbered finding or a change to F3 closure.

**Quotation audit:** 54 source spans checked byte-for-byte at their cited lines (46 prose quotations and eight quoted original edit spans; one prose quotation checked against both sources, 55 line checks). Suggested edits/status wording are proposals, not source quotations.

### Learnings / mistakes

- My first removed-word parser took the M0 Verification summary as a milestone exit. The duplicate-key assertion caught it; scope the parser to the milestone table before counting.
- My initial activity reader treated the JSON object as a list. Reading its structure first fixed it; a parser error does not establish that no one is active.
- I accepted v2's last-audit-event check too readily. Comparing it with H585/H803 and the restored v3 criterion exposed the narrower proof; compare the required population, not one example.
- The first dependency map missed promised audit-read scoping, and the first CLI probe only checked the LLD edge. Read each named surface literally, then verify both its approved specification and the actual read/write path the test must exercise.
- I initially counted 39 omitted M0 references; flattening the per-requirement ID differences returned 40. Count omitted pairs, not rows or distinct stories.

## Re-check of DRAFT v4 (2026-11-29)

### Verdict on v4

**REVISE (HIGH confidence: source and dependency checks).** F9 remains PARTLY and BLOCKING: although the revised plan reaches the specifying documents, ten rows still cannot demonstrate all their required behaviour with their current story prerequisites. The other 18 findings remain closed; no new numbered finding. The verdict follows from F9 alone, not from the redundant edges or the merge wording clarification. The proposed APPROVED line is not accurate because it says all findings are closed. This is a document ruling only and does not lift the execution HOLD. **Exact recommended status line:** `> Status: DRAFT v4 — REVISE (re-check 2026-11-29: F9 PARTLY; see PLAN-000-platform-alpha.review.md). Not approved for execution. HOLD inherited from HLD-000: the seven R3 §G experiments are UNRUN; no CODE, TEST or OPS story may start until the maintainer lifts that hold.`

### F9

**PARTLY [BLOCKING], HIGH confidence:** the earlier named missing paths now work, but ten acceptance/verification rows still lack a prerequisite or assign a clause ahead of its implementing path. X = v4, W = the frozen v3, H = HLD-000, R = PRD-000. I read X117–251 and the attached exit and Verification assignments, set the required M0 spec and product-path pairs independently, and then compared those with the author's 108-row table and Deps closure. At story/contract level an input, approved fixture, or vendor double may set up the case; it may not stand in for the product behaviour under test. At level 5 the documented Compose package is part of the test, even when the Acceptance cell only names the scenario.

**108 rows audited; 95 rows agreed; 10 rows with a gap; 3 added edges ruled unnecessary.** A row agrees if I endorse both its closure and its added-edge decisions; the three redundant-edge rows are excluded from agreement, not counted as gaps. The independent pair checks and per-milestone reconciliation are below. The number of findings is unchanged: these ten are instances of F9, not new findings. No new numbered findings.

| Story | Missing prerequisite and why | Exact replacement Deps cell |
|---|---|---|
| S1.7 X123 | X123 promises “a task for an unregistered repo is refused”; the actual task operation first exists at X124, which already depends on S1.7. A missing task operation is not a valid refusal. Move only that clause to S1.8 (R105, H198); do not back-edge. | No Deps change. At X123 delete ` a task for an unregistered repo is refused;`; at X124 replace `; tests pass` with `; a task for an unregistered repo is refused; tests pass` (−44/+44, net 0 bytes). |
| S2.16 X163 | “independent outcomes visible to a second user” (X163; R106/R113) needs an actual outcome producer. X133 can start both agents and X135 can read progress, but neither can publish a completed edit as Candidate. X138 supplies a real outcome and the recorded candidate identity; the fixture can check each checkout without driving the diff CLI or opening a PR. X138 keeps X133 reachable. | `S1.19, S1.22, S2.15` |
| S2.17 X164 | “a visible task” and safe resume/NeedsReconciliation and Queued are observations of the recovered system, not just rows in a test database (R116/R118/R146). X124 supplies the durable task, X135 supplies a real observer for the run, and X261/X270 assign this fault scenario to the Compose stack. Use the real task/recovery API and the same durable task ID, not a made-up CLI task read. No S2.7/S2.9 edge: X270 explicitly runs those separately. | `S1.5, S1.19, S2.6, S2.12` |
| S3.7 X176 | “no run starts and no gate passes” (X176) needs a real positive gate path to fault. X140 reaches Review and records approval, not the gate decision that commits PR work at X141. An absent gate path trivially cannot pass. Test pre-PR here; merge eligibility is tested in X185 and the M3 exit (R120/R126, H208/H649). | `S1.25, S3.5` |
| S3.22 X191 | X191 is the M3 exit proof (X71/X271). It exercises the real Git-host boundary with branch protection and the Compose deployment specified at level 5 (X261); X121 is missing. This is not a demand for a Compose edge on the separate S3.20 or S3.21 story suites. | `S1.5, S3.4, S3.9, S3.17, S3.20` |
| S4.6 X204 | If enabled, it actually runs the selected default on “the hardened container tier” (X204; R115/R147). X199 creates the volume; the promised hardening is first implemented at X200, which the current default row does not reach. Keep both pilot gates. | `S4.2, S4.5` |
| S5.9 X226 | X226 tests the registration boundary end to end, including the running server process. X273 requires the extension scenario on M4's stack, and X261 requires black-box Compose at this level. Registry contract tests alone cannot supply that evidence (R133; H156). No dependency on other M5 feature suites. | `S1.5, S5.8` |
| S5.12 X229 | The team reports “gate outcomes” (X229, H843) with both product phases present (H209/H649). X141 supplies the pre-PR decision; X185 is the missing second producer, including fail-closed merge eligibility. Instrument/verify actual decisions rather than counting PRs or fabricating a second gate's outcomes. X185 reaches X141. | `S0.15, S2.4, S3.16, S4.1` |
| S5.17 X234 | Conditional only. Evidence that both hosts keep the same gate rules (R124, via R107/R120) needs the real candidate-SHA change and stale-read path at X186 on both hosts; X233/X185 stop at the host contract and merge eligibility. No requirement to add a product CLI to this API-capable scenario or run each host on both tiers. | `S1.5, S3.17, S5.16` |
| S6.6 X245 | This is the upgrade/rollback leg of the same installed-instance scenario at X74/X261/X274; a populated database fixture alone is not a substitute for upgrading the documented stack (R151, H803). The clean-install release leg S6.11 already reaches X121, but is not a prerequisite of this earlier drill. | `S1.5, S6.5` |

**Unnecessary on the v4 graph:** drop direct S3.11→S1.22 (X180, supplied through S3.5→S3.2→S1.24→S1.23); S5.2→S1.11 (X219, via S3.5/S3.2 and the candidate path through S1.15); S5.4→S1.20 (X221, via S5.3→S4.9). Exact replacement cells respectively: `S2.11, S3.5`; `S3.5`; `S5.3`. All three behaviours are prerequisites; these three *direct edges* are not. These removals leave reachability and all effective gates unchanged. No new edge that uniquely supplies a prerequisite is ordered solely for convenience.

**Rejected leads:** I would not reinstate any of the 20 rejected keyword leads (the author classifies the 36 leads as 11 accepted, 5 supplied transitively and 20 rejected; a hit need not mean a distinct or a necessary direct edge). From the further five candidate bullets I disagree with rejecting S2.17→S1.5 and S3.22→S1.5: the actual Verification promises require them. S1.6 exercises the specified real TLS boundary without needing the whole Compose stack, S2.14 can use log bytes without driving an agent, a nonexistent merge operation has no implementing prerequisite, and an extra CLI task read is not mandated. S3.9's conditional CLI audit read and the rejected S3.5 edge are ruled on below.

### Points to rule on

| Point | Ruling | Source and reason |
|---|---|---|
| S3.9 interfaces | **FAITHFUL** | X178: “any CLI audit read S0.5 specifies gives the same results”; X97: “decides: command surface beyond FR-28's list”. FR-23 gives no interface (R127), FR-28 does not require a CLI audit command (R132), and NFR-6 scopes both access surfaces (R149: “through API/CLI”). H737/H739 put the authoritative scope in the API, including audit. Verify a real authorised read and a nonmember refusal on the API and both cases on any CLI audit surface the LLD defines. No CLI command is required solely to demonstrate its own absence. |
| S3.3 task/run read split | **FAITHFUL** | X172: “cannot read its tasks or runs by API, or its runs by CLI”. X124/X135/X136 supply those paths; X125 returns a task on create, not a general CLI task read. R105 governs that create response; R132/R149 do not require a separate CLI task read. Any later CLI operation reading repo data still falls under the API/token scoping rule (H737/H739). |
| S3.2→S3.5 policy authority | **FAITHFUL** | R130: “an unauthorised user cannot change policy or approve; an admin can change policy”; X174: “which a user without that role or a runner credential cannot”; X307 records both proof rows. S3.2 must still drive real approval for both roles (X140/X171); S3.5 drives a real policy change. |
| S3.4→S3.5 admin denial | **FAITHFUL** | R148: “a runner credential is denied on admin, approve and merge API calls”; H441: “the runner credential can call only these operations”. Policy change positively works for an admin and fails for the runner (X174). That is sufficient as the live admin representative **only with** X173's allowlist covering every runner call and X171's role table applying to the other operations. One denial without the shared boundary is not sufficient. |
| S3.4 merge wording | **NOT** as an operation-level authorisation test | X173: “denied on approve and merge calls” cannot be proved by an absent route as if a live merge permission were tested. H152: “No runner or agent identity can approve, merge or write gate decisions”; H210: “baton never merges”; H720: “Runners hold only read-only, per-run clone credentials.” For R121/R148 test runner refusal on real approve against the authorised human control at X140; verify no team-API merge operation for any identity at X185 and no runner write/merge authority at the host (X129/X138). The plan already has the separate no-operation assertion; make the story wording match it, do not add a merge endpoint or a future edge. Exact X173 clarification below; no new finding. |
| Inherited gates | **FAITHFUL** | X82 binds actual predecessors; X419 names the affected paths. H887: “§4 first agent pair (PRD option set 2)”; H888: “approval of §7.1 Option 1 or 2 and FR-20 priority (PRD option set 3)”. They are the upstream decisions, not independent approvals imposed on each affected feature. New AI-4 propagation follows the scoped key, concurrent runs, the real candidate/approve path, the completed-run audit and its consumers, or executing the chosen adapter on a second host. The five new AI-5 inheritances need the real approval path directly or through S3.2; S3.3 separately needs the real CLI run path. Each uses a needed prerequisite at the granularity of the existing stories; no new direct gate. See the exact effective sets below. |
| Trim X7 status intro | **FAITHFUL** | X7 retains the reading date and recheck-before-use trigger; source statuses at H3/R3 and quotes at X11–13 remain. |
| Trim X13 input provenance | **FAITHFUL** | X13/H8: “VISION APPROVED v2; PRD-000 APPROVED v2; R2 APPROVED v2; R3 APPROVED v4; R1 APPROVED v2”. Indirect attribution and the exact quotation survive. |
| Trim X18 decisions intro | **FAITHFUL** | The HLD interpretation and references at X18–37 are unchanged; H145 locates the Design sections. |
| Trim X60 milestone intro | **FAITHFUL** | X60 keeps P0, the first code milestone and the one-tier/adapter/host boundary (H198–211; R107). |
| Trim X62 component HLD sentence | **FAITHFUL** | X62 still frames the scoped LLD work; H106–121 identifies which deferred components have their own HLDs. The FR-20 condition is unchanged (R124). |
| Trim X64 estimates | **FAITHFUL** | X64 and R61: “Release follows approved HLD/LLD/plan and R3 §G validation”. Confidence, arithmetic, exclusions and AI-1 start boundary survive. |
| Trim X82 Blocked convention (also addendum 4) | **FAITHFUL** | Deletes W82's “which write executable artefacts”, not X82's “AI-1 also binds TEST and OPS.” X3/X45/X333 still explicitly bar starting those stories under the HOLD; H3/H884. |
| Trim X113 M1 note | **FAITHFUL** | Removes W113's “M1 defers breadth, not invariants.” The actual first-PR conditions remain in X69/X113/X140–142 and H152–157/H207–208. |
| Trim X259 database test | **FAITHFUL** | Removes W259's “, not a substitute”; X259 still requires “a real Postgres” for all three cases. X255/X257/X260–262 still require the other levels; H677 prescribes the audit privilege test and H795 the Postgres deployment. |
| Trim X276 story review | **FAITHFUL** | X276: “Lead commits.” Independent review, clean checkout, whole-suite rerun, DOC check and findings survive (BRIEF 73–76). |
| Trim X329 Risks intro | **FAITHFUL** | X329: “Plan risks only.” No risk row, trigger, owner, or response changed (X333–341); it does not drop the product risks in HLD. |
| Addendum 1: indirect CLI spec | **FAITHFUL** | X85: “directly or through an earlier story”; X97/X125/X136 specify and implement the CLI path. X203/X207 need S1.20 and reach S0.5; X221 also reaches both via S5.3→S4.9, so no direct S0.5 restoration, and the extra direct S1.20 can go on S5.4. S4.9 retains its CLI-spec closure. |
| Addendum 2: S3.9 policy version | **FAITHFUL** | No S3.5 edge. X126 already says “the decision records the policy version hash”; X178 returns that field for actual decisions for a run (R127, H677). It need not perform a separate admin policy-change operation to test that read. |
| Addendum 3: level 5 | **NOT** fully reflected in Deps | X261: “black-box scenarios against the Compose stack”; X270/X271/X273 make S2.17/S3.22/S5.9 the applicable scenario legs. Add X121 to those and to the installed-instance upgrade drill S6.6 (X74/X274). S4.13 only proves the adapter/executor matrix; S4.14 runs the M4 Compose milestone scenario. No edge for the matrix or every stress/fault/contract test. |
| Addendum 5: Risk 4 | **FAITHFUL** as an early-warning risk | X336: “M1 cannot exit”; keep S3.2→S1.24 because the later policy must still refuse and accept calls to a real approval operation after moving past the M1 fixture, not merely cite the earlier fixture test. H887 blocks the first pair; X82 carries that to dependent rows and X419 explains the propagation. No added clause needed to make the actual gate enforceable. |
| Addendum 6: Review log date | **FAITHFUL** | X349 dates the final check of v3, not authorship of v4; X3 dates the v4 revision. No historical change. X422's additive F3 clarification matches X178/X209; F3 stays closed. |

### Removed-words sweep, v3 to v4

Joined all 125 story Acceptance cells and seven Exit test cells by ID; subtracted case-folded Unicode word multisets (internal hyphens/apostrophes/dots/slashes count within a token). **132 cells; 5 changed, 3 with removals; 18 removed occurrences: 17 moved, 1 reworded, 0 LOST.** S3.5 and S3.9 gain text with no removal; all other Acceptance/Exit cells are identical. This comparison is of the texts on disk, not of suggested repairs.

| Cell | Removed word occurrences | Classification |
|---|---|---|
| S3.2 W171→X171 | `without; the; org; org; admin; admin; role; cannot; change; change; policy; policy; one; an; can` | **Moved 14** to X174: policy-change success and refusal (R130; H662/H737). **Reworded 1:** `one` is the non-reviewer now named directly as a user at X171. |
| S3.3 W172→X172 | `audit; records` | **Moved 2** to X178: actual API audit read/refusal plus equivalent scoping on any CLI audit read; the task/run read split remains (R127/R132/R149, H737/H739). |
| S3.4 W173→X173 | `admin` | **Moved 1** to the tested policy-change operation at X174; the universal runner operation allowlist stays X173 (R148, H441/H737). The merge wording was not a removal. |

### Check tables (v4)

Static document checks only; no implementation, tests against a product or R3 §G experiments were run.

| Check | Script output and ruling |
|---|---|
| Structure and counts | 125 distinct IDs/rows unchanged in title and order; 20 DOC, 86 CODE, 14 TEST, 5 OPS. M0: 17 DOC; M1: 22 CODE/1 TEST/3 OPS; M2: 15 CODE/2 TEST; M3: 19 CODE/3 TEST; M4: 11 CODE/3 TEST; M5: 14 CODE/3 TEST; M6: 3 DOC/5 CODE/2 TEST/2 OPS. Unknown or non-earlier Deps `[]`; cycles excluded by earlier-row ordering; unknown gates and undefined body story IDs `[]`; CODE/TEST without `tests pass` `[]`. |
| F9 pair checks | 108 rows: 593 nominated pairs, 358 M0 specifying pairs all reached and 235 product-path pairs of which 224 reached. Ten gap rows, eleven unavailable pairs (two in S2.17; one is the later implementing row S1.8 for the S1.7 clause). Missing paths are exactly those shown under F9; all become reachable in simulation after the dependency edits and moving the S1.7 clause. No DOC path missing where a surface already has a specified contract; the remaining defects are on the executable/evidence side. |
| Row reconciliation | Per milestone: audited / agreed / gap / rows with unnecessary new edge: M1 `26/25/1/0`; M2 `17/15/2/0`; M3 `22/19/2/1`; M4 `14/13/1/0`; M5 `17/12/3/2`; M6 `12/11/1/0`. The M0 DOCs were read to assign surfaces, not counted as post-M0 rows. |
| Change accounting | 23 changed story rows, 21 Deps cells, 5 Acceptance cells, 2 Traces cells, 0 Blocked cells. Counting ordered story→predecessor pairs rather than changed cells: 24 additions/replacements (10 on the eight review-repair rows and 14 on the 13 sweep rows), six removals (four direct S0.5 edges including S3.3, and two former S6.1 edges), net +18. All six displaced targets remain reachable. All v3 Review log lines are preserved in order; milestone rows and Verification scenario rows are unchanged. |
| PRD coverage vs. matrix | 44 source IDs: 39 unconditional P0, 4 P1 as written including conditional FR-20, 1 withdrawn. Missing P0, unknown story requirement IDs, matrix-only pairs and ID/priority mismatches: all `[]`. Diffing the literal title/Traces/Acceptance references against X282–325 gives 40 omitted M0 specification pairs and one other mention, NFR-1→S6.11 (only consumes the prerequisites). The X307/X320/X321 additions match X174/X178; mapping is not proof that a mapped scenario can execute. |
| Direct HOLD and gates | 105/105 CODE/TEST/OPS name AI-1 at the row; 12/12 HLD owner/subject/Blocks triples (36/36 fields, X45–56 vs. H884–895) match exactly. H3/X3/X82/X333 keep execution on HOLD. Only the maintainer records the seven results and lifts it. |
| Inherited gate delta from v3 | 23 changed stories, no losses. New AI-4: S2.3, S2.16, S3.2–S3.7, S3.9, S5.1, S5.2, S5.10, S5.11, S5.14, S5.15, S6.1–S6.6, S6.8, S6.10. Also new AI-5: S3.2, S3.3, S3.4, S5.14, S5.15. Effective fixture S4.14 AI-1/2/4/5/11; pilot S6.11 AI-1/2/3/4/5/11/12; release S6.12 AI-1/2/3/4/5/6/11/12. No new AI-3/AI-12 on fixtures; no loss of either on pilot evidence. |
| Format and hygiene | 422 lines, 77,898 bytes. UTF-8 body 59,974 bytes; with proposed 314-byte APPROVE line, 59,987 (13 free; wording not approved); with recommended 274-byte REVISE line, 59,947 (53 free), before or after equal trims. Required headings present; milestone names/counts, state decision list (15 canonical names), and `trusted-local` spelling retained. HTML delimiter scan and the two exact supplied scans each exit 1 with no stdout. The five changed Acceptance cells do not introduce implementation technology choices or decide an LLD option. |

**Exact repairs and equal trims (UTF-8):** the F9 replacements above cost S1.7/S1.8 net 0, S2.16 0, S2.17 +13, S3.7 +7, S3.22 +6, S4.6 +6, S5.9 +6, S5.12 0, S5.17 +7, S6.6 +6 (total +51). X173 replace `and is denied on approve and merge calls` with `and is denied on approve; the API has no merge operation` (+16, source-aligned point clarification). Equal trims for the combined +67: the three redundant Deps removals save 7 each (−21); the five edits below save the other 46. They change no acceptance criterion, gate, condition, owner or required source quotation.

| Line | Replace exact text | With | Delta |
|---|---|---|---:|
| X7 | `Statuses read 2026-11-27. Recheck the plan before use if a source changes.` | `Statuses read 2026-11-27; recheck before use if a source changes.` | −9 |
| X18 | `In HLD-000's words; the bracket is the HLD section.` | `Verbatim; brackets cite HLD sections.` | −14 |
| X60 | `the thinnest slice of the §1 workflow` | `the thinnest §1 workflow slice` | −7 |
| X64 | `per working day` | `per workday` | −4 |
| X276 | `A model other than the author` | `A different model` | −12 |

The exact changes, including both wording moves and the recommended status, were simulated in memory: 125 IDs in order, no structural errors, all nominated prereqs satisfied after the clause move, no effective gate changes versus v4, and 59,947 body bytes. Plan and sources were not edited.

**Quotation audit:** 77 exact source spans checked against file bytes: 33 prose quotations (36 cited-line checks), eight original edit spans and 36 HLD gate fields. Proposed replacements are not source quotations.

### Learnings / mistakes

- I initially scoped the prerequisite audit to Acceptance cells and exits. Following the per-milestone proof assignments exposed Compose dependencies that those cells do not repeat. Read the operating test level and the row together.
- The first seed of dependency findings omitted a task denial assigned before its API operation and the packaged upgrade leg. Rechecking negative cases and the complete verification assignment caught both; an absent operation and a successful later install suite are not substitutes for the actual proof.
- A literal-ID check on `Traces` alone missed NFR-1's mention in S6.11's Acceptance. Comparing the same fields as the prior review recovered the single intentional non-M0 omission.
- The first history search returned a clipped brief and two read commands auto-promoted. I recovered the exact tail and scans from the local transcript export and did not poll or start a delegated/background workflow.

## Re-check of DRAFT v5 (2026-11-29)

### Verdict on v5

**REVISE (HIGH confidence: the assigned reviewer run and its dependency can be checked directly).** Eighteen of F1–F19 remain CLOSED, F9 is PARTLY [BLOCKING], none is NOT CLOSED, and there is no new numbered finding. The verdict follows solely from the missing Compose prerequisite for S4.8 (Y206/Y261/Y272), not from the optional Y18 clarity edit. The proposed APPROVED status is premature; applying the exact S4.8 repair below would remove the last plan-quality blocker. This ruling does not authorize execution or lift the HOLD (H3/H884; Y3/Y45/Y82/Y333). **Exact recommended status line:** `> Status: DRAFT v5 — REVISE (re-check 2026-11-29: F9 PARTLY; see PLAN-000-platform-alpha.review.md). Not approved for execution. HOLD inherited from HLD-000: the seven R3 §G experiments are UNRUN; no CODE, TEST or OPS story may start until the maintainer lifts that hold.`

### F9

**PARTLY [BLOCKING]. 16 distinct rows re-ruled: 15 agreed, 1 gap, 0 unnecessary additions.** This covers the 13 v4 rulings (including S1.7's clause move), the receiving S1.8, S5.13 whose closure grew, and S4.8. The S2.16 candidate overlaps a repair row and is counted once. The other 92 post-M0 rows carry forward the prior dependency audit: their closures did not change and their acceptance is unchanged except for the separately ruled S3.4 clarification, which needs no new path. No row lost a closure member. The scope includes each promised surface's own specifying M0 doc and each implemented path the acceptance or assigned milestone scenario actually drives. Indirect reach is sufficient; being listed as supporting proof alone does not necessarily assign a story test to the Compose deployment.

| Row | Ruling, and why the resulting prerequisites fit |
|---|---|
| S1.7 (Y123) | **Agreed.** Registers through the real host/API boundary with access rules specified by S0.4/S0.10 (Y96/Y102); no longer claims to test a task operation not yet implemented. |
| S1.8 (Y124) | **Agreed.** The moved refusal now drives this story's own task endpoint, with registration, auth and state via S1.7/S1.6/S1.4 and S0.3/S0.4 (Y95–96/Y120/Y122–124; R105/H198). No dependency on the later CLI wrapper. |
| S2.16 (Y163) | **Agreed.** The outcome/read proof reaches S1.22 and S1.19 (Y138/Y135); the adapter, run-owned checkout and uploaded edit stay reachable (Y132–133/Y137). Give the second authorised user genuinely separate, observable results on controlled inputs (R106/R113), not synthetic results in place of the repo/run path. Compose candidate ruled below. |
| S2.17 (Y164) | **Agreed.** S1.5 supplies the stack; S1.19 and S1.8 supply recovered run and durable task reads/visibility, and S2.6/S2.12 supply recovery and cleanup (Y121/Y124/Y135/Y153/Y159; R116/R118/R146). Y270 invokes S2.7/S2.9 independently, not as embedded dependencies of the fault suite. |
| S3.7 (Y176) | **Agreed.** Actual pre-PR gate/PR transition from S1.25 and policy evaluator from S3.5 are now reachable; do not use the absence of a positive gate path to pass the negative case (Y141/Y174; H208/R120). The later merge-eligibility path is not required here. |
| S3.11 (Y180) | **Agreed.** Direct S1.22 redundant through S3.5→S3.2→S1.24→S1.23→S1.22; the new-executor and policy paths remain (Y139–140/Y158/Y171/Y174). |
| S3.22 (Y191) | **Agreed.** S1.5 now supplies Compose for the explicitly assigned branch-protected M3 exit test (Y121/Y261/Y271); the approval denial, audit query, staleness and forced-write-failure paths remain. |
| S4.6 (Y204) | **Agreed.** S4.2 supplies actual hardening rather than merely a separate volume; policy/tier selection is S4.5 and AI-3/AI-12 still gate the conditional default (Y47/Y56/Y199–204; R115/R147). |
| S5.2 (Y219) | **Agreed.** Direct S1.11 redundant through S3.5→S3.2→S1.24 and the candidate/claim chain; the real admission transaction and its audit LLD still bind (Y127/Y131/Y137–140/Y171/Y174). |
| S5.4 (Y221) | **Agreed.** Direct S1.20 redundant through S5.3→S4.9; both the implemented run display and its CLI LLD remain in closure (Y97/Y136/Y207/Y220). |
| S5.9 (Y226) | **Agreed.** A running Compose server and the real grant/registration boundary are now prerequisites, not just versioned-registry fixtures (Y121/Y224–226/Y261/Y273; H156). |
| S5.12 (Y229) | **Agreed.** S3.16 now supplies the merge-eligibility decision to instrument and still reaches the S1.25 pre-PR decision (Y141/Y185; H649/H843); no simulated gate outcomes in lieu of either actual product decision. |
| S5.13 (Y230) | **Agreed; no over-constraint.** This report need not drive either gate, but it consumes S5.12's stage data and that single instrumentation story cannot be accepted before both producers exist (Y107/Y229; H843/R145). The nine newly inherited predecessors come through that real dependency, introduce no gate, and require no separate report-to-gate edge. |
| S5.17 (Y234) | **Agreed.** S3.17 now supplies the candidate-SHA change and stale-gate proof on both hosts; S5.16 and S1.5 still supply the second host and the scenario stack. The author did not change the FR-20 condition or its gate set (Y186/Y233–234; R124/H649). |
| S6.6 (Y245) | **Agreed.** S1.5 makes the packaged upgrade/restore path available without waiting for a later clean install. S6.5 carries the populated-instance compatibility chain; the drill still verifies every pre-freeze audit event on rollback (Y121/Y241–245/Y274; H803/R151). |
| S4.8 (Y206) | **Gap [BLOCKING].** The isolation proof has S4.3 and S4.5 (therefore S0.7 and S4.2), and the harness/install specs (Y99/Y105/Y109), but does not reach S1.5. Unlike the adapter matrix, it is explicitly run as part of the level-5 M4 scenario. See the candidate ruling below. |

- **S2.16 → S1.5: not needed.** Y270 names S2.16 as supporting proof, but the reviewer is told to run Y270 “The fault suite, then the S2.7 and S2.9 tests”; Y164 is that fault suite, with the two story-level tests separately identified. Y70 is about recovery, cancellation and timeout, not a two-run concurrency case. Y163 covers distinct outcomes and real second-user observation (R106/R113), not the packaged deployment or full PR workflow. This is a controlled integration proof of those product paths, not just an adapter double, and does not need Compose for its own acceptance. Same distinction for the supporting matrix S4.13 (Y211/Y272).
- **S4.8 → S1.5: needed.** Y261 “black-box scenarios against the Compose stack” applies to the actual reviewer run; Y272 specifically orders “S4.8 on the supported runner; S4.14”. The mount absences and the tier-denial check in Y206 are part of the M4 exit, not just supporting evidence (Y72; R114–115/R147; H795). A runner configured separately could pass while the packaged runner exposed something it should not. S4.14 already reaches Compose and S4.8, but a later consumer's second edge cannot make the deployment a prerequisite of S4.8 itself. I missed this explicit runner step in the v4 ruling. No new fixture/pilot gate is needed.

**Exact blocking repair:** in Y206, replace the Deps cell Y206 “S4.3, S4.5” with `S1.5, S4.3, S4.5` (**+6 UTF-8 bytes**). No trim is necessary: 59,987 → **59,993** with a 314-byte approval-form status, or **59,953** with the recommended REVISE status below. In memory the repair changes only S4.8's transitive closure (gains S1.5), changes no effective gate and introduces no structural error. Once exactly this repair is applied, nothing else in the v5 body blocks plan-quality approval. No new numbered finding; the missing edge is F9's existing cause.

### Points to rule on

| Point | Ruling and evidence |
|---|---|
| S1.7/S1.8 (Y123–124) | **FAITHFUL.** The same refusal is now exercised where a real task API exists (Y124 “a task for an unregistered repo is refused”); registration remains separately authorised at Y123. The allowed and durable task path still covers both API and CLI across Y124–125/Y282, as R105 requires; H198 limits the path to a configured repo. |
| S3.4 (Y173) | **FAITHFUL.** Y173 “is denied on approve; the API has no merge operation; tests pass” calls for separate checks: an actual approve refusal via S1.24/S3.2 (Y140/Y171) and inspection or a test of the registered team API operation inventory, not a denial against an invented endpoint. S0.3 scopes operations (Y95); Y185 “the API has no merge operation” repeats the invariant while computing eligibility and recording a human's host merge. H152/H210 and R148 support this split; S3.5 tests actual admin-policy denial (Y174). |
| Source intro (Y7) | **FAITHFUL.** Date and recheck-on-change survive; the rule still applies to using this plan and the source status/authority itself is unchanged (Y7–16; H3/R3). |
| Decision intro (Y18) | **NOT literally for the entire list; accurate for the marked quotes.** Y18 “Verbatim; brackets cite HLD sections.” can read as a blanket claim. D1's reversibility note (Y20/H884–885), D3's tier framing (Y22/H356), D6's first-pair label (Y25/H542), D8's state-list gloss (Y27/H553–583) and D14's Option 2 framing (Y33/H710–712) include plan text outside quotation marks. None changes the source decision. Optional clarity only, not an approval condition: replace the quoted Y18 span with `Quotes verbatim; brackets cite HLD.` (−2 bytes; 59,991 with the blocking edge and 314-byte status). |
| Milestone intro (Y60) | **FAITHFUL.** Y60 “the thinnest §1 workflow slice” still describes the first with-code P0 slice through the same boundaries, on one tier, adapter and host (Y60/Y69; H198–211/R107). |
| Estimate (Y64) | **FAITHFUL.** Y64 “per workday” is the same unit, with confidence, rate, rounding, exclusions and HOLD clock unchanged (Y64; R61). |
| Story review (Y276) | **FAITHFUL.** Y276 “A different model” still means different from the story author, consistent with Y81 and BRIEF 73–76; the clean checkout, suite, DOC check, finding tags and lead role survive. |
| Edge origin (Y439) | **FAITHFUL.** Prior review lines 558–559 gave the S3.11/S5.2 repairs. W180/W219 lacked those direct edges; X180/X219 have them. Removing only S3.2→S1.24 from the v5 graph makes both paths disappear once the now-redundant direct edges are gone. W221 “S0.5, S5.3” → X221 “S1.20, S5.3” confirms the third was the v4 sweep (Y397/Y400/Y407). |
| Effective-gates log (Y446) and new log claims | **FAITHFUL.** Independent comparison shows zero effective gate changes and no lost closure member, not merely equal gate counts. Y350 records the v4 reviewer verdict, not a v5 verdict; Y425–446 record edits and check results, not the author's own ruling on closure of the finding. All 81 lines of the old log block (counting the leading blank and its heading) are intact in order; 24 were added. |

### Removed-words sweep, v4 to v5

Scripted case-folded word multisets per changed Acceptance cell and per trimmed line (8 cells/lines; punctuation ignored). Numbers count occurrences, not distinct spellings. **28 removed occurrences: 8 moved, 20 reworded, 0 LOST.**

| Cell/line | Removed occurrences | Classification |
|---|---|---|
| S1.7 X123→Y123 | `a`, `task`, `for`, `an`, `unregistered`, `repo`, `is`, `refused` | **Moved 8** to S1.8, Y124, where the task operation exists. |
| S1.8 X124→Y124 | None | Receiving row; no word removed. |
| S3.4 X173→Y173 | `and`, `calls` | **Reworded 2.** Actual approve refusal and absence of a team merge operation are separate checks now, not two API calls. |
| Source intro X7→Y7 | `the`, `plan` | **Reworded 2.** This plan is the implicit object of rechecking; same date and trigger. |
| Decision intro X18→Y18 | `in`, `hld-000's`, `words`, `the` (twice), `bracket`, `is`, `section` | **Reworded 8.** Shorthand for exact HLD quotes and their bracketed section citations; scope clarified in the ruling above. No decision words changed. |
| Milestones intro X60→Y60 | `of`, `the` | **Reworded 2.** The same §1 workflow qualifies the slice. |
| Estimate X64→Y64 | `working`, `day` | **Reworded 2.** Compound `workday`. |
| Story review X276→Y276 | `other`, `than`, `the`, `author` | **Reworded 4.** Cross-model review retained by Y276/Y81 and BRIEF 73–76. |

### Check tables (v5)

Static document checks only; no implementation, product tests or R3 experiments were run.

| Check | Script output and ruling |
|---|---|
| Structure and identity | 125 distinct stories: 20 DOC, 86 CODE, 14 TEST, 5 OPS. IDs, titles, types and order are identical to v4; duplicate/unknown/non-earlier dependencies, unknown gates/undefined body story references, and CODE/TEST missing the pass condition: all `[]`. |
| Exact repairs | Reconstructed the v5 body byte-for-byte from frozen v4 using the prior repairs and trims plus the draft status substitution. Twenty-one changed lines; 12 Deps cells (10 added and 5 removed direct edges), 3 Acceptance cells (S1.7/S1.8/S3.4), 0 Traces, 0 Blocked. Independent checks confirm all 13 prior row rulings plus the receiving placement. 75 nominated positive path probes across the 16 distinct rows passed; the additional Compose probes distinguish the single actual gap from S2.16's non-prerequisite. |
| Closure and gates | No Deps closure losses, no effective-gate differences against v4. Closure grew only for S2.16, S2.17, S3.7, S3.22, S4.6, S5.9, S5.12, S5.13, S5.17, S6.6. The S4.14 fixture still does not inherit AI-3/AI-12; S6.11 pilot still does. |
| HOLD and gate fields | 105/105 CODE/TEST/OPS directly name AI-1. The Y45–56 gate table is byte-identical to v4; 12/12 owner/subject/blocker triples match H884–895 (36 fields). H3/H59–65/H884 and Y3/Y45/Y82/Y333 preserve the maintainer-only HOLD. The seven results are still UNRUN. |
| PRD traceability | Y282–325 byte-identical to v4; 44 source IDs (39 P0, 4 P1 including conditional FR-20, 1 withdrawn). Missing P0, unknown IDs, priority discrepancies and matrix-only pairs: all `[]`. Literal title/Traces/Acceptance comparison still finds 40 M0 specification omissions and the intentional NFR-1 mention in S6.11 (only consumes its prerequisites). |
| Size and hygiene | 446 lines / 82,271 bytes. UTF-8 body: 59,971 with the 298-byte DRAFT line; 59,987 with the 314-byte proposed final line (13 free, wording premature). The recommended 274-byte REVISE line yields 59,947 before the dependency repair. Both supplied privacy scans and the HTML delimiter scan returned 1 (empty stdout). No plan edit; plan SHA-1 `293c5bd1a9b34059505217df9b81fb6e4c4945dd`. |

**Quotation audit:** 105 exact spans checked against the cited bytes: 13 review prose quotations, 37 HLD decision quotations (Y20–37), 19 new plan Review log quotations (Y350/Y425–446), and 36 gate fields (Y45–56/H884–895). Eight prior acceptance/trim edit spans were also checked as replacements, not counted as additional review quotations.

### Learnings / mistakes

- In v4 I read the M4 adapter matrix and end-to-end row but missed the explicit reviewer instruction to run S4.8 on the supported runner. Distinguish a supporting proof from a step the reviewer is actually told to run on the milestone stack.
- My first PRD parser assumed one uniform priority syntax, dropping conditional FR-20 and withdrawn FR-33. The ID-set mismatch exposed it; match those forms explicitly and assert source/matrix equality.
- A follow-up parser keyed stories by title and produced bogus trace mismatches. Using the verified story parser recovered the baseline; assert keys are story IDs before comparing sets.
- I put an `rg` option after its end-of-options separator. Its diagnostic showed it read the option as a path; put flags before `--` and distinguish an error from an empty result.
- The first archived-thread search clipped the v5 relay. The local export recovered the exact points and reporting rules without guessing or delegating.

### Addendum: the Compose prerequisite over the whole Verification table

**Rule (HIGH confidence: test levels, exits, both Verification columns and story acceptance agree on the boundary).** A story must reach S1.5, directly or indirectly, when its own acceptance requires the packaged deployment or its *test* is assigned to exercise a case of the level-5 Compose scenario; a later consumer's independent Compose edge does not make it a prerequisite of that test. Supporting proof, a check at another level, an implementation called by a separate scenario, or a report over already-recorded inputs does not require the packaged deployment merely because a reviewer cites or runs it.

The deployable artifact starts the documented services (Y121 “starts server, Postgres and one runner”). The level-5 deployment (Y261 “black-box scenarios against the Compose stack”) is distinct from selecting the harness (Y255 “S0.17 decides each level's doubles or live accounts”) and doing story review (Y257 “red then green on every CODE story”). A story test may also serve as a level-5 step; the CODE/TEST label does not decide the dependency. A fixture can set up inputs or replace an external service where the harness allows it, not stand in for the product path being tested.

**Whole-table reconciliation (Y268–274).** M0 has no product test. Nine named stories already reach S1.5: S1.26, S2.17, S3.22, S4.14, S5.9, S5.15, S6.6, S6.11, S6.12. All five prior rulings stand: S2.16 (Y163/Y270) and S4.13 (Y211/Y272) are supporting concurrency and adapter-matrix proofs, not assigned stack runs; S3.20 (Y189/Y260/Y271) is the separate fault proof and S3.21 (Y190/Y271) the separate API proof. Their real paths are still required; S3.22 runs the deployed audit-failure case and uses the real audit query. S4.8 **NEEDS** S1.5: Y272 “S4.8 on the supported runner; S4.14” assigns the deployed runner proof in Y206; a separately assembled runner could miss a packaging defect (Y72/Y261; R147; H795).

| Previously unruled story | S1.5? | Deciding line and what actually runs |
|---|---|---|
| S2.7 | **NEEDED** | Y270 “The fault suite, then the S2.7 and S2.9 tests; reads run state after each” makes the cancel test a separate step of the M2 stack scenario, not another dependency of S2.17. Y70 “a cancel ends Cancelled” and Y154 “a second user sees the state” require the actual API, runner stop and shared read. S1.19 is already reachable. |
| S2.9 | **NEEDED** | Y70 “a run past its time limit ends TimedOut” and Y270 “reads run state after each” put the timeout test and subsequent read on the M2 stack. Y156 “disconnected from the server or not” still requires a runner-local stop. Also add S1.19 for the real read of TimedOut (after reconnection where applicable); the S2.2 chain has event ingest, not the run-read operation at Y135. |
| S5.1 | **NEEDED** | Y273 “on M4's stack” and the reviewer instruction to run S5.1 make Y73 “An excess concurrent run stays Queued” a deployed check. Y218 “is claimed when a slot frees” is still required. Also add S1.19: before freeing the slot, verify the excess run's live Queued state through the read path at Y135, not merely that a claim returned no work. The existing claim and policy paths remain. |
| S5.2 | **NOT** | Y219 “in the admission transaction” calls for real reservation/admission transaction behavior. Y273 lists its story test as proof only; S5.4's deployed warning test uses that behavior via S5.3. |
| S5.3 | **NOT** | Y220 “debits the reservation atomically and reads back through the API” requires real usage accounting and API readback, not their packaging. Y273 lists it as supporting proof; S5.4 consumes its live path without assigning its own test to Compose. |
| S5.4 | **NEEDED** | Y73 “a priced run warns at its threshold” is run on M4's stack in Y273. Y221 “writes an audit warning and shows it on the run in API and CLI” binds the actual warning surfaces; S1.20 and S0.5 remain reachable via S5.3/S4.9. |
| S5.5 | **NOT** | Y222 “the runner stops new agent calls” is a local enforcement check driven with observable priced usage (H687/R129); it is supporting story proof in Y273, not either budget step Y73 assigns to the exit. |
| S5.6 | **NOT** | Y223 “no dollar cap is claimed for it” tests the real opaque-usage output on an input without price data. Y273 cites it as supporting story proof, not a deployed exit step. |
| S5.11 | **NEEDED** | Y273 “retention” is explicitly part of the stack scenario. Neither S5.9 nor S5.15 purges data; the only proof named for that case is Y228 “Run events and payloads older than the operator-set retention are purged”. Assign its test explicitly in the run column and add S1.5. Still check the purge audit and that no audit event is deleted; no change to AI-7 or the defaults. |

**Exits, fault level and reruns.**

- Y68 has document reviews only. Y69/Y142/Y269 bind M1 to S1.26 with Compose, the actual CLI/API and host path, and branch protection. Y70/Y270 bind M2 to S2.17 plus the two separate cases above, not to S2.16. Y71/Y191/Y271 bind M3 to S3.22 with branch protection, the actual evaluation/audit failures and S3.9's audit read. Those uses of S3.7/S3.9/S3.20 do not move their independent proofs onto Compose.
- Y72/Y206/Y211–212/Y272 bind the M4 stack runs to S4.8 and S4.14, with S4.13 supplying the two-tier matrix. M4 also requires Y72 “an undeclared capability shows unavailable or denied.” The container FR-3 workflow at Y212 does not itself drive that exit assertion (R107/R109; H198–211), and the two suites already assigned to run do not name it. Put the unavailable case explicitly into S4.14 using S4.9's real pre-dispatch surface (Y207; already in closure via S4.12/S4.13); no new edge. S4.10's separate actual denial/audit acceptance remains. This does not require S4.9 or S4.10 to run their independent tests on the stack.
- Y73/Y226/Y232/Y234/Y273 bind M5's queue/warning, extension, heartbeat and conditional second-host use; the Verification scenario adds retention on M4's stack. Spell out the retention step and distinguish the S5.13 command over recorded inputs; the command formats already-recorded durations in Y230 and does not start the measured runs. Y251 still requires the AI-6 owner's real measurements on representative pilot repos (Y50; R145; H889). S5.13 has S5.12; S6.12 has the report, benchmark protocol and deployed release path. No S5.13→S1.5. S5.17 already reaches S1.5 and remains conditional as Y73–74/Y233–234 require.
- Y74/Y240–251/Y274 bind M6 to the install-guide walk-through, S6.6, S6.11 and the measured S6.12 evidence. S6.1, S6.8 and S6.10 already reach S1.5 (S6.8 via S6.1, S6.10 via S6.8). S6.2–S6.5 test their own backup, restore, freeze and previous-runner compatibility paths; S6.6 drives them together in the packaged drill and still checks every pre-freeze audit event, not only the last one in the exit summary. S6.7 is a build check; S6.9 validates the API reference with S3.21's client, not a clean install.
- The Y260 fault-level list does not itself select Compose. S2.13 exercises real outbox retry with an unreachable host, S3.7 makes the real evaluator unavailable against a real gate, S3.15 drops webhooks and exercises real polling, and S3.20 forces audit persistence failure. None independently needs S1.5 (Y160/Y176/Y184/Y189). S2.17 does because Y270 also assigns its suite to the M2 end-to-end scenario, and it already reaches S1.5. Likewise Y259 “a real Postgres” does not mean starting the complete distribution just to test a database role, transaction or claim.
- Y261 “kept and re-run in every later milestone” repeats the same Compose scenarios with the same deployment prerequisite, not every supporting test on Compose; it adds no inverse edges to earlier stories and does not make future features prerequisites of their own predecessors. The M0 harness and story-review checks still apply (Y109/Y255–262/Y276). **No further story is missing required Compose reachability** beyond S4.8 and the five NEEDED rows above.

**Last call on F9.** I read the 108 post-M0 Acceptance/Traces/Deps rows against the per-surface M0 LLDs and the relevant product paths, and checked assignments from exits, test levels, both Verification columns, trace/evidence obligations and the named review/risk paths. The machine check found no explicit story reference in Acceptance or Traces outside its closure; I separately checked implicit reads, display paths and deployment consumers. The complete remaining list is the six Compose edges, the two missing real run-read paths (S2.9 and S5.1), and the unassigned level-5 proof clauses made explicit at Y212/Y273 (capability, retention; the latency command remains a recorded-data check). No other F9 instance found. No new numbered finding; the other 18 stay closed.

**Exact replacements for v6 (UTF-8; proposals only).** Replace the indicated span or single cell, not the whole row.

| v5 line and field | Original | Replacement | Bytes |
|---|---|---|---:|
| Y18 decision intro (optional clarity, included in budget) | `Verbatim; brackets cite HLD sections.` | `Quotes verbatim; brackets cite HLD.` | −2 |
| Y64 estimate trim | `M5 leaves out the conditional S5.16 and S5.17.` | `M5 omits conditional S5.16 and S5.17.` | −9 |
| Y85 Deps convention trim | `each story after M0 takes them from the M0 documents it reaches through its Deps, directly or through an earlier story` | `post-M0 stories take them from M0 docs in their Deps closure` | −58 |
| Y154 S2.7 Deps | `S0.8, S1.19, S2.5` | `S0.8, S1.5, S1.19, S2.5` | +6 |
| Y156 S2.9 Deps | `S0.7, S2.2` | `S0.7, S1.5, S1.19, S2.2` | +13 |
| Y206 S4.8 Deps | `S4.3, S4.5` | `S1.5, S4.3, S4.5` | +6 |
| Y212 S4.14 Acceptance suffix | `; tests pass` | `; an undeclared capability shows unavailable; tests pass` | +44 |
| Y218 S5.1 Deps | `S2.1, S3.5` | `S1.5, S1.19, S2.1, S3.5` | +13 |
| Y221 S5.4 Deps | `S5.3` | `S1.5, S5.3` | +6 |
| Y228 S5.11 Deps | `S5.10` | `S1.5, S5.10` | +6 |
| Y273 End-to-end scenario | `Budget, extension, retention and heartbeat cases on M4's stack` | `M5 exit cases and retention on M4's stack` | −21 |
| Y273 A reviewer runs | `S5.9, S5.15; the S5.1 and S5.4 tests; the latency report command` | `S5.9, S5.15; S5.1, S5.4 and S5.11 tests; S5.13's command on recorded data` | +9 |

Y64 still excludes only the two conditional stories from the estimate; Y73–74 and Y233–234 keep the build/test condition. Y85 still requires the specifying M0 docs in the direct or transitive Deps closure; the language/schema/path/library ban and the API/host definitions stay. The Y273 scenario's reference to Y73 retains all four installed outcomes and the conditional test while still naming retention; the four other story-level proofs stay in the Proved by cell. No trim removes an acceptance criterion, gate, condition, owner or quoted source span.

**Verification.** The current body is 59,983 bytes; under the stipulated 314-byte status, 59,987 before changes, 60,067 with all repairs and the Y18 clarification but before the two trims, and **60,000** after Y64/Y85 save 67 bytes. Simulated in memory only: 125 story IDs, types, titles and order unchanged; no structural errors, closure losses or effective-gate changes; all installed consumers now reach S1.5 and both missing reads reach S1.19. No product test or experiment ran. H3 “HOLD: the seven R3 §G experiments are UNRUN”; H59–65 still record all seven as UNRUN. Only the maintainer can lift this HOLD; no CODE, TEST or OPS story is authorised to start.

**Verdict: REVISE (HIGH confidence: the scheduled cases and their missing prerequisites are explicit); F9 PARTLY [BLOCKING].** Once exactly the complete list is applied, nothing else found in the plan blocks plan-quality approval; that is not execution approval.

**Quotation audit:** 38 exact source spans checked against the cited source bytes (26 prose quotations and 12 replacement originals); all seven HLD experiment statuses independently verified. Replacement text is proposed, not a source quote.

### Learnings / mistakes

- I previously treated the run column as exhaustive after correcting my initial evidence-column-only reading. Y273's independent scenario column explicitly names retention, even though no corresponding reviewer step was listed. Reconcile the scenario, both evidence columns and the exit cases rather than treating any column as exhaustive.
- My first scan counted only IDs typed in the run column. The implicit M2 fault suite, M6 guide and M5 report command also map to actual stories, and `S5.1 to S5.6` is a range. Expand aliases and ranges and then classify the work each one actually performs.
- A stack edge alone would not make the M2 timeout and M5 queue observations executable: the claim/terminal chains do not reach S1.19. Recheck the observer separately from the producer and deployment edge.
- The first quotation parser missed citations separated from their quotes by prose. A count mismatch stopped the append; tie every quotation directly to its version-specific line and assert total coverage.

## Re-check of DRAFT v6 (2026-11-29)

**Verdict: APPROVE on plan quality only (HIGH confidence: all repairs match the reviewed bytes and the dependency and release-condition checks pass).** F9 is CLOSED; findings 1–19 are closed. No new blocker and no mandatory edit. H3 “HOLD: the seven R3 §G experiments are UNRUN”; all seven entries at H59–65 remain UNRUN. Only the maintainer can lift the HOLD by recording their results; no CODE, TEST or OPS story may start. No product test or R3 experiment ran; the plan was not edited.

### Facts — Confirm 1: Exact application

- I applied the 12 replacement records from review lines 800–811 to frozen V in memory, one occurrence each at its cited line, then substituted the separately identified draft status. The resulting body is byte-identical to Y before the Review log. Only Y3, Y18, Y64, Y85, Y154, Y156, Y206, Y212, Y218, Y221, Y228 and Y273 differ. Y278–325 is byte-identical to V278–325. The body is 59,984 bytes on disk; with the exact 314-byte status below it is **60,000 bytes**.
- The 125 story IDs, order, titles, types, Blocked cells and Traces cells are unchanged. Six Deps cells (S2.7, S2.9, S4.8, S5.1, S5.4, S5.11) and S4.14's Acceptance cell changed. No structural error, lost closure member or effective-gate change; 105/105 CODE, TEST and OPS stories still name AI-1 directly.
- Eight closure sets grew: S2.7, S2.8, S4.8, S4.11, S5.4 and S5.11 each gain S1.5; S2.9 and S5.1 each gain S1.5 and S1.19. S2.8 inherits through S2.7; S4.11 inherits through S2.7 and S2.9, not S4.8 (Y155/Y209).

### Confirm 2: Author log

- Deleting Y351 and Y448–467 restores the V log byte-for-byte. I checked the summary and counts (Y351/Y449), six Deps repairs (Y453–455/Y457–459), S4.14's deployed check (Y456), M5's retention step and recorded-data report (Y460), and the optional clarification, trims and graph summary (Y461/Y465–467). The repair decisions and counts are faithful. Three phrasings are imprecise if read literally, as detailed below. These are **[ADVISORY, log only]**, outside the body cap and not conditions of approval.

| Location | Exact original | Exact replacement | UTF-8 delta |
|---|---|---|---:|
| Y351 Compose rule | The addendum then rules once over the whole Verification table: a story must reach S1.5 when its own acceptance needs the packaged deployment or its test is assigned to run a case of the level-5 scenario; supporting proof does not need it. | The addendum then rules once over the whole Verification table: a story must reach S1.5 when its own acceptance needs the packaged deployment or its test is assigned to run a case of the level-5 scenario; supporting proof alone does not require it. | +9 |
| Y351 two deployed checks | Five more stories need S1.5 (S2.7, S2.9, S5.1, S5.4, S5.11); two of them also lack the run read, S1.19 (S2.9, S5.1); two exit cases had no assigned test (the capability case of the M4 exit; retention in the M5 scenario). | Five more stories need S1.5 (S2.7, S2.9, S5.1, S5.4, S5.11); two of them also lack the run read, S1.19 (S2.9, S5.1); two deployed checks lacked an explicit reviewer-run assignment: the M4 exit capability check and the M5 Verification retention case. | +29 |
| Y449 repair-list antecedent | Each repair is applied as the addendum to the re-check of v5 wrote it; the addendum's list includes the re-check's single S4.8 repair and replaces it. | The addendum supersedes the earlier repair list and preserves the S4.8 repair unchanged; all listed replacements were applied. | −24 |

The first qualifier preserves review line 767's rule even if a supporting test independently needs the package. The second distinguishes the actual M4 exit from the additional M5 retention scenario, which already had supporting story proof (Y72–73/Y272–273; review lines 783 and 788–789). The third makes explicit that the list, not the S4.8 repair, was superseded.

### Four rulings

- **A — No FR-5 trace required [no finding].** Y278 “the stories whose acceptance lines together cover the PRD's Accept line” defines coverage, not every duplicate observation. Y207 “shows unavailable before dispatch in API and CLI” and Y208 “is denied and audited, never reported as successful” together cover R109 “an unsupported resume, steering or approval request is shown as unavailable or denied, never silently reported as successful.” Y212 “an undeclared capability shows unavailable” adds a deployed regression check for the M4 exit, not a new delivery path or a missing FR-5 acceptance check. S4.14 already reaches S4.9 via S4.13 and S4.12 (Y207/Y210–212). Y250 “holding only the NFR-1 prerequisites” offers a consistent, narrower analogy: S6.11 uses the benchmark setup without measuring the NFR; S6.12 supplies its proof (Y249–251/Y316; R144). Leave Y212 Traces and Y286 unchanged.
- **B — Understandable as written [ADVISORY only].** Y85 “in their Deps closure” means reached by following Deps directly or transitively. V85 “directly or through an earlier story” confirms the intended trim; Y82 “Gates also bind through Deps.” uses the same reachability convention. An implementing agent can tell which M0 docs to use. Plain-language option below.
- **C — No S3.9 edge for any of the ten [no finding].** Y221 “writes an audit warning and shows it on the run in API and CLI” and H687 “the server audits a warning and shows it on the run in the team API and CLI” bind separate assertions. Inspect the actual persisted event at integration level, not a mocked write or only a warning display; use the real run API and CLI to check the display on the stack. Where the story forces a write failure, check the specified rollback, refusal or lack of side effect through the real transition. This applies to S1.11, S1.24, S1.25, S2.6, S3.12, S3.13, S3.16, S3.20, S4.10 and S5.4 (Y127/Y140–141/Y153/Y181–182/Y185/Y189/Y208/Y221): each reaches S0.11 and either is S1.11 or reaches it. Y259 “a real Postgres” supports this distinction (H677). Query and access assertions still need the real query: Y209 “S3.9's query returns the decision”; Y178 and R127 bind queryability, access and reconstruction. M3 runs the audit query (Y71/Y191/Y271). This does not replace those checks or impose a later query on the earlier write stories.
- **D — M5 remains decidable [ADVISORY only].** Y273 “M5 exit cases and retention on M4's stack” incorporates Y73 “S5.17 passes if FR-20 is P0.” An applicable S5.17 must pass in M5; Y74 does not defer it until M6. Y233–234, Y284/Y301 and R124 identify the condition and the two-host proof; S5.17 reaches S1.5, S5.16 and S3.17. The run cell does not repeat the exit condition but does not cancel it. Listing the step there too is optional; do not make it unconditional or narrow the scenario.

### Recommendations

| Optional body clarity, not applied | Exact original | Exact replacement | UTF-8 delta |
|---|---|---|---:|
| B — Y85 span | in their Deps closure | reached through Deps | −1 |
| D — Y273 reviewer-run cell | S5.9, S5.15; S5.1, S5.4 and S5.11 tests; S5.13's command on recorded data | S5.9, S5.15; S5.1, S5.4, S5.11 tests; S5.13 command on recorded data; S5.17 if FR-20 is P0 | +17 |

The two optional body clarifications cost 16 bytes together. For a later revision only, this status-reference trim frees 18 bytes (296-byte status; 59,998-byte body with both body clarifications). No acceptance criterion, gate, condition, owner or quoted source span is removed. None of these edits is part of the approved bytes.

| Optional future status span | Exact original in the proposed status | Exact replacement | UTF-8 delta |
|---|---|---|---:|
| Status file reference | see PLAN-000-platform-alpha.review.md | see the review file | −18 |

**Recommended status (the exact proposal is accurate at 314 UTF-8 bytes, excluding newline; not set):**

`> Status: APPROVED v6 on plan quality (re-check 2026-11-29 by a different model: findings 1-19 closed; see PLAN-000-platform-alpha.review.md). Not approved for execution. HOLD inherited from HLD-000: the seven R3 §G experiments are UNRUN; no CODE, TEST or OPS story may start until the maintainer lifts that hold.`

### Open questions

None for plan-quality approval; the HLD execution HOLD is unchanged.

### Sources

Y = [DRAFT v6](PLAN-000-platform-alpha.md); V = frozen DRAFT v5r2; H = [HLD-000](../design/HLD-000-platform-overview.md); R = [PRD-000](../design/PRD-000-platform.md). Review lines 765–826 contain the addendum.

**Quotation audit:** 21 exact file spans in this re-check (16 prose quotations and 5 exact originals), plus the status proposal and one exact span of it. Separately verified all 16 marked spans in the new log: 15 plan quotations and one tool diagnostic. All seven HLD experiment records were checked.

### Learnings / mistakes

- The initial log scan counted the terminal empty split field as a line and aligned a blank one line late. Deleting the insertion ranges from newline-preserving bytes confirmed the 21 physical insertions and exact baseline recovery.
- The log contains 15 document quotations and one separately quoted graph-tool diagnostic. Classify each quotation by source before comparing counts.
- I first priced the Y351 Compose clarification at +10; the pre-append assertion caught +9. Compute byte deltas from the exact source and replacement before reporting them.
- A mistyped partial archive call ID missed the reconstruction result. Looking it up by archived element position recovered it.
