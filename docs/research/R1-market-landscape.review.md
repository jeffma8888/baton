# Review: R1-market-landscape.md v1 (DRAFT, dated 2026-11-23)

> Reviewer: Fable · review R1 (independent; a different model from the author). Date: 2026-11-25.
> Scope: source integrity (49 of the 101 sources fetched, covering §1–§5 and the table; plus GitHub REST API for 16 repository rows and 1 reviewer-added source), independent re-verification of the Conductor shutdown reversal from primary sources, completeness against the R1 task, reasoning (rule 4), consistency with R3 v4 (APPROVED), rule 5 publishability.
> Method: `web_fetch` against the cited URLs. HN item pages were read raw and comment ids matched by regex. X posts were read via the api.fxtwitter.com mirror of the same post id (the id-only URL form R1 uses). Wayback snapshots as cited. GitHub REST API for stars / licence / created / archived. R1 was not edited; git was not run.

## Verdict

**REVISE.**

The Facts base is strong: of 49 sampled source rows, 42 fully support their claim, 5 partly do, 1 mismatches (Devin VPC, [S56]) and 1 could not be read (Ramp, [S99], which R1 already discloses). None is fabricated. The Conductor reversal, which VISION.md was rewritten on, re-verifies from primary sources exactly as R1 states it (Finding 4 is a paraphrase slip, not a factual one). The rule-4 structure is correct: the only elimination (O2a) rests on a BLOCKING con with HIGH confidence and primary sources, and the verdict sentence says so. Three findings block approval:

- (a) The GitHub Agent HQ row and prose are stale and contradict R3 v4 §C, which was approved with the newer facts (third-party Claude/Codex agents in public preview; execution on Actions runners including self-hosted; enterprise AI controls).
- (b) The Devin "Devbox in customer VPC" claim is not what the cited page says, and it is reused three times as evidence for a pattern.
- (c) The three audiences are numbered in the opposite order from VISION.md v0.1 and R3 v4, so "O1: Audience 1 first" reads as the opposite recommendation across the three documents.

All three have bounded fixes (one new source, a handful of cell and label edits). Nine ADVISORY findings follow, mostly date-stamping and resolving two UNVERIFIED labels whose answers are on the cited pages.

## Findings

### Source integrity and currency

**1. [BLOCKING] GitHub Agent HQ is described as "announced", with isolation and self-hosting UNVERIFIED or "No"; current GitHub docs say otherwise, and R3 v4 already uses the newer facts.**
§3a L102; table 3e L139; §4 L161; §5 L194; Recommendations L201, L225.
Evidence (fetched 2026-11-25):
- `https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-third-party-agents` (not cited by R1): Claude and Codex are available as third-party agents in Copilot, "currently in public preview", enabled by organization policies or the enterprise "AI controls" settings.
- [S54] (cited): the coding agent runs in one of three environments: GitHub-hosted cloud sandbox, GitHub Actions (self-hosted runners are supported), or "Remote" (a customer-defined environment).
So the row "GitHub-hosted (detail UNVERIFIED) | Copilot + 5 vendors' agents | Org governance control plane | No | Proprietary | Copilot subscription | Announced 2025-10" understates maturity, and "Self-host: No" is wrong for execution. R3 v4 §C (approved) states the public-preview and enterprise-AI-controls facts; R1 is the upstream document and must not lag it.
Fix: add the third-party-agents docs page as a source; row 3e → isolation "Cloud sandbox / Actions runner (incl. self-hosted) / remote custom environment"; agents "Copilot + Claude, Codex (public preview); Google, Cognition, xAI announced"; self-host "Execution only (runner); control plane is GitHub"; maturity "Shipping; third-party agents in public preview (2026-11)". Reword L102 and L161 to "hosts Claude and Codex in public preview" and date-stamp. In L201 and §5 L194, Agent HQ becomes a stronger, not weaker, incumbent for the platform/DevEx audience; say so.

**2. [BLOCKING] Devin: "only the Devbox runs in the customer environment" / "Devbox in customer VPC" / Self-host "Partial" is not supported by [S56].**
§3a L103; table 3e L140; §5 L194; Recommendations L225; Handoffs L257.
[S56] (fetched) describes "Customer Dedicated Deployment": a single-tenant deployment that is hosted in Cognition's cloud and connected to the customer's network via AWS PrivateLink or an IPSec tunnel; the "brain" "always resides within Cognition's Cloud". Nothing on the page places the Devbox in the customer's VPC or environment. [S55] "Deploy in your VPC" is marketing shorthand for this dedicated option.
Consequence: the pattern sentence "vendor self-hosted modes keep the agent loop or 'brain' in the vendor cloud [S47][S56]" is still true, but Devin is not an example of *customer-side execution* and should leave the lists at L194, L225 ("vendor loops stay vendor-hosted" survives on [S47] alone) and L257 ("Devin Devbox" must go; Claude runners [S35] and Cursor workers [S47] stand).
Fix: L103 → "Enterprise offers a Cognition-hosted single-tenant deployment connected to the customer network via PrivateLink/IPSec; brain and Devbox both stay in Cognition's cloud [S56]." Row: isolation "Vendor VM; single-tenant dedicated deployment (vendor-hosted)"; self-host "No".

**3. [BLOCKING] Audience numbering is inverted relative to VISION.md v0.1 and R3 v4.**
§5 L182, L187, L192; Recommendations L214 ("O1: Audience 1 (B2B2B ...) first"), L217, L220, L223 ("O3: Audience 3 (platform/DevEx ...) first"); Summary L238–L240.
R1: 1 = B2B2B, 2 = teams, 3 = platform/DevEx. VISION.md v0.1 (rewritten on R1) and R3 v4 §A: 1 = platform/DevEx, 2 = teams, 3 = B2B2B. The substance agrees (platform/DevEx real MED; teams real-but-contested MED; B2B2B not evidenced LOW, matching R3 v4's A1/A2/A3 verdicts), only the labels are crossed, which is exactly the kind of drift the R3 review already caught once ("leftover Audience 1" in R3 v3). A reader of R3 who opens R1 and sees "O1: Audience 1 first" will read it as platform/DevEx first.
Fix: renumber §5 and O1/O3 to the VISION order (five label edits), or add one line under §5: "Numbering below is R1's; VISION v0.1 and R3 v4 use 1 = platform/DevEx, 2 = teams, 3 = B2B2B."

**4. [ADVISORY] §1 L52: the question that "nope, we're doing it here at Meta!!" answers is misparaphrased.**
[S26] is a reply to post id 2120974877700083950, which asks "Did acquisition fall through?", not "whether they left Meta". The reply still supports "still at Meta", so the conclusion stands. Also [S25] is quoted without its leading "Announcement:" and its last sentence "Regularly scheduled updates will resume next week!"; mark the trim with an ellipsis or quote in full (the dropped sentence actually strengthens L55).
Fix: "Asked whether the acquisition had fallen through: ..."

**5. [ADVISORY] §1 is undated and two days of releases already change three claims.**
L55; L26; L82; L190. [S3] RSS on 2026-11-25 lists 0.100.0 (2026-11-24) and 0.101.0 "Multi-repo workspaces" (2026-11-25) after 0.99.0.
- L55 "six further releases (0.95.0–0.99.0)" was correct on 2026-11-23; it needs "as of 2026-11-23".
- L82 lists "multi-repo work (50377216)" as requested/missing; it shipped in 0.101.0.
- 0.101.0 notes: "Conductor now stores settings in the app instead of `.conductor/settings.toml` files", so L26 (configuration model) and L190 (import `.conductor/settings.toml`) describe a superseded format; Paradev's migration mapping [S30] also targets the old files.
Fix: date-stamp §1 ("facts as of 2026-11-23") and add a short "post-draft changes" note with the two releases; VISION's onboarding promise ("import existing config") should not assume a file-based settings format.

**6. [ADVISORY] Table 3e L151 boxes.dev: "Pricing UNVERIFIED" and Self-host "No", but the cited page has both.**
[S80] (fetched) shows Trial $0 (20 box-hours), Starter $19/user/mo, Pro $99, Max $249, Teams custom with SSO/SCIM/RBAC/audit/spend controls and "BYO cloud / VPC"; "Sleeping devboxes are free". UNVERIFIED is the wrong label when the cited source answers the question; and the Teams tier makes Self-host "Partial", not "No".
Fix: fill the row; add SSO/SCIM/RBAC/audit to team features; delete boxes.dev from Open question L248.

**7. [ADVISORY] Table 3e L153 Coder: "Own agent + CLIs (list UNVERIFIED)" is resolvable from [S84], which also lists "Customizable branding".**
[S84] Community: "Run Claude Code, Codex, Cursor"; Premium AI: "3rd-party AI agent compatibility (e.g., Claude, Codex)", headless agents via API, audit prompts, RBAC, OIDC sync. Premium also lists "Customizable branding", which is the only incumbent evidence in R1's source set for the white-label/branding principle in VISION and for R3 v4's embedder sub-segment, and R1 does not mention it.
Fix: resolve the label to "Coder Agents + Claude Code, Codex, Cursor"; add "customizable branding" to the row or to §4.

**8. [ADVISORY] Two vendor-doc paraphrases are slightly stronger than their sources.**
- §3a L94 [S34]: "GitHub required" — the page lists GitHub and refers GitLab/Bitbucket to a "Platform restrictions" page (restricted, not categorically excluded). Fix: "GitHub (GitLab/Bitbucket restricted)".
- §3a L100 [S47]: "Partner hosts include E2B, Daytona, Modal and Vercel" is true; the page now lists ten (AWS Lambda, Cloudflare, Namespace, Modal, Daytona, E2B, Vercel, Tensorlake, Superserve, Render). "Include" covers it; add "as of" since the list is growing and is itself evidence for the embedder segment (Finding 9).

**9. [ADVISORY] B2B2B: R1 treats the segment as one; R3 v4 (approved) splits it into 3a and 3b, and the 3b evidence is already inside R1 but not connected.**
§4 L176–L178; §5 L182–L186 (R1's "Audience 1"). R3 v4 §A: 3a "the surface is the product" (not a launch audience); 3b "embedders for whom the conductor is not the differentiator" (sandbox vendors, forges, consultancies, model vendors; later channel, LOW). R1's "no primary evidence" verdict is quoted correctly by R3 v4 and VISION ("[R1: no primary evidence yet, LOW]"), so there is no contradiction; but R1's own sources already describe the 3b channel: ten sandbox vendors hosting Cursor workers [S47], Linear's agents "for distribution to other organizations" [S101], Coder's branding [S84]. Without a pointer the two documents look like they disagree on whether anything was found.
Fix: one sentence in §5 B2B2B: "R3 v4 splits this audience into 3a/3b; the embedder sub-segment (3b) is evidenced indirectly by [S47][S101][S84] and remains LOW."

**10. [ADVISORY] Rule 5 / handoffs: one stale item and one inference presented as fact.**
- L254: "It [BRIEF.md] also contains founders' real names" — the current BRIEF.md contains no personal names (fixed since R1 was drafted). Mark done or remove.
- L266: "Meta-owned Conductor" — ownership is an inference from "Conductor is joining Meta" [S22] and "we're doing it here at Meta" [S26]; no primary source states that an acquisition closed or on what terms, and the author's own [S26] question was "Did acquisition fall through?". Write "Conductor, now developed at Meta per [S22][S26] (deal terms UNVERIFIED)". The R3 review made the same point and R3 v4 adopted it.
R1 itself is clean on rule 5: X posts cited by id only; no HN usernames; the Series A customer list [S4] is not reproduced; no founder names.

**11. [ADVISORY] Early changelog claims cite the paginated index, which a reader cannot check in one hop.**
L14 (0.0.16, 2025-07-18), L25 (0.13.6 custom providers), L27 (0.22.4 GitHub Enterprise) cite [S3] = `/changelog` + RSS. The HTML index is 22 pages and the RSS carries only recent entries; the reviewer could not confirm these three from page 1 (not disproved either).
Fix: cite the per-release URLs (`/changelog/0.0.16-...`) as R1 already does for 0.93.0 and 0.94.2.

**12. [ADVISORY] Numbers drift; harmless if dated.**
Paseo plugins 624 → 652 [S67]; Orca 135k★ → 138.7k★; t3code 79.8k★; herdr 52.9k★; Paradev 16.7k★; Emdash 6.3k★; Vibe Kanban 28.8k★; Claude Squad 8.9k★; Coder 17.5k★ (GitHub API, 2026-11-25). All consistent with R1's figures within a week's growth. Add "stars as of 2026-11-23" once above the table.

### Completeness against the R1 task (no further findings)

Checked and present: Conductor features / pricing (archived page, exact tiers) / API (v0, beta, Pro) / cloud (specs, region, no self-host yet) / timeline incl. reversal (§1); migration destinations with HN comment ids and the Paradev migration page, plus what users miss and what they requested (§2); alternatives table with isolation / agents / team features / self-host / licence / pricing / maturity for every tool named in the task (Claude Code agent teams and self-hosted environments, Codex cloud, Cursor cloud agents and Self-Hosted Machines, Gemini worktrees and Jules, Agent HQ, Devin, Factory, Coder, Ona, T3 Code, Paseo, Orca, Herdr, Paradev, Vibe Kanban, Crystal "now Nimbalyst", Claude Squad, Terragon, Emdash, Superconductor, boxes.dev) (§3); who builds their own with primary engineering-blog sources for Stripe, Spotify, Ramp and Linear's agent platform (§3b); three audiences with for/against evidence (§5). Gaps are Findings 1, 6, 7 above. Not independently fetched by this reviewer: [S36][S37] Claude Desktop, [S42]–[S45] Codex app/enterprise, [S49] Gemini subagents, [S87]–[S97] building blocks, [S79] long tail; these are unverified here, not disputed.

### Reasoning (rule 4)

- Recommendations from BLOCKING alone: yes. L233 states it; the only BLOCKING con (O2a, refugee wedge gone) rests on [S27][S3] with HIGH confidence; all other cons are ADVISORY, including the O5 "do not build" con, which correctly treats absence of evidence as ADVISORY.
- Confidence labels: every HIGH/MED/LOW in §4, §5 and the Summary carries a one-clause reason (L201 "because these are primary sources"; L238–L240 each with "because ..."). Good.
- UNVERIFIED: used liberally and correctly in the table, except the two cells where the cited page has the answer (Findings 6, 7) and the Agent HQ cell where a public docs page does (Finding 1).
- Vendor claims as fact: "100k+ builders" and T3's "500,000" are labelled as vendor claims; stars are labelled "popularity, not usage". The one vendor claim misread is Devin's VPC (Finding 2).

## Source spot-check table

S = supported; P = partly / wording slightly stronger than source; F = mismatch; N = page not readable; A = reviewer-added source.

| # | Source | Claim in R1 | Result | Note |
|---|---|---|---|---|
| 1 | [S1] YC profile | "Run a team of coding agents on your Mac"; cloned dirs; free, uses Claude Code login; Linear | S | Founding year / headcount not in fetched text; not confirmed, not contradicted |
| 2 | [S2] Show HN launch | 228 points / 115 comments, 2025-07-17 | S | |
| 3 | [S3] changelog + RSS | releases 0.94.2–0.99.0, 2026-11-13..23 | S | Correct as of 2026-11-23; RSS now adds 0.100.0 (11-24), 0.101.0 multi-repo (11-25). Early entries (0.0.16, 0.13.6, 0.22.4) on later pages, not re-verified (Finding 11) |
| 4 | [S4] Series A post | 2026-03-30, $22M, Spark + Matrix, 10x since January, "phone to your VPC" | S | Page names 13 customer companies; R1 correctly does not reproduce the list |
| 5 | [S6] homepage | "Trusted by 100k+ builders" (vendor claim) | S | |
| 6 | [S8] FAQ | "Agents run directly on your system without sandboxing" | S | FAQ still says "Right now we don't [charge]" — stale vendor text, R1 does not rely on it |
| 7 | [S17] Cloud FAQ | 8 vCPU / 16 GB / 32 GB NVMe; Vercel sandbox us-east-1; GitLab/Bitbucket "Not yet"; transcripts on Conductor servers; self-hosted cloud "building ... Enterprise" | S | |
| 8 | [S19] pricing (Wayback 2026-09-29) | $0 / Pro $50 / Teams $60 per user invite-only / Enterprise DPA, SAML SSO, SCIM, SLA; SOC 2 Type II | S | Exact |
| 9 | [S20] API docs | v0, OpenAPI, bearer, beta, Pro required; routines/webhooks; `POST /v0/sql`; MCP server | S | |
| 10 | [S22] 0.93.0 | "Conductor is joining Meta"; Cloud read-only 11-13, off 11-20; local fixes to early 2027 | S | Page now carries appended "Update: Conductor isn't shutting down" |
| 11 | [S23] announcement (Wayback 2026-11-06) | Nov 4 no sign-ups; Nov 13 read-only + refunds; Nov 20 "We begin deleting Conductor Cloud user data" | S | |
| 12 | [S24] HN "joining Meta" (50369503) | 50370063, 50371439, 50370446, 50374681, 50374171, 50373638, 50395930 quoted | S | All seven verbatim; 222 points / 228 comments |
| 13 | [S25] X post 2120973052024598620 | "CONDUCTOR IS BACK ... exaggerated (by us)"; bio "Conducting @meta"; 2026-11-12 | S | Quote trims "Announcement:" and final sentence (Finding 4) |
| 14 | [S26] X post 2120975128158945374 | "nope, we're doing it here at Meta!!" | P | Reply verbatim; the question was "Did acquisition fall through?", not "whether they left Meta" (Finding 4) |
| 15 | [S27] 0.94.2 | "Conductor isn't shutting down. It's back, and we're building again." 2026-11-13 | S | RSS pubDate confirms |
| 16 | [S28] live announcement | timeline removed; "Plans have changed! We'll still be developing Conductor." | S | |
| 17 | [S29] HN "Conductor Is Back" (50473888) | 50477646 "already broke our trust once"; 50477299 "Too late"; 50477897 T3 Code gaps | S | 36 points / 21 comments |
| 18 | [S30] Paradev migrate | adopts worktrees in place; maps `conductor.json`/`.conductor/settings.toml` → `.paradev/config.json`; env vars; Cloud/iOS/API equivalents | S | Now targets a superseded Conductor format (Finding 5) |
| 19 | [S31] Show HN rebuild | 2026-11-07, "3 days, $170", MIT | S | |
| 20 | [S33] agent teams | experimental, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | S | |
| 21 | [S34] Claude Code on the web | vendor VMs, "GitHub required" | P | GitLab/Bitbucket referred to "Platform restrictions", not excluded (Finding 8) |
| 22 | [S35] self-hosted environments | runners on customer infra, Anthropic control plane, public beta Team/Enterprise, GitHub/GHES | S | |
| 23 | [S40] Codex cloud | own workspace per task; GitHub or GitLab; published environments; network/secrets | S | |
| 24 | [S46] Cursor cloud agents | isolated VMs; unlimited parallel; multi-repo; 4 code hosts; Slack/Linear/API/iOS | S | |
| 25 | [S47] Cursor self-hosted | Cursor runs loop/inference/planning, worker runs edits/commands; partners E2B, Daytona, Modal, Vercel | S | Partner list now ten hosts (Finding 8) |
| 26 | [S50] Gemini CLI worktrees | experimental | S | |
| 27 | [S52] Jules | experimental coding agent, GitHub | S | |
| 28 | [S53] Agent HQ blog | 2025-10-28; Anthropic/OpenAI/Google/Cognition/xAI; mission control; control plane | S | Blog says "over the coming months"; R1 stops here (Finding 1) |
| 29 | [S54] about-coding-agent | cited for governance control plane | P | Page also lists three execution environments incl. Actions self-hosted runners and "Remote"; R1 table says Self-host "No" (Finding 1) |
| 30 | [S55] Devin pricing | Teams $80/mo ≤100 members, multiplayer, SSO; Enterprise SCIM, RBAC, VPC | S | "Deploy in your VPC" is the marketing line for the dedicated deployment |
| 31 | [S56] Devin VPC overview | "only the Devbox runs in the customer environment" | **F** | Page: Cognition-hosted single-tenant deployment via PrivateLink/IPSec; brain "always resides within Cognition's Cloud"; Devbox not placed in customer environment (Finding 2) |
| 32 | [S57] Factory pricing | BYO inference; Team up to 10 seats; Enterprise on-prem options, audit logging, sub-orgs | S | |
| 33 | [S59][S60][S61][S63][S66][S68][S70][S72][S74][S76][S77][S78] + coder, conductor-oss, daytona, agentapi | stars, licences, created dates, "Crystal is now Nimbalyst", Terragon created 2026-01-16, daytona/agentapi archived | S | GitHub REST API 2026-11-25; all within a week's drift (Finding 12); paseo licence NOASSERTION via API as R1 notes |
| 34 | [S62] t3.codes | "open-source control plane for coding agents"; "Fork the whole thing"; "500,000 devs" (vendor claim); agents list; MIT | S | |
| 35 | [S64] onorca.dev | Slack/Linear/GitHub bots; mobile; open source; "your machines" | S | |
| 36 | [S65] Orca plugins?kind=machines | machine plugins | S | 512 plugins listed |
| 37 | [S67] paseo.sh | desktop/mobile/remote daemon; Paseo Hub "Teams and triggers"; MCP/CLI/TS SDK; 624 plugins; "+35 more" providers | S | 652 plugins on 2026-11-25; maintained by one person, sponsorship + Hub funded |
| 38 | [S69] herdr.dev | SSH/Tailscale; "No account"; Apache 2.0; free | S | 576 mods |
| 39 | [S71] Paradev pricing | $0 / $20 / $60 / $200 / Enterprise (SAML SSO, SCIM, audit, SOC 2); Team 150 h/seat | S | |
| 40 | [S73] emdash.sh | own infra or Emdash cloud; ACP; SSO/roles/spend limits | S | Emdash Classic in maintenance, new work on 2.0 |
| 41 | [S75] Vibe Kanban shutdown (Wayback) | "couldn't find a business model" and shutdown quotes | S | Exact |
| 42 | [S76] terragon-oss | snapshot 2026-01-16; Claude Code/Codex/Amp/Gemini; container isolation; Apache-2.0 | S | 262★ |
| 43 | [S80] boxes.dev | "Full computers, not worktrees"; Slack/Linear/schedule/API; "Sleeping devboxes are free"; pricing UNVERIFIED; self-host No | P | Page has $0 / $19 / $99 / $249 / Teams custom with SSO/SCIM/RBAC/audit/spend controls and "BYO cloud / VPC" (Finding 6) |
| 44 | [S81] Superconductor pricing | 100 credits/hr 1 vCPU/2 GB; $25 per 10,000 overage; 4/40/unlimited members; "never charged per seat"; BYO plans/keys | S | |
| 45 | [S84] Coder pricing | Community free; Premium per-user, audit prompts, RBAC, OIDC; AI Premium Coder Agents, headless API; agent list UNVERIFIED | P | Page names Claude Code/Codex/Cursor and "3rd-party AI agent compatibility (e.g., Claude, Codex)"; also "Customizable branding" (Finding 7) |
| 46 | [S86] ona.com | "The Enterprise software factory"; Ona/Codex/other agents governed; Stripe, Uber, Harvey, Cloudflare, Genentech talks | S | |
| 47 | [S98] Stripe Minions | 1,000+ PRs/week; Slack → PR; reason Ruby/Sorbet + homegrown libraries | S | Page also says devboxes chosen because worktrees "wouldn't scale at Stripe" — useful for §3b |
| 48 | [S99] Ramp Inspect | built own background agent; early access to outside teams | N | Body is JS-rendered; meta description matches R1's disclosure; R1 already flags non-retrieval |
| 49 | [S100] Spotify Honk | 1,500+ merged PRs; Fleet Management; internal CLI pluggable across agents | S | |
| 50 | [S101] Linear agents | agents behave like users; "for internal use ... or for distribution to other organizations" | S | |
| 51 | docs.github.com/.../about-third-party-agents | (not cited) Claude and Codex third-party agents in public preview; org policies / enterprise AI controls | A | Basis of Finding 1 |

Totals: 50 cited rows — 42 S, 5 P, 1 F, 1 N (row 33 groups 16 repository checks and counts once); 1 reviewer-added.

## What is strong

- The reversal is handled entirely from primary sources with exact quotes and dates ([S22][S23][S25][S27][S28]), and the correction to BRIEF/VISION is stated explicitly (L201, L253). Re-verified here line by line; it holds.
- Vendor claims are labelled as claims ("100k+ builders", T3's "500,000"), stars are labelled "popularity, not usage", and HN evidence is quoted verbatim with comment ids, which made every one of the eleven quotes checkable in one hop.
- Rule 4 is applied correctly: one BLOCKING con, one elimination, verdict sentence says so, the "do not build" con is ADVISORY, and every confidence label has a reason clause.
- UNVERIFIED is used generously rather than papering over gaps (pricing for Orca, Paseo Hub, Emdash, Ona; Coder agent list), and the two cases where it was over-used (Findings 6, 7) are the cheap kind of error.
- Table 3e covers every tool the task named plus the long tail, with licence and isolation model for each; the OSS licence nuances (Paseo NOASSERTION vs Apache-2.0 file; Claude Squad and Coder AGPL) are noted.
- The in-house builders section uses engineering-blog primary sources and extracts the *reason* each company built (codebase-specific tooling), which is the evidence R3 v4 leans on for audience 1.
- The gap statement is narrow and specific ("narrower than nothing exists"), and R3 v4 quotes it verbatim, so the two documents agree on the central claim.
- Rule 5 is clean in the body: id-only X URLs, no usernames, no founder names, no reproduced customer list.

## Learnings / mistakes

- I first flagged L55 "six further releases (0.95.0–0.99.0)" as an error because the RSS showed 0.100.0 and 0.101.0. It was correct for R1's date; the defect is the missing "as of", not the count. Lesson: check the document date before calling a fact wrong, and report currency separately from accuracy.
- My first HN fetches used text extraction, which truncated long comments and hid comment ids; re-fetching raw and matching `commtext` by id fixed it. Verbatim-quote checks need the raw page.
- The Spotify page was slow and my fetch got promoted to a background task; piping its output delayed reading it. Fetch slow pages to a file first.
- The Conductor changelog HTML is paginated (22 pages); fetching page 1 cannot disprove early-release claims, so I recorded them as not re-verified rather than as failures.
- I initially read [S55] "Deploy in your VPC" as confirming R1's Devin claim; only [S56] (the page R1 actually cites for it) shows the deployment is vendor-hosted. Always open the specific page cited for a technical claim, not the marketing page beside it.

## Re-verification (v2)

> Re-reviewed: R1-market-landscape.md DRAFT v2 (45,079 B, dated 2026-11-25, 12-row Review log). Reviewer: Fable · review R1. Date: 2026-11-25.
> Method: re-read BRIEF.md Review protocol; read v2 in full; re-fetched every source the Review log says was added or changed ([S102]–[S108], and the re-cited or re-worded [S26][S34][S47][S55][S56][S80][S84]); checked the v2 text at each line the log names; re-ran the rule-5 scan on the whole file. Coder's rendered plan table was read in the built-in browser because the text and `/pricing.md` versions strip the tier marks. R1 not edited; git not run.

### Per-finding status

| # | Tag | Status | Evidence |
|---|---|---|---|
| 1 | BLOCKING | closed | [S102] fetched: "Third-party coding agents are currently in public preview"; enabled "in your account settings, your organization policies, or the 'Agents' section of an enterprise's AI controls"; CodeQL and secret scanning of generated code; partner-app actions "visible in your audit log"; agents "consume GitHub Actions minutes and AI credits". [S54] fetched: "three environment choices: Cloud (a cloud sandbox), GitHub Actions-based, and Remote (a connection to a custom environment)"; Actions-based sessions support "self-hosted runners". v2 L111–114, table row L154, L176, L201, L219 and O1 cons L234 match these pages. The URL in my v1 finding returns HTTP 404; the author's [S102] is the live page. |
| 2 | BLOCKING | closed | [S56] fetched: "Cognition hosts Devin in an auto-scaling, customer-isolated environment within a single-tenant VPC. Your VPC connects via AWS Private Link (or IPSec tunnel)"; brain "always residing in Cognition's Cloud"; "Cognition manages the infrastructure on your behalf"; deployment table puts the Devbox in a "Customer-dedicated single-tenant VPC" hosted by Cognition. [S55] fetched: Teams $80/mo "for up to 100 members", multiplayer sessions, SAML/OIDC SSO; Enterprise "SCIM and role-based access control", "Dedicated deployment option", "Deploy in your virtual private cloud (VPC)". v2 L115–116 and row L155 (Self-host "No") match. Devin/[S56] no longer appear at L200, L201, L234 or L275 (checked by reading those lines). |
| 3 | BLOCKING | closed | L197: "Numbering follows VISION.md v0.1 and R3 v4 (1 = platform/DevEx, 2 = engineering teams, 3 = B2B2B); v1 of this doc used the reverse order." §5 subsections reordered (L199, L204, L209). O1 L232 is platform/DevEx with the build-own pros [S98]–[S100] and the Coder/Ona/Agent HQ cons; O3 L241 is B2B2B with the no-demand cons; O4 L246 ("O3's multi-tenancy ... O1's single-org hardening") and the advisory preference L253 (O1 design centre, O2b funnel, O3 hypothesis) are consistent with the new numbering; per-audience verdicts L256–258 relabelled and unchanged in substance. Verdict L251 unchanged: O2a remains the only option with a BLOCKING con (L237); every O1/O3 con is ADVISORY, so the verdict still follows from BLOCKING items alone. |
| 4 | ADVISORY | closed | L55 quotes [S25] in full, including "Announcement:" and "Regularly scheduled updates will resume next week!"; the question is paraphrased as "whether the acquisition had fallen through" with the original "Did acquisition fall through?" quoted; source line L313 names the question post id 2120974877700083950. Matches what I read on the fxtwitter mirror in the v1 review. |
| 5 | ADVISORY | closed, with a correction to my v1 finding | L10 and L58 stamped "as of 2026-11-23". "Post-draft changes (as of 2026-11-25)" L61–64 cite [S104] (fetched: "Publish an artifact to share it with anyone who has the link"; comments "go to the agent through the chat box") and [S105] (fetched: "work on several repositories at once from within one workspace"; agents "can now add folders, clone repositories and create projects for you, after checking with you first"). L29 cites [S103]; the fetched 0.95.0 page's Misc section reads "Conductor now stores settings in the app instead of .conductor/settings.toml files. Your existing settings are imported automatically." The fetched 0.101.0 page has no settings note. My v1 finding attributed the move to 0.101.0; the author's correction (0.95.0, 2026-11-16) is right. L90 (multi-repo shipped), L207 (legacy files) and L271 (VISION handoff) updated as the log says. |
| 6 | ADVISORY | partially | Pricing: closed. [S80] fetched: Trial "$0 / 20 box-hours included", Starter "$19 / user / mo", Pro "$99", Max "$249", "Extra usage at $0.40/box-hour", Teams "Custom" with "SSO, SCIM, RBAC", "Audit logs and spend controls", "Dedicated resources & deployment"; L132 and row L166 match; boxes.dev removed from L266. Self-host: still open. The Review log says the page "now says 'Dedicated resources & deployment', not 'BYO cloud / VPC'", but the fetched page contains both: "BYO cloud / VPC" sits in the "Roll it out responsibly" block ("SSO / SAML / OIDC · SCIM provisioning · Role-based access · Audit logs · Spend limits · Concurrency limits · BYO cloud / VPC · Network allowlists"), and "Dedicated resources & deployment" in the Teams card. UNVERIFIED remains a fair label because no tier or mechanism is stated, but the cell should quote both phrases and the log row is factually wrong (new Finding 13). |
| 7 | ADVISORY | closed | [S84] fetched three ways. Text: Community "Run Claude Code, Codex, Cursor, and other AI coding agents". Rendered plan table (browser): "3rd-party AI agent compatibility (e.g., Claude, Codex)" has a check mark in Community, Premium and AI Premium; "Customizable branding" has a check mark in Premium and AI Premium and none in Community. L137, row L168 and L193 match. |
| 8 | ADVISORY | closed | [S34] fetched, "Platform restrictions" bullet: "repository cloning in Anthropic-hosted environments and pull request creation require GitHub. ... You can send a GitLab, Bitbucket, or other non-GitHub repository to a cloud session as a local bundle by setting CCR_FORCE_BUNDLE=1, but the session can't push results back to that remote." L103 is a close paraphrase. [S47] fetched: the Integrations line lists eleven partner guides, "AWS Lambda, Cloudflare, Namespace, Modal, Daytona, E2B, Vercel, Tensorlake, Coder, Superserve, and Render"; L109 is correct. My v1 count of ten came from the page's shorter "partner host" list, which omits Coder. |
| 9 | ADVISORY | closed | L212: "R3 v4 splits this audience into 3a/3b; the embedder sub-segment (3b) is evidenced indirectly by [S47][S101][S84] and remains LOW." Consistent with R3 v4 §A and VISION v0.1. |
| 10 | ADVISORY | closed | L272 BRIEF handoff reads "no open item"; I re-scanned BRIEF.md for names, handles and profile URLs: none. L284: "Conductor, now developed at Meta per [S22][S26] (deal terms UNVERIFIED)". |
| 11 | ADVISORY | closed | [S106] fetched: "0.0.16 July 18th, 2025" / "Terminal Improvements". [S107] fetched: "0.13.6 Sept 30th, 2025" / "Bedrock, Vertex, or any Anthropic compatible URL". [S108] fetched: "Support for GitHub enterprise login"; the page metadata carries datePublished "Nov 18th, 2025". L16, L27 and L30 match; L35 now cites [S103] for 0.95.0 agent-as-orchestrator, which the fetched page confirms ("Agents in local workspaces can now start and manage other agents"). |
| 12 | ADVISORY | closed | L98: "Stars, licences and dates as of 2026-11-23 (GitHub API; popularity, not usage)". L123: "624 community plugins (as of 2026-11-23)". Leaving the figures at their 11-23 values is acceptable once stamped. |

Closed 11 of 12 (all 3 BLOCKING); 1 ADVISORY partially closed.

### Sources added or changed in v2 (all fetched 2026-11-25)

| Source | Result | Note |
|---|---|---|
| [S102] docs.github.com about-third-party-coding-agents | S | public preview; enablement via account / org policies / enterprise AI controls "Agents" section; CodeQL + secret scanning; audit log; Actions minutes + AI credits |
| [S103] 0.95.0 | S | agents start/manage other agents and workspaces; settings moved into the app; Electron |
| [S104] 0.100.0 | S | artifact publishing by link; comments to the agent via chat |
| [S105] 0.101.0 | S | multi-repo workspaces; agents add folders / clone / create projects after asking; no settings note |
| [S106] 0.0.16 | S | July 18th, 2025 |
| [S107] 0.13.6 | S | Sept 30th, 2025; Bedrock / Vertex / Anthropic-compatible URL |
| [S108] 0.22.4 | S | GitHub enterprise login; Nov 18th, 2025 (page metadata) |
| [S26] (source line changed) | S | question post id and wording as verified in v1 |
| [S34] (wording changed) | S | Platform restrictions bullet quoted above |
| [S47] (wording changed) | S | eleven partner guides including Coder |
| [S55] (re-cited) | S | "Dedicated deployment option"; "Deploy in your virtual private cloud (VPC)" |
| [S56] (re-cited) | S | Cognition-hosted single-tenant VPC; PrivateLink / IPSec; brain in Cognition's cloud |
| [S80] (new claims) | P | pricing exact; both "BYO cloud / VPC" and "Dedicated resources & deployment" are on the page (Finding 6 / 13) |
| [S84] (new claims) | S | branding Premium and AI Premium only; agent list; confirmed from the rendered table |
| [S1] (unchanged; left open in v1) | S | page metadata: founded 2024, 8 employees, San Francisco — closes the v1 "not confirmed" note |

### Rule-5 scan (full file)

Searched v2 for @handles, profile URLs (`x.com/<user>`, `twitter.com/`, `linkedin`, `news.ycombinator.com/user`), "founder of", "co-founder <Name>" and "by <First> <Last>". The only hit is "@meta" inside the quoted bio (a company handle). X posts stay id-only; HN evidence stays comment-id-only; L18 names a product ("cmd"), not a person; the Series A customer list [S4] is not reproduced; the observability vendor at L78 and L188 stays anonymised. Clean. (One re-fetched source page exposes founder names in its metadata; they are not reproduced here or in R1.)

### New findings

**13. [ADVISORY] Review log row 6 misstates [S80].** The row says the page "now says 'Dedicated resources & deployment', not 'BYO cloud / VPC'"; the fetched page says both, in different blocks (see Finding 6 status). The Facts text is not wrong (the cell quotes a real phrase), but the log's stated reason for rejecting the finding is, and the log is part of the publishable record. Fix: row L166 Self-host → `UNVERIFIED (page lists "BYO cloud / VPC" among team rollout features and "Dedicated resources & deployment" for Teams)`; reword Review log row 6 accordingly.

### Final verdict (v2)

**APPROVE.** All three BLOCKING findings are closed against re-fetched primary sources; eight of nine ADVISORY findings are closed and one is partially closed with a one-cell fix; the single new finding (13) is ADVISORY. The Recommendations verdict still follows from BLOCKING items alone, the audience numbering now matches VISION v0.1 and R3 v4, and the rule-5 scan is clean.

### Learnings / mistakes (this run)

- The docs.github.com URL in my v1 Finding 1 returned 404; I had reconstructed the path instead of pasting the one I actually fetched. The author had to find the live page. Cite only URLs copied from a successful fetch.
- I attributed the settings-into-the-app change to 0.101.0; it shipped in 0.95.0. I had read the RSS feed, where adjacent items blur, instead of opening the per-release page — the exact discipline Finding 11 asked the author to adopt.
- I counted ten Cursor partner hosts from the first list on [S47]; the page has two lists and the Integrations list has eleven (adding Coder). Read the whole page before stating a count.
- I rated [S34] "GitHub required" as slightly strong in v1; the page's Platform restrictions bullet literally says "require GitHub" for Anthropic-hosted cloning and PR creation. I had read the intro, not the restrictions section. Search the page for the exact claim before downgrading it.
- What worked: reading Coder's rendered plan table in the browser and comparing SVG path signatures across rows resolved a tier-mark question that neither the text fetch nor `/pricing.md` could; reusable for JS-rendered comparison tables.

## Review: R1-market-landscape.md v2 (APPROVED v2, dated 2026-11-25), independent round 3

> **Lead note, 2026-11-29 (not the reviewer's text).** This round came from a teammate thread working on a brief issued on 2026-11-23, before this file became append-only. It was written at the top of the file, with the two earlier rounds demoted beneath it. The lead moved it here by script: the 37,491 bytes above this section are byte-identical to the last committed version, and the text below is the reviewer's, unchanged except that every heading is one level deeper. The header names the reviewer as Opus 5.5 and calls it a different model from the author. R1's author is also Opus 5.5 (see `README.md` in this folder), and the thread's record shows it did not run on the GPT-class model it was created for. This round is therefore supplementary and is not a cross-model review: R1's APPROVED v2 status rests on the two rounds above. All 12 findings are ADVISORY. The lead re-fetched the primary pages behind findings 1, 3 and 4 on 2026-11-29 and found the quoted text on each; findings 2 and 5 to 11 have not been re-checked by the lead. Finding 12 is fixed in the commit that adds this section. A v3 of R1 for findings 1 to 5 is queued behind the review of PLAN-000, because HLD-000 quotes R1's status.

> Reviewer: Opus 5.5, an independent review by a different model from the author. Date: 2026-11-29. Scope: BRIEF rules 1–9 and the Review protocol; VISION.md (APPROVED v2) depends on R1 §1, §3 and §5. Method: every one of S1–S101 was fetched except S34 and S65, plus S102 and S103. HN items went through the HN Algolia API, X posts through the api.fxtwitter.com mirror of the same post ids, and repo metadata through the GitHub API. Public `web_search` was down and DuckDuckGo returned a captcha, so new-entrant discovery relied on HN Algolia and on vendor sites named in sources. R1 was not edited and git was not run. Line numbers refer to R1 as it stood on 2026-11-29 (397 lines, 45,197 bytes).

### Verdict

**APPROVE.** None of the findings below is BLOCKING.

- **The Conductor reversal holds.** I re-verified it from primary sources: the 0.94.2 changelog [S27], the appended update on 0.93.0 [S22], the Wayback copy of the original timeline [S23], the live shutdown page [S28], the founder post and reply [S25][S26], and the RSS release cadence after the reversal [S3]. VISION.md's rewrite stands on solid ground.
- **The verdict follows from BLOCKING items alone.** Only O2a carries a BLOCKING con (L237), and L251 says so explicitly.
- **Sources hold up.** Of 101 sources spot-checked, 88 fully support their claims and 13 partially. None is contradicted. The partial ones are attribution slips, stale cells or omitted context.
- **The ADVISORY findings are real gaps.** None changes which options survive, but F1 to F5 should be fixed in a v3:
  - the Cursor→SpaceX acquisition and OpenAI's model wind-down;
  - Google Antigravity;
  - Coder Agent Relay;
  - boxes.dev "BYO cloud / VPC", flagged for the second time;
  - Vibe Kanban's self-hosting guide.

### Findings

1. **[ADVISORY, high priority] Cursor's change of control and OpenAI's model wind-down are missing.**
   - *Where:* §3a L109; table row L153; §4 L175; Analysis L218–L219; Open questions L264.
   - *Evidence:*
     - Cursor blog "Cursor is now a part of SpaceX" ("Cursor has officially been acquired by SpaceX", datePublished 2026-08-14), https://cursor.com/blog/joining-spacex .
     - OpenAI, "Our decision on Cursor following its acquisition by SpaceX", https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/ . OpenAI notified that it "intend[s] to wind down our contract providing OpenAI models to Cursor, with a proposed shutoff date of November 12, 2026". Then: "Update on November 12, 2026: We've temporarily extended Cursor's access to our models beyond November 12." The stated reason is ToS-compliance concern after the change of control.
     - The Cursor homepage now offers models from "OpenAI, Anthropic, Gemini, SpaceXAI, and Cursor". [S48] is now a merged consumer plan page.
     - The deal was first announced in SpaceX post https://x.com/i/status/2046713419978453374 (id-only form).
   - *Why it matters:*
     - Two of the products R1 profiles have changed owner: Conductor (to Meta, announced 2026-11-04 [S22][S24]) and Cursor (to SpaceX, 2026-08-14).
     - The OpenAI shutoff date is the same day as Conductor's reversal.
     - It is a primary-source precedent for the L264 question: a model vendor restricting a downstream tool's access after a change of control.
     - It strengthens two things already in R1: the O1/Audience 1 con "vendor loops stay vendor-hosted" [S47], and the case for cross-vendor adapters in the advisory preference.
     - It changes no BLOCKING item.
   - *Fix:*
     - Add a dated §3a bullet.
     - Set the Cursor row's maturity cell to "GA; acquired by SpaceX 2026-08-14; OpenAI model access on a temporary extension past 2026-11-12".
     - Cite the OpenAI statement under L264.
     - Add a consolidation clause to the "vendors are converging" bullet.
     - Hand off to R3 (ownership and vendor-access risk) and to R2 (model-access failover in adapters).
2. **[ADVISORY] Google Antigravity is missing as a vendor-native multi-agent manager.**
   - *Where:* §3a L110; §4 L175 ("Google [S50][S52]"); table §3 L148–L170.
   - *Evidence:* https://antigravity.google offers:
     - "Antigravity App: Your command center to manage multiple local agents in parallel. Group conversations into Projects, operate across multiple workspaces, and automate routine tasks with scheduled messages";
     - a CLI that can "manage background subagents";
     - an IDE "with the agent manager";
     - an SDK;
     - "Available at no charge".
   - R1 already lists Antigravity as an agent T3 Code drives (L157) but never profiles it. This is Google's closest product to a conductor, stronger evidence than experimental Gemini CLI worktrees [S50] or Jules [S52].
   - *Fix:* add a §3a bullet and a table row. Mark isolation, team features, licence and self-hosting UNVERIFIED where the site does not document them. Cite it at L175.
3. **[ADVISORY] Coder Agent Relay is missing, and it narrows the first "uncovered gap".**
   - *Where:* §3c L136; §5 Audience 1 L200–L201; Analysis gaps L221–L224; O5 L248–L249.
   - *Evidence:* [S82] says: "Agent Relay connects a supported cloud-hosted AI agent provider's hosted sessions to self-hosted Coder workspaces. The provider's orchestration and AI inference stay cloud-hosted. A worker process inside the workspace executes the agent's tool calls. Cursor Cloud Agents and Claude Code are the supported providers. Agent Relay is in beta."
   - Together with Coder Community (AGPL, free, "Run Claude Code, Codex, Cursor" [S84]) and the self-hosted Coder Agents loop [S83], this partly fills gap 1, "a self-hosted control plane that is cross-vendor and open in its core".
   - *Fix:*
     - Add Agent Relay to §3c and to the R2 handoff.
     - Restate gap 1 precisely, e.g. "the agent loop customer-side for every vendor, with an open core".
     - Note that gap 2 (gates and audit in the open edition; Coder puts governance in Premium [S84]) is now the sharper differentiator.
     - Consider lowering gap 1 from MED to LOW.
4. **[ADVISORY, carried over from round 2 Finding 13; second time flagged] boxes.dev "BYO cloud / VPC" is still omitted, and Review-log row 6 misstates the page.**
   - *Where:* table L166; §3b L132; Review log L408.
   - *Evidence:* [S80], fetched 2026-11-29, shows both:
     - the Teams plan card, which says "Dedicated resources & deployment";
     - a separate rollout-controls list: "SSO / SAML / OIDC, SCIM provisioning, Role-based access, Audit logs, Spend limits, Concurrency limits, BYO cloud / VPC, Network allowlists".
   - Row 6 says "the page now says 'Dedicated resources & deployment', not 'BYO cloud / VPC'". As of this fetch that is wrong.
   - *Fix:*
     - Set the self-hostable cell to "Claimed: 'BYO cloud / VPC' (rollout list) and 'Dedicated resources & deployment' (Teams); vendor claims, mechanics UNVERIFIED".
     - Add the same to L132.
     - Correct row 6.
5. **[ADVISORY] The Vibe Kanban "Local only" and "Removed" cells may be stale or overstated.**
   - *Where:* §3b L127; table L163.
   - *Evidence:*
     - The README [S74], fetched 2026-11-29, opens with "Vibe Kanban is sunsetting." It still has a "Self-Hosting" section: "Want to host your own Vibe Kanban Cloud instance? See our self-hosting guide".
     - It documents `VK_SHARED_API_BASE`, "Base URL for the remote/cloud API used by the local desktop app".
     - It describes planning "either privately or with your team".
     - [S75] says hosted remote services would be removed after 30 days and the app would become "fully local".
   - *Fix:*
     - Team features: "hosted team features removed [S75]; self-hosted cloud instance documented in README [S74] (current status UNVERIFIED)".
     - Self-hostable: "Yes (local); cloud instance per README, UNVERIFIED".
     - L127: add the README's "sunsetting" banner.
6. **[ADVISORY] The HIGH confidence on "the local conductor is commoditised" partly rests on unverifiable evidence.**
   - *Where:* Analysis L217, which cites "a public rebuild in 3 days [S31]".
   - *Evidence:* [S31] is a Show HN post with 2 points and 2 comments, and its linked repository returned HTTP 404 on 2026-11-29. §2 discloses the 404, yet the Analysis still counts the post as evidence.
   - HIGH survives on the other reasons (20+ OSS tools in §3b; two shutdowns [S75][S76]).
   - *Fix:* drop [S31] from the reason clause, or mark it "(self-reported, repo unavailable; UNVERIFIED)".
7. **[ADVISORY] O3's pro and the §4 B2B2B bullet ignore supply-side evidence that conductors are already embeddable.**
   - *Where:* O3 pros L242 ("little direct competition in an embeddable conductor"); §4 L192–L193.
   - *Evidence:*
     - T3 Code's site says "Fork the whole thing" and "Self-host it or distribute it as your own" [S62], under MIT [S61].
     - Paseo ships a TS SDK and MCP [S67].
     - Conductor exposes a REST API and an MCP server [S20].
     - Coder Premium sells "Customizable branding" [S84].
   - This is not buyer evidence, so the LOW verdict on Audience 3 stands. It is competition evidence against O3's only differentiating pro.
   - *Fix:*
     - Reword the pro to "few documented embedders; MIT/Apache conductors (T3 Code, Paseo) can already be forked and white-labelled".
     - Add T3 Code's line to §4 B2B2B as a supply-side signal.
8. **[ADVISORY] O2a's BLOCKING label is defensible but borderline under rule 4.**
   - *Where:* O2a, L235–L237.
   - Rule 4 reserves BLOCKING for "cannot work (a violated invariant, physics)". "The premise is false" fits for the literal wedge of stranded users.
   - R1 itself records, however, that early movers had already left (L237) and that trust is damaged (L284). A residual pitch to "users wary of Conductor's new owner" therefore still exists.
   - *Fix:* add one clause under O2a saying that this residual pitch is absorbed by O2b, so the elimination removes no viable option.
9. **[ADVISORY] Attribution and currency nits, each a one-line fix:**
   - L39: "isolated microVM" cites [S17][S18], but neither page says "microVM"; the word comes from [S15]. Add [S15].
   - L45: "requires Pro" cites [S20], which does not say it; [S14] does ("Available to all Pro users"). Add [S14].
   - L105: per [S37], PR Steward and Claude Approvals are public beta while Code Review is GA. Add "(beta)".
   - L110: Jules "in a cloud VM". The cited page [S52] says "experimental coding agent" and mentions GitHub, but I did not find "cloud VM" on it. Cite a page that says so or drop the phrase.
   - L157: T3 Code "75k★". Round 2 saw 79.8k on 2026-11-25 and the GitHub API showed 83.8k on 2026-11-29, so 75k looks low even for 11-23. Use the API value with its date.
   - L130 / [S79]: `github.com/bestboyhq/malini` now redirects to another owner. Update the URL.
   - L161: Paradev self-host "cloud UNVERIFIED". [S71] says code runs "On your machine" and "cloud sync covers account and organization metadata only"; cloud workspaces are vendor-hosted, with no self-hosted cloud documented. "Local yes; cloud not documented" is more precise.
   - L51 pricing is the 2026-09-29 snapshot. The live Cloud FAQ [S17] says there is no extra cloud-workspace fee "right now" and usage-based pricing is planned. One bullet helps R3.
   - L19 / [S6]: the homepage title is now "Run a team of coding agents in the cloud", while the YC profile [S1] still says "on your Mac". This is worth a line as evidence of Conductor's repositioning toward cloud and teams, which bears on O2b.
   - "Muse Code" appears as a supported agent or plan in the T3 Code README [S61] and on Superconductor's pricing page [S81]. R1 never identifies it. Its identity is UNVERIFIED by me; check whether it is relevant to the Conductor/Meta picture.
10. **[ADVISORY] Some company self-reports are stated as bare facts.**
    - *Where:* L185 (Stripe, "over 1,000 PRs merged per week"); L187 (Spotify, "1,500+ merged PRs"); table L156 (Factory, "Enterprise on-prem options", a pricing-page claim).
    - *Fix:* prefix "reports" or "claims", matching how L19 and L121 already treat vendor numbers.
11. **[ADVISORY, rule 5] R1's body is publishable; one URL to note.**
    - There is no maintainer name, employer or internal URL.
    - X posts are cited by id-only URLs.
    - None of these are reproduced: the Conductor founders, the acqui-hired founder (named on [S5]), investors' partner names (on [S4]), the Vibe Kanban founders (on [S75]), Ona speakers (on [S86]) and HN usernames.
    - Residual: the first URL in [S79] (Termic) has an individual's GitHub username as its owner path, and so do the Paseo copyright line and the S31 repo, though neither of those is reproduced in R1. Termic's URL is a necessary citation for a third-party project, so it is acceptable. Flagged as instructed; no change is required unless the maintainer wants owner-neutral citations.
12. **[ADVISORY, handoff to the lead; not R1's file]** `docs/research/README.md` still lists R1 as "DRAFT v1 (in review)" and R2 as "in progress", but R1's header says APPROVED v2. Update the index.

**Reasoning checks (rule 3 and rule 4) with no further finding:**
- The verdict L251 is derived from BLOCKING items only, and the advisory preference is explicitly labelled overrulable.
- The per-audience MED, MED and LOW labels each carry a one-clause reason that matches the evidence.
- UNVERIFIED appears wherever needed: Cloud read-only or deletion and the sign-up status (L59, L262); Claude tiers; Orca, Paseo Hub and Emdash pricing; Ona; what Daytona's archived repo means; the Meta deal terms.
- Vendor claims are labelled at L19 ("Trusted by 100k+"), L17 ("claims 10x"), L121 ("claims 500,000") and L162 (Emdash "Claimed"). The remaining unlabelled ones are listed in F10.
- §1 covers every element the R1 task asks for on Conductor: features, pricing, API, cloud and timeline.
- §2 covers migration destinations and what users miss, with 16 HN comment ids that I verified verbatim, and it separates founder-posted alternatives.
- From the lead's checklist, every named alternative is present except Antigravity (F2).
- The section on teams that build their own (§4) and the evidence per audience (§5) are adequate.

### Source spot-check table

101 sources checked: 88 yes, 13 partial, 0 no. No dead primary link except the repo linked from S31 (404). Fetched 2026-11-29 unless noted; star counts come from the GitHub API on 2026-11-29.

| Source | URL | Supported? | Note |
|---|---|---|---|
| S1 | https://www.ycombinator.com/companies/conductor | yes | YC profile: "isolated copy of your codebase", three cloned directories, "It's free—we use your existing Claude Code login". |
| S2 | https://news.ycombinator.com/item?id=44594584 | yes | Show HN 2025-07-17, 228 points / 115 comments (HN API). |
| S3 | https://www.conductor.build/changelog (+1 more) | yes | RSS: 0.94.2 dated 2026-11-13; 0.95.0, 0.95.1, 0.96.0, 0.97.0, 0.98.0, 0.99.0 = 6 releases (11-16 to 11-23), then 0.100.0 and 0.101.0. Count correct. |
| S4 | https://www.conductor.build/blog/series-a | yes | Dated March 30, 2026: $22m, Spark and Matrix, "10x since January" (vendor claim, R1 says "claims"), "from your phone to your VPC". The page names individual investors and the founders; R1 does not reproduce them. |
| S5 | https://www.conductor.build/blog/cmd-joins-conductor | yes | Dated 2026-04-02. Names the acqui-hired founder; R1 correctly leaves him unnamed. |
| S6 | https://www.conductor.build | yes | "Trusted by 100k+ builders" is in the raw HTML; R1 labels it a vendor claim. The page title is now "Run a team of coding agents in the cloud". |
| S7 | https://docs.conductor.build | yes | Exact quote. |
| S8 | https://www.conductor.build/docs/faq | yes | "Agents run directly on your system without sandboxing"; supports the "no sandbox" cell. |
| S9 | https://docs.conductor.build/workflow | yes | "workspace is the unit of delegation", Review action and Checks tab. |
| S10 | https://www.conductor.build/changelog/0.18.0-codex | yes | 0.18.0 dated Oct 31st, 2025. |
| S11 | https://www.conductor.build/changelog/0.63.0-cursor-support-dispatcher | yes | 0.63.0 published June 8; Cursor Composer requires a Cursor API key. |
| S12 | https://www.conductor.build/changelog/0.69.0-opencode | yes | 0.69.0 published June 23. |
| S13 | https://www.conductor.build/blog/claude-subscription-update | yes | May 13, then June 15 "delayed indefinitely"; uses the Claude Agent SDK. |
| S14 | https://www.conductor.build/changelog/0.77.0-early-access-multiplayer-api-background-tasks-performance | yes | Multiplayer cloud alpha + API alpha, "Available to all Pro users" (the actual source of L45's "requires Pro"). |
| S15 | https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud | yes | microVMs; keeps working with the laptop closed; API users built "mobile apps, UI clients, and internal tools, like Slackbots". |
| S16 | https://www.conductor.build/changelog/0.85.0-sections-routines-and-a-new-model-picker | yes | Routines on a schedule or from a GitHub action, cloud only (Pro/Team); private workspaces. |
| S17 | https://www.conductor.build/docs/cloud/faq | partial | 8 vCPU / 16 GB / 32 GB NVMe, Vercel us-east-1, "built in close collaboration with Vercel", GitLab/Bitbucket "Not yet", self-hosted cloud "we are building" for Enterprise: all yes. "microVM" does not appear on this page (it comes from S15). The page also says there is no extra cloud fee "right now" and usage-based pricing is planned; R1 does not use this. |
| S18 | https://www.conductor.build/docs/cloud/cloud-computer | yes | Up to 50 GitHub repos; other hosts not yet; builds, env and secrets. |
| S19 | http://web.archive.org/web/20260929175413/https://www.conductor.build/pricing | yes | Archived 2026-09-29: Free $0, Pro $50/mo (up to 5 Pro users, API, mobile), Teams $60/mo/user (invite-only), Enterprise (DPA, SAML SSO, SCIM, SLA), SOC 2 Type II. |
| S20 | https://docs.conductor.build/api | partial | v0, OpenAPI, beta, bearer key, sleep/unarchive/cancel/attachments, read-only POST /v0/sql over session_transcripts_view, routine webhooks, MCP server: yes. "Requires Pro" is not on this page (see S14). |
| S21 | https://www.conductor.build/docs/cloud/collaboration | yes | Shared workspaces, presence, follow, reassign. |
| S22 | https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta | yes | Original wind-down (Cloud read-only Nov 13, shut Nov 20, local fixes into early 2027) plus the appended "Update: Conductor isn't shutting down. Conductor is back." |
| S23 | http://web.archive.org/web/20261106225120/https://www.conductor.build/announcement | yes | Wayback 2026-11-06: Nov 4 no sign-ups; Nov 13 read-only + refunds; Nov 20 "We begin deleting Conductor Cloud user data". |
| S24 | https://news.ycombinator.com/item?id=50369503 | yes | HN "Conductor is joining Meta", 2026-11-04, 222 points / 228 comments. 16 comment ids checked verbatim, all supported: 50370357, 50376205, 50372452, 50371064, 50372547, 50373171, 50377383, 50374304, 50370861, 50374718, 50377216, 50371914, 50371521, 50372338, 50371655, 50478312. Commenter bias is disclosed where relevant (50372338 Orca, 50371655 Paradev); 50370357's author also says they are building a competing tool. |
| S25 | https://x.com/i/status/2120973052024598620 | yes | Read via the api.fxtwitter.com mirror of the id: exact text, posted 2026-11-12 20:12 UTC; author bio "Conducting @meta". |
| S26 | https://x.com/i/status/2120975128158945374 | yes | Reply "nope, we're doing it here at Meta!!" to post 2120974877700083950, whose text is "Did acquisition fall through?". |
| S27 | https://www.conductor.build/changelog/0.94.2-conductor-is-back | yes | 0.94.2 (2026-11-13): "Conductor isn't shutting down. It's back, and we're building again." |
| S28 | https://www.conductor.build/announcement | yes | The live shutdown page now says "Plans have changed! We'll still be developing Conductor."; the timeline is removed. |
| S29 | https://news.ycombinator.com/item?id=50473888 | yes | HN "Announcement: Conductor Is Back", 2026-11-12, 37 points / 21 comments. R1 cites the id only; the item links to a personal X handle, which R1 rightly does not reproduce. |
| S30 | https://docs.paradev.com/migrate-from-conductor | yes | Adopts Conductor worktrees in place; maps conductor.json and .conductor/settings.toml to .paradev/config.json; maps CONDUCTOR_* variables; points Cloud, iOS and API to Paradev equivalents. |
| S31 | https://news.ycombinator.com/item?id=50407925 | partial | The HN post exists (2026-11-07, 2 points / 2 comments), but its linked repo returned HTTP 404 on 2026-11-29. "3 days, $170" is an unverifiable self-report, yet the Analysis uses it as HIGH-confidence evidence (F6). |
| S32 | https://code.claude.com/docs/en/worktrees | yes | --worktree. |
| S33 | https://code.claude.com/docs/en/agent-teams | yes | Agent teams are experimental (CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS). |
| S35 | https://code.claude.com/docs/en/self-hosted-environments | yes | Runners on your own infra with an Anthropic control plane; "public beta for Team and Enterprise"; GitHub/GHES. |
| S36 | https://code.claude.com/docs/en/desktop | yes | Parallel sessions, diff/CI, local/cloud/SSH; "check on, message, or archive your other sessions". |
| S37 | https://code.claude.com/docs/en/claude-ship | partial | Code Review is GA, but PR Steward and Claude Approvals are public beta; R1 L105 omits the beta status. |
| S38 | https://code.claude.com/docs/en/common-workflows | yes | Routines. |
| S39 | https://github.com/anthropics/claude-code | yes | GitHub API licence null (no OSS licence). |
| S40 | https://developers.openai.com/codex/cloud | yes | GitHub or GitLab; own workspace per task. |
| S41 | https://developers.openai.com/codex/cloud/environments | yes | Internet off by default; secrets removed before the agent phase. |
| S42 | https://developers.openai.com/codex/app/worktrees | yes | Worktrees; mobile controls a connected computer. |
| S43 | https://developers.openai.com/codex/enterprise | yes | Enterprise managed configuration. |
| S44 | https://developers.openai.com/codex/pricing | yes | Included in ChatGPT plans. |
| S45 | https://github.com/openai/codex | yes | Apache-2.0. |
| S46 | https://cursor.com/docs/cloud-agent | yes | Isolated VMs, "as many agents as you want in parallel", multi-repo; Slack, Linear, GitHub, Bitbucket, API and iOS entry points. |
| S47 | https://cursor.com/docs/cloud-agent/self-hosted | yes | "Cursor runs the agent loop, inference, and planning. Your worker performs file edits and terminal commands"; eleven partner guides including Coder. |
| S48 | https://cursor.com/pricing | partial | The page is now a SpaceX/X-merged plan page (Free / Plus / Premium / Super / Ultra consumer tiers; Teams per-user; Enterprise SCIM and audit logs). The "Team/Enterprise" cell is still roughly true, but the ownership context is missing (F1). |
| S49 | https://geminicli.com/docs/core/subagents | yes | The Gemini CLI subagents page exists. |
| S50 | https://geminicli.com/docs/cli/git-worktrees | yes | Worktrees are experimental. |
| S51 | https://github.com/google-gemini/gemini-cli | yes | Apache-2.0. |
| S52 | https://jules.google/docs | partial | Says "experimental coding agent" and GitHub; "in a cloud VM" was not found on this page. |
| S53 | https://github.blog/news-insights/company-news/welcome-home-agents/ | yes | "mission control"; Anthropic, OpenAI, Google, Cognition and xAI agents "over the coming months". |
| S54 | https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent | yes | Three environments; the Actions-based one supports self-hosted runners and the cloud sandbox does not. |
| S55 | https://devin.ai/pricing | yes | Teams "$80 per month", up to 100 members, multiplayer, SAML/OIDC SSO; Enterprise SCIM/RBAC, "Deploy in your VPC". The page now also lists Pro $20 and Max $200, and SpaceXAI models. |
| S56 | https://docs.devin.ai/enterprise/vpc/overview | yes | Single-tenant VPC hosted by Cognition via PrivateLink/IPSec; the "brain" stays in Cognition's cloud. R1's "vendor-hosted" nuance is correct. |
| S57 | https://factory.ai/pricing | yes | BYO inference; Team up to 10 seats; audit logging; "On-premise deployment options" (vendor claim); sub-organizations. |
| S58 | https://docs.factory.ai/web/getting-started/overview | yes | Local machine plus Factory-managed cloud computers; Workstreams. |
| S59 | https://github.com/anomalyco/opencode | yes | MIT; 230.0k★ on 2026-11-29 (R1: 228,834 on 11-23). |
| S60 | https://github.com/OpenHands/OpenHands | yes | MIT; 94.6k★. |
| S61 | https://github.com/pingdotgg/t3code | partial | MIT; created 2026-02-08; README lists the agents. 83.8k★ on 11-29, while round 2 saw 79.8k on 11-25, so R1's "75k★" looks low even for 11-23. |
| S62 | https://t3.codes | yes | "open-source control plane for coding agents", "Fork the whole thing", and a tongue-in-cheek "Tolerated by over 500,000 devs" (R1: "claims"). The page also says "Self-host it or distribute it as your own"; R1 does not use this (F7). |
| S63 | https://github.com/stablyai/orca | yes | MIT; 145k★; created 2026-03-17. |
| S64 | https://www.onorca.dev | yes | Slack, Linear and GitHub bots; iOS/Android; own machines; 25+ agents. |
| S66 | https://github.com/getpaseo/paseo | yes | GitHub reports NOASSERTION, but the LICENSE file says Apache-2.0 except third-party components, so R1's Apache-2.0 holds. 26.3k★; created 2025-10. |
| S67 | https://paseo.sh | yes | Hub "Teams and triggers"; MCP, CLI and TS SDK; "+35 more" providers. |
| S68 | https://github.com/herdrdev/herdr | yes | Apache-2.0; 53.5k★; created 2026-03-27. |
| S69 | https://herdr.dev | yes | SSH/Tailscale; "No account". |
| S70 | https://github.com/ParadevAI/Paradev | yes | MIT; 16.9k★; created 2025-10. |
| S71 | https://paradev.com/pricing | yes | $0 / $20 / $60 / $200 per user; Team 150 h/seat; Enterprise SAML/SCIM/audit/SOC 2. The FAQ adds that code runs "On your machine" and "cloud sync covers account and organization metadata only" (see F9 on the self-host cell). |
| S72 | https://github.com/generalaction/emdash | yes | Apache-2.0; 6.3k★; "Emdash Classic". |
| S73 | https://emdash.sh | yes | Own infra or Emdash cloud; ACP; SSO, roles and spend limits; Classic gets fixes while new development goes into 2.0. |
| S74 | https://github.com/BloopAI/vibe-kanban | partial | The README opens with "Vibe Kanban is sunsetting" but still has "Self-Hosting: Want to host your own Vibe Kanban Cloud instance? See our self-hosting guide" and a remote/cloud API base variable. This conflicts with "Local only" / "Removed" (F5). |
| S75 | http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown | yes | Exact quote; remote services removed after 30 days, then "fully local"; a community-maintained roadmap is promised. The post is signed with founders' first names; R1 does not reproduce them. |
| S76 | https://github.com/terragon-labs/terragon-oss | partial | Repo exists, Apache-2.0, 263★, created 2026-01-16 (consistent with a snapshot released at shutdown). I did not re-read the shutdown text. |
| S77 | https://github.com/stravu/crystal | yes | Crystal is deprecated and points to Nimbalyst. |
| S78 | https://github.com/smtg-ai/claude-squad | yes | tmux + worktree; AGPL-3.0; 8.9k★. |
| S79 | https://github.com/simion/termic (+6 more) | partial | Two of the seven URLs were checked. Termic exists ("Open-source Conductor.build alternative", AGPL, 342★). malini now redirects to a different owner. The Termic URL's owner path is an individual's GitHub username (F11). |
| S80 | https://boxes.dev | partial | Pricing, triggers and Teams features are correct. The page also lists "BYO cloud / VPC" in its rollout-controls list, which R1 L166 omits and Review-log row 6 says is absent (F4). |
| S81 | https://superconductor.com/pricing | yes | 100 credits per 1 vCPU/2 GB hour; "never charged per seat"; 4 / 40 / unlimited members; 8 key types (Anthropic, OpenAI, Amp, Cursor, Factory, OpenCode, OpenRouter, Grok); $25 per 10,000 credits. |
| S82 | https://coder.com/docs/ai-coder | partial | Coder Agents' loop runs in the self-hosted control plane, and AI Governance comes with Premium: yes. The page also documents Agent Relay (beta), which brokers Cursor Cloud Agents and Claude Code hosted sessions into self-hosted Coder workspaces; R1 omits it (F3). |
| S83 | https://coder.com/docs/ai-coder/tasks | yes | Its own agent ("not a wrapper around Claude Code or Codex"), any LLM provider. The URL now renders the Coder Agents page. |
| S84 | https://coder.com/pricing | yes | Community is free ("Run Claude Code, Codex, Cursor"); Premium is priced annually per user and "Includes AI Governance". |
| S85 | https://github.com/coder/coder | yes | AGPL-3.0; 17.5k★. |
| S86 | https://ona.com | yes | "Enterprise software factory"; summit talks from the listed companies. The page shows speakers' personal names; R1 does not reproduce them. |
| S87 | https://github.com/dagger/container-use | yes | Apache-2.0; active. |
| S88 | https://github.com/coder/agentapi | yes | Archived. |
| S89 | https://github.com/langchain-ai/open-swe | yes | MIT; active. |
| S90 | https://github.com/vercel-labs/coding-agent-template | yes | The template exists (licence NOASSERTION). |
| S91 | https://github.com/e2b-dev/E2B | yes | E2B sandbox SDK. |
| S92 | https://github.com/daytonaio/daytona | yes | Archived; last push 2026-07-24. |
| S93 | https://github.com/Netflix/conductor | yes | Archived; last push 2023-12-22. |
| S94 | https://github.com/conductor-oss/conductor | yes | "event driven agentic workflow engine"; Apache-2.0. |
| S95 | https://orkes.io | yes | "Agentic Workflow Platform"; RBAC; audit logs. |
| S96 | https://temporal.io/solutions/ai | yes | "orchestrator for AI applications"; Durable Execution. |
| S97 | https://github.com/temporalio/temporal | yes | MIT. |
| S98 | https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents | yes | Homegrown, unattended, Slack to PR, more than 1,000 PRs merged per week (a company self-report, F10). I did not re-read the Ruby/Sorbet reason; round 1 confirmed it. |
| S99 | https://builders.ramp.com/post/why-we-built-our-background-agent | partial | Only the title is retrievable (the page is JS-rendered), as R1 discloses. |
| S100 | https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1 | yes | 1,500+ merged PRs (self-report); Fleet Management. |
| S101 | https://linear.app/developers/agents | yes | Agents behave like workspace users; "distribution to other organizations". |
| S102 | https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents | yes | Third-party agents in public preview; org policies and enterprise AI controls; Actions minutes + AI credits. |
| S103 | https://www.conductor.build/changelog/0.95.0-agents-that-manage-your-local-workspaces | yes | "Conductor now stores settings in the app instead of .conductor/settings.toml files. Your existing settings are imported automatically"; agents start and manage other agents. |

### What is strong

Keep these in any revision:

- **The reversal is handled the way the BRIEF asks.**
  - Each event is dated and quoted, then triangulated across the changelog with its appended update, the archived and live shutdown page, the founder post and reply (id-only URLs, via a mirror), and the release cadence afterwards.
  - The facts that could not be confirmed (read-only, deletion, sign-ups) stay UNVERIFIED and appear in Open questions instead of being assumed (L59, L262).
- **Options analysis is disciplined.** Exactly one option is eliminated, by a fact. The verdict line states that it derives from BLOCKING items alone. Every remaining con is ADVISORY, including the honest "absence of evidence, so ADVISORY not BLOCKING" on O5.
- **Customer-side execution is described with care.** "Execution only" is kept distinct from the control plane for each of these, and each matches its source: Claude runners [S35], Cursor workers where "Cursor runs the agent loop" [S47], Agent HQ self-hosted runners [S54], and Devin's single tenant, which is vendor-hosted despite "Deploy in your VPC" [S55][S56].
- **HN evidence is used carefully.** All 16 sampled comment ids say what R1 says. Founder-posted alternatives are separated out as weak evidence, and commenter bias is noted.
- **Superseded facts are caught.** Settings moved into the app in 0.95.0 [S103], while Paradev's importer still targets the legacy files [S30]. This is a concrete design input for VISION's onboarding promise.
- **Categories are clear.** Workflow engines are treated as a substrate rather than competitors, the "Conductor" name collision is documented, and Daytona and agentapi are recorded as archived.
- **Limits are stated honestly.** The doc says Reddit and X were not collected and search was degraded, and it treats absence of evidence as weak.
- **Rule-5 hygiene** is good throughout, even though the source pages themselves expose several personal names.

## Re-check of v3 (DRAFT v3, 2026-11-29)

Reviewer: GPT-6.2 Sol. Opus 5.5 authored R1 v2 and v3; Fable 5.1 wrote review rounds 1 and 2; Opus 5.5 wrote round 3, which is supplementary. This is the independent cross-model re-check of v3.

### Verdict

**REVISE.** Keep v2 approved. v3 documents useful changes, but the first gap draws an unsupported conclusion from Coder and overlooks documented Paseo Hub coverage; the T3 Code quotation splices separate elements; and several changed claims or Facts bullets still need correction. This verdict does not alter R1's recommendation logic: the options analysis has exactly one `[BLOCKING]` con, on O2a. Historical review tags and explanatory uses of the word are not additional option cons.

### Findings and exact fixes

1. **[BLOCKING — rules 1 and 3] Gap 1 confuses a native agent, workspace hosting and cross-vendor orchestration, and overlooks Paseo Hub.** At L259, [S83][S84] support a customer-hosted loop and API for **Coder's own** agent; the HTML comparison checks the Coder Agents API for Community, Premium and AI Premium, and the licensing docs confirm a deployment-wide cap of five concurrent Coder Agents on Community and Premium. Running third-party CLIs in Coder workspaces is not the Coder Agents API orchestrating those CLIs. [S82][S112] show that beta Relay needs Premium **and** Anthropic Team/Enterprise or Cursor Enterprise, leaves each provider's orchestration and inference in its cloud, and places only tool execution in the workspace. Neither Coder path proves the case for LOW on the full conjunction. More decisively, Paseo's Apache-2.0 Hub is self-hostable and launches several vendors' locally installed agents on customer-run daemons while sharing run history with a team ([S66][S67], https://paseo.sh/hub and https://paseo.sh/docs/hub/concepts). [S61] also describes a local cross-vendor server, including a Claude-to-Codex handoff. Loop location is not inference location. The standalone gap as worded is not evidenced; retain **MED for the combined governed workflow**, not for bare self-hosting, cross-vendor dispatch, or every provider's inference. Paseo's per-repo trigger YAML, run history and permissions are real overlap, not evidence of declarative candidate-change gates plus audit for the full team workflow. The v3 sentence is not the same claim as any of the three citations: VISION separates the broad first clause; PRD and HLD already combine it with open-edition policy/gates and audit and do not require each loop to be customer-side.

   Replace L258 “**Gaps that remain uncovered**” and L259 “a self-hosted control plane, open in its core” with these two lines; leave L260–261 unchanged:

   ```markdown
   - **Coverage and remaining gaps** (as of 2026-11-29; MED for the remaining gaps, inferred from the documented feature coverage in §3):
     - open, self-hosted cross-vendor orchestration with customer-side agent loops is documented for event-triggered runs in Paseo Hub [S66][S67]; the remaining gap is the combined team workflow with the open-edition change gates and audit below (MED, because Paseo Hub documents shared triggers and run history, while Coder puts AI governance in Premium [S67][S82][S84]);
   ```

   To put that evidence in Facts, insert after L144 “Paseo: desktop, mobile and remote-machine daemon”:

   ```markdown
   - As of 2026-11-29, Paseo documents a self-hostable Apache-2.0 Hub with team access to shared triggers and run history [S67].
   - As of 2026-11-29, Paseo Hub dispatches event-triggered runs to providers such as Claude Code, Codex and OpenCode on customer-run daemons [S67].
   ```

   Replace L191 “| Paseo [S66][S67]” as follows, and L304 “What are the prices for Coder Premium” with the next literal line. These are the Hub prices, not daemon or inference prices.

   ```markdown
   | Paseo [S66][S67] | Daemon on own machines | Claude Code, Codex, OpenCode and other providers | Paseo Hub teams + triggers | Yes: daemon and Hub | Apache-2.0 | Hub: self-hosted free; hosted Free $0 or Pro $15/seat/month (as of 2026-11-29) | 25k★, since 2025-10 |
   - What are the prices for Coder Premium AI governance, Ona, Orca and Emdash? These were not retrieved.
   ```

   Replace the S67 source line opening “- [S67] https://paseo.sh” with:

   ```markdown
   - [S67] https://paseo.sh ; Hub architecture and pricing: https://paseo.sh/hub ; event dispatch and team history: https://paseo.sh/docs/hub/concepts
   ```

   Replace the v3 review-log row L478 opening “| 3 | ADVISORY | Applied in part.” with:

   ```markdown
   | 3 | ADVISORY | Added the native Coder Agents and Agent Relay distinctions, provider requirements and R2 handoff [S82][S83][S84][S112]. Paseo Hub documents an open self-hosted dispatcher for customer-side agents from several vendors [S66][S67]. The combined team workflow with open-edition gates and audit remains MED; gaps 2 and 3 are unchanged. | §3b; §3c; Analysis; Handoffs; Sources |
   ```

   Replace L310 “**VISION.md (maintainer), new in v3:**”, L327 “**docs/design/PRD-000-platform.md (owner):**” and L328 “**docs/design/HLD-000-platform-overview.md (owner):**”, respectively, with:

   ```markdown
   - **VISION.md (maintainer), new in v3:** the thesis should not list a self-hosted cross-vendor control plane open in its core as a standalone gap: Paseo Hub already documents this for event-triggered runs [S66][S67]. Keep MED for the combined team workflow with open-edition per-repo gates and audit and for the headless-API gap (R1 Analysis; R3 §C).
   - **docs/design/PRD-000-platform.md (owner):** keep MED for the combined unmet job, not for self-hosted cross-vendor orchestration on its own. Paseo Hub already documents shared triggers and run history [S66][S67]; the differentiator is auditable per-repo policy and change gates in the open edition (R1 Analysis).
   - **docs/design/HLD-000-platform-overview.md (owner):** keep MED for the combined team-control-plane, gates and audit claim. The preceding competitor summary should note that Paseo Hub documents self-hosted, cross-vendor dispatch [S66][S67]. Keep the v2 input references until a replacement R1 is approved.
   ```

   Insert after the R3 handoff beginning “ownership and vendor-access risk”:

   ```markdown
     - R3 §C quotes the older gap as a standalone self-hosted, open-core cross-vendor control plane; Paseo Hub documents that coverage for event-triggered runs [S66][S67]. Restate the MED hypothesis as the combined team workflow with open-edition gates and audit (R1 Analysis).
   ```

2. **[BLOCKING — rule 1, literal quotation] The T3 Code redistribution quote joins separate elements.** At L228 and L484, [S62] has the full redistribution sentence in a list item, then a distinct badge containing `MIT licensed`, adjacent to a star count. There is no single quotation joining them; compressed HTML (90,756 B) and independent raw fetch (90,837 B including wrapper) agree. Replace L228 “Supply side, not buyer evidence” and the v3 row L484 “| 7 | ADVISORY | Applied, with wording” with these respective replacements:

   ```markdown
   - Supply side, not buyer evidence (as of 2026-11-29): T3 Code's site says "Ship your own build. Self-host it or distribute it as your own." [S62]
   - The same page labels T3 Code "MIT licensed" (as of 2026-11-29) [S62].
   ```

   ```markdown
   | 7 | ADVISORY | Applied. §4 separates supply-side signals from buyer evidence: T3 Code invites redistribution [S62], Paseo has an SDK and MCP [S67], and Conductor has an API and MCP server [S20]. Coder's Premium branding was already listed [S84]. O3 now distinguishes composability from a packaged product sold for embedding; the Audience 3 verdict and option labels are unchanged. | §4; Recommendations O3; Sources |
   ```

3. **[BLOCKING — rules 1 and 3] L255 borrows HIGH confidence for an unsupported industry trend.** Two named acquisitions support two events, not a market-wide ownership trend; the model-access notice is a distinct event, not evidence of feature convergence. [S109] proves Cursor announced the completed deal on 2026-08-14, not a separately established legal close date. S1 marks Conductor Acquired; [S22][S28] say it is joining Meta. Use facts and qualify the date. Replace “**Vendors are converging on the same feature set.**” with:

   ```markdown
   - **Vendor surfaces overlap.** Confidence HIGH, because Claude, Codex and Cursor document parallel work in isolated workspaces [S36][S42][S46], while Claude, Codex and Factory document review surfaces [S36][S40][S58]. One HN commenter called Conductor "no different from Claude Code Desktop" (50374171 [S24]).
   - 2026-11-04: Conductor announced it was joining Meta [S22].
   - 2026-08-14: Cursor announced that SpaceX had acquired it [S109].
   - 2026-08-28: OpenAI announced that it had notified SpaceX of its intention to wind down the Cursor model contract [S110].
   ```

   In L184 “| Cursor Cloud Agents” replace the Maturity cell only with `Shipping; Cursor announced its acquisition by SpaceX on 2026-08-14; OpenAI publicly reported a temporary model-access extension past 2026-11-12 (as of 2026-11-29)`. This keeps availability, the completed acquisition and the disclosed extension, without inferring an actual shutoff date, a legal close date, or an all-features GA label. In L326 “ownership and vendor-access risk” replace the bullet with `  - ownership and vendor-access risk (as of 2026-11-29): Conductor announced it was joining Meta [S22]; Cursor announced that SpaceX had acquired it [S109]; OpenAI gave notice to wind down Cursor's model access, citing its contract's change-of-control window [S110].`

4. **[BLOCKING — rule 1] L302 makes a model-supply contract an instance of third-party runner permission.** [S13] is about subscription terms for the Claude Agent SDK in third-party tools; [S110] is about supply of models to Cursor after a change of control, not who may drive a self-hosted runner. Keep the risk, not the category error. Replace “Will Anthropic, OpenAI and Cursor let third-party control planes” with:

   ```markdown
   - Will Anthropic, OpenAI and Cursor let third-party control planes drive their self-hosted runners, and on what subscription or ToS terms? On the adjacent question of third-party SDK use, Conductor reports that Anthropic delayed its third-party Claude Agent SDK subscription changes indefinitely [S13].
   - Separately, what access guarantees or fallback arrangements can adapters get for models? OpenAI notified SpaceX of a planned Cursor model-contract wind-down and announced a temporary extension (as of 2026-11-29) [S110].
   ```

5. **[BLOCKING — rule 1] The R2 handoff assigns tool execution to the relay.** L315 says the daemon claims sessions and runs their tool calls; [S112] puts the latter in a provider worker inside the provisioned workspace. Replace “Coder Agent Relay as a customer-side execution pattern” with:

   ```markdown
     - Coder Agent Relay as a customer-side execution pattern (as of 2026-11-29): the stateless relay claims Claude Code or Cursor sessions and requests an ephemeral Coder workspace, whose worker executes tool calls; orchestration and inference stay with the provider (beta, Premium) [S82][S112];
   ```

6. **[BLOCKING — rule 1] The revised HIGH commodity reason still cites a count its section does not establish.** L254 points to §3b for 20+ OSS tools; the section names fewer than 20 candidates altogether and includes proprietary entries and snapshots. This does not require discarding HIGH for basic local workflow substitutability. Preserve the vendor shutdown evidence, but don't count S31 or pass availability off as a payment measure. Replace “**The local conductor is commoditised.**” with:

   ```markdown
   - **The basic local conductor workflow is commoditised.** Confidence HIGH, because multiple open-source substitutes already document cross-vendor agent management and worktrees [S61][S66][S70][S74]. §2 also lists a dozen founder pitches in the announcement thread [S24]; Vibe Kanban's company cited monetisation in its shutdown [S75], and Terragon published a shutdown snapshot [S76].
   ```

   Add after the first VISION handoff beginning “**VISION.md (maintainer):**”: `- **VISION.md (maintainer), Phase 0:** in the bullet beginning "The local conductor is commoditised", remove the unverified three-day rebuild as a reason; it is a Show HN claim with an unavailable repository [S31]. Cite the documented substitutes and shutdowns instead (R1 Analysis).`

7. **[BLOCKING — rule 3] Several changed Facts bullets still bundle distinct facts or lack an observation date.** Fixes below; a quoted title, eligibility qualifier, or short feature description supporting one fact need not be split. Tables may group fields, and options, questions and handoffs are not Facts bullets. The new Muse suite already passes; the other new/changed vendor bullets not listed below have a date and source (with the evidence defects in the separate findings). Locations and replacements, in order:

   L20 “As of 2026-11-29, the homepage title reads”; L85 “2026-11-07 Show HN”; L107 “Claude Ship (Team/Enterprise)”; L114 “OpenAI states that its” through L116 “2026-11-12: OpenAI updated”:

   ```markdown
   - As of 2026-11-29, Conductor's homepage title reads "Conductor - Run a team of coding agents in the cloud" [S6].
   - As of 2026-11-29, its YC profile still reads "Run a team of coding agents on your Mac" [S1].
   ```

   ```markdown
   - 2026-11-07 Show HN: "Conductor sold to Meta. Rebuilding the app (3 days, $170) (MIT)" [S31].
   - As of 2026-11-29, the repository linked from the Show HN still returns HTTP 404, as on 2026-11-23 [S31].
   - As of 2026-11-29, another team reports it "forked + reverse engineered the whole project" in an afternoon (50374304 [S24]).
   ```

   ```markdown
   - Claude Ship's Code Review is generally available to eligible Team and Enterprise customers (as of 2026-11-29) [S37].
   - Claude Ship's PR Steward is in public beta for eligible Team and Enterprise customers (as of 2026-11-29) [S37].
   - Claude Ship's repository-policy feature, "Claude Approvals", is in public beta for eligible Team and Enterprise customers (as of 2026-11-29) [S37].
   - Claude Code supports scheduled tasks, including cloud routines (as of 2026-11-29) [S38].
   - Claude Code's repository licence reserves all rights (as of 2026-11-29) [S39].
   ```

   ```markdown
   - 2026-08-28: OpenAI stated that its "custom agreement with Cursor gives us a limited time window to cancel it after a change of control" [S110].
   - 2026-08-28: OpenAI stated as its reason that it "cannot be confident that SpaceX will use our technology within our terms of service" [S110].
   - 2026-11-12: OpenAI updated the page to say it had "temporarily extended" Cursor's access to its models beyond November 12 [S110].
   - As of 2026-11-29, the extension remained the latest update on that page [S110].
   ```

   L119 “As of 2026-11-29, that page lists”; L120 “Gemini CLI: subagents”; L122 “Antigravity also ships”; L127 “The three fetched Antigravity pages”; L148 “Vibe Kanban: the company shut down”; L150 “As of 2026-11-29, the repo's Docker Compose guide”:

   ```markdown
   - As of 2026-11-29, Cursor quotes Teams at "$30+/user/month" [S48].
   - As of 2026-11-29, Cursor lists Enterprise as "Custom" [S48].
   ```

   ```markdown
   - As of 2026-11-29, Gemini CLI documents subagents [S49].
   - As of 2026-11-29, Gemini CLI's worktrees are experimental [S50].
   - As of 2026-11-29, Gemini CLI is Apache-2.0 licensed [S51].
   - Jules is described as an experimental asynchronous coding agent (as of 2026-11-29) [S52].
   - Jules runs in a virtual machine (as of 2026-11-29) [S52].
   ```

   ```markdown
   - As of 2026-11-29, Antigravity's CLI can "manage background subagents" [S113].
   - As of 2026-11-29, Antigravity offers an IDE "with the agent manager" [S113].
   - As of 2026-11-29, Antigravity offers a Python SDK [S113].
   ```

   ```markdown
   - Antigravity's open-source licence status is UNVERIFIED (as of 2026-11-29) [S113][S114][S115].
   - A self-hosted Antigravity control plane is UNVERIFIED (as of 2026-11-29) [S113][S114][S115].
   ```

   ```markdown
   - 2026-04-10: Vibe Kanban's company announced that it was shutting down because the "vast majority are free users and we couldn't find a business model" [S75].
   - 2026-04-10: the company said Vibe Kanban would continue as an open-source, community-maintained project [S75].
   - As of 2026-11-29, the Docker Compose guide says Vibe Kanban no longer uses the hosted cloud [S116].
   ```

   ```markdown
   - As of 2026-11-29, the repo's Docker Compose guide says a self-hosted server gives Vibe Kanban "its team features: organisations, projects, issues" [S116].
   - As of 2026-11-29, the guide says "a server you run is the only way to use these features" [S116].
   ```

   L165 “With Agent Relay”; L167 “"Agent Relay is in beta”; L168 “Agent Relay needs a provider plan”; L217 “Stripe "Minions"”; L220 “Spotify "Honk"”; L230 “Supply side (as of 2026-11-29): "The Conductor API”:

   ```markdown
   - With Agent Relay, "The provider's orchestration and AI inference stay cloud-hosted" (as of 2026-11-29) [S82].
   - An Agent Relay workspace worker executes the agent's tool calls (as of 2026-11-29) [S82].
   ```

   ```markdown
   - Agent Relay is in beta (as of 2026-11-29) [S112].
   - Agent Relay requires a Coder Premium licence (as of 2026-11-29) [S112].
   ```

   ```markdown
   - To use Claude Code with Agent Relay, customers also need Anthropic Team or Enterprise (as of 2026-11-29) [S112].
   - To use Cursor with Agent Relay, customers also need Cursor Enterprise (as of 2026-11-29) [S112].
   ```

   ```markdown
   - 2026-02-09: Stripe describes its "Minions" as homegrown unattended one-shot coding agents [S98].
   - 2026-02-09: Stripe says a typical Minion run starts in Slack and ends in a PR [S98].
   - 2026-02-09: Stripe cites its large Ruby/Sorbet codebase and homegrown libraries as reasons for building in-house [S98].
   ```

   ```markdown
   - 2025-11-06: Spotify describes "Honk", its background coding agent integrated with Fleet Management [S100].
   ```

   ```markdown
   - Supply side (as of 2026-11-29): "The Conductor API lets you manage cloud workspaces programmatically" [S20].
   - Supply side (as of 2026-11-29): Conductor's API docs list a "Conductor MCP server" [S20].
   ```

8. **[BLOCKING — rule 1] Coder Tasks is stale as a current offering.** S83 redirects to Coder Agents, and its linked migration guide explicitly says Coder Tasks was deprecated in v2.34 and removed, including its API. The current split is native Coder Agents, optional third-party tools in workspaces, and Relay, not Agents plus Tasks. Replace L160 “Coder: self-hosted Coder Agents” and L212 “Coder sells self-hosted Coder Agents/Tasks” with:

   ```markdown
   - As of 2026-11-29, Coder Agents is a self-hosted chat and API for Coder's native coding agent [S82][S83].
   - As of 2026-11-29, Coder Community is the free AGPL-3.0 edition [S84][S85].
   - As of 2026-11-29, Coder Premium is priced per user [S84].
   - As of 2026-11-29, AI Governance is included in Coder Premium [S82][S84].
   ```

   ```markdown
   - Coder documents self-hosted Coder Agents, including its own agent loop (as of 2026-11-29) [S82][S83].
   - AI Governance comes with paid Coder Premium (as of 2026-11-29) [S82][S84].
   ```

   In L200 “| Coder [S82]–[S85]”, set Agents to `Native Coder Agents; third-party CLIs in workspaces; Claude Code and Cursor Cloud Agents also via Premium Agent Relay beta [S112] (as of 2026-11-29)` and Pricing to `Community free / Premium per user / AI Premium custom (as of 2026-11-29)`, keeping the rest. Replace L415 “- [S83] https://coder.com/docs/ai-coder/tasks” with:

   ```markdown
   - [S83] https://coder.com/docs/ai-coder/agents (the former /docs/ai-coder/tasks URL redirects here with HTTP 308 as of 2026-11-29); Coder Tasks removal and API migration: https://coder.com/docs/ai-coder/agents/tasks-to-chats-migration/
   ```

9. **[ADVISORY] Factory's self-hosting evidence needs the same attribution in all three places.** L188 now correctly calls this a vendor claim. L138 and L237 still present it as shipped capability, although the pricing page lists deployment options, not mechanics or the control-plane boundary. The price card says up to 10 seats and the options list sits under Enterprise features. Replace L138 “Factory: bring-your-own inference” with:

   ```markdown
   - Factory lists bring-your-own inference (as of 2026-11-29) [S57].
   - Factory lists up to 10 seats on Teams (as of 2026-11-29) [S57].
   - Factory lists audit logging in its business pricing (as of 2026-11-29) [S57].
   - Factory advertises "On-premise deployment options" among Enterprise features (as of 2026-11-29) [S57].
   - Factory documents local and managed cloud computers (as of 2026-11-29) [S58].
   - Factory's "Workstreams" let teams delegate a project to multiple agents (as of 2026-11-29) [S58].
   ```

   Replace L237 “For: Stripe, Ramp and Spotify built their own” with:

   ```markdown
   - For: Stripe, Ramp and Spotify built their own [S98][S99][S100]. Claude and Cursor document customer-side execution [S35][S47]; Factory advertises "On-premise deployment options" among Enterprise features (as of 2026-11-29) [S57]. Conductor had planned a self-hosted cloud for Enterprise [S17]. Coder and Ona sell governed agent platforms [S84][S86].
   ```

10. **[ADVISORY] Antigravity's maturity cell withholds a maturity fact the pages establish.** In L185 “| Google Antigravity” set only Maturity to `Shipping: public download and Google Cloud access on eligible plans; formal GA status UNVERIFIED (as of 2026-11-29)`. [S113] offers a desktop download and “Now Available!” under its organisations card; [S115] distinguishes API access now available from eligible seat subscriptions. Neither label proves platform-wide GA. Keep the self-host and open-source licence cells UNVERIFIED; local agents and org-scoped Google Cloud models (https://antigravity.google/docs/enterprise/) do not establish a customer-operated control plane.

11. **[ADVISORY] Section 1 can record deal-status evidence without guessing the deal terms.** After L56 “2026-11-04 (0.93.0 + announcement)” insert the two separate Facts bullets below. [S1] has Acquired in its visible badge and page payload; [S6] still links the announcement, which is already sourced in §1, and also brands the product Conductor from Meta. The link corroborates the existing announcement, not another deal event.

   ```markdown
   - As of 2026-11-29, YC lists Conductor's status as "Acquired" [S1].
   - As of 2026-11-29, Conductor's homepage still links "Conductor is joining Meta" [S6].
   ```

12. **[ADVISORY] The Muse discovery is not reflected in the summaries.** L128–131 correctly put a first-party agent and its gated orchestration feature in §3a; the two other bullets only document third-party integrations. In §4 qualify the listed vendor set instead of asserting universal shipping; note the gated Meta surface separately. Do not add a standalone §3e row yet: S117 documents Workflows for certain builds and rollout, not a general team-product surface with comparable fields. Replace L206 “**Agent vendors (each ships its own surface” and L207 “Every major agent vendor ships its own surface” with:

   ```markdown
   **Agent-vendor surfaces (see 3a)**
   - Vendor-native surfaces profiled in §3a (as of 2026-11-29): Anthropic [S35][S36], OpenAI [S40][S42], Cursor [S46][S47], Google [S50][S52][S113], Cognition [S55], Factory [S58].
   - Meta's Muse Code documents parallel and staged Workflows on builds where the engine is present and rollout is enabled (as of 2026-11-29) [S117].
   ```

   In L189 “| T3 Code [S61]” set Agents to `Claude Code, Codex, Antigravity, OpenCode, Cursor, Grok Build, Muse Code and others [S61] (as of 2026-11-29)`. In L199 “| Superconductor [S81]” set Agents to `Claude, ChatGPT, Grok and Muse Code plans; 8 listed API-key providers (as of 2026-11-29)`. Neither change implies an integration with Conductor. T3's maturity count changes intraday: I got 83,897 at 16:16 PST; the author's 83,890 is consistent with an earlier same-day snapshot, not falsified by the later API response.

13. **[ADVISORY] Section 3's header has an out-of-date stamp convention.** Replace L98 “### 3. Alternatives” and L100 “Stars, licences and dates” respectively with:

   ```markdown
   ### 3. Alternatives (baseline 2026-11-23; later facts carry their own dates)

   Unless individually stamped, GitHub API star counts and other repository metadata are as of 2026-11-23; newer checks are individually stamped. GitHub stars are a popularity signal, not usage.
   ```

### Rulings on A, B and C

- **A.** Do not carry forward LOW: Coder Community's native agent and Relay solve different things, and Paseo Hub is a counterexample even with customer-side agent processes. Use finding 1's replacement and retain MED for the combined open-team gates/audit gap; adjust VISION's standalone clause, retain the PRD and HLD's combined MED claim, and correct the R3 quotation through the handoffs. Do not change approved input references while v3 is a draft.
- **B1.** Yes: drop Tasks as a current feature in §3c and §4; vendor migration docs say it was removed (finding 8).
- **B2.** No: replace the standalone LOW with documented overlap and a MED combined gap (A/finding 1).
- **B3.** Shipping, public download and eligible Google Cloud access; formal GA status UNVERIFIED (finding 10).
- **B4.** Yes: [S116] is the project's own checked-in documentation, linked from its README via the project-site route. Both site host variants failed TLS here as well; GitHub view and raw MDX worked. This proves documentation, not a deployment test.
- **B5.** Record the YC status as such and optionally the still-live homepage link (finding 11); retain the dated vendor announcement and do not infer closing terms or timing for the Meta deal.
- **B6.** Add a qualified Meta entry to §4; no standalone §3e row for rollout-gated Workflows on this evidence. Update existing integration cells (finding 12).
- **B7.** Yes for both. [S18] literally says “Each cloud workspace runs in an isolated microVM”; [S20] literally says “note that they'll need a Conductor Pro account”. The current citations suffice; neither negative from round 3 stands.
- **C1.** Industry consolidation is an inference, not a HIGH fact from two transactions; state the two announcements and the distinct notice (finding 3).
- **C2.** Yes, the verdict still holds. O2a explicitly means the stranded-user pitch, which cannot work on the stated shutdown premise [S27][S3]; one HN comment about trust/ownership supports a reachable residual audience, not a separate necessary option. O2b can address it. O3 correctly distinguishes packaged embedding from fork/API supply; it adds no demand evidence and changes no cons. Exactly one option `[BLOCKING]` marker remains, at L274.
- **C3.** Correct placement; one fact per bullet for Muse identity, gated Workflows, T3 Code support and Superconductor plan respectively. Each is dated and source-backed; nothing there links Muse Code to Conductor (finding 12 for summaries).
- **C4.** Yes; keep both Factory mentions but attribute both explicitly to pricing, as in the table, without inferring what is deployable (finding 9).
- **C5.** All nine new source IDs were fetched; the existing X citation is exempt; v3's actual changed Facts have mixed format (finding 7), and the literal T3 splice is finding 2. Apart from one old project-owner URL required for a citation, no personal name/handle was introduced. The organizational account mentioned in unchanged material is not a personal handle.
- **C6.** Yes. Old row 6 points to the explicit correction in v3 row 4, which identifies both exact phrases and their separate locations. Retaining the superseded wording in the historical row is clear with that pointer. The current cell rightly leaves deployment scope and tier for BYO unknown.
- **C7.** Fix section 3's date convention, stale Coder/Muse summaries, Paseo Hub cells/pricing question, the runner/model-access conflation and the Relay handoff. VISION's cited three-day rebuild and R3's quotation need handoffs. The three audience verdicts remain MED/MED/LOW and O5's combined-gap con stays ADVISORY; documented supply is not new payer evidence. VISION, PRD and HLD v2 input citations remain accurate pending approval of a replacement.

### Round-3 finding status

| Round-3 # | Status | Ruling |
|---|---|---|
| 1 | partly | Cursor, OpenAI and plans are sourced; remove the unsupported trend and distinguish model supply from runner permission (findings 3–4). |
| 2 | closed | Antigravity profile, row and vendor-list entry added; maturity can be made more useful without asserting GA (finding 10). |
| 3 | partly | Relay architecture, cap and plan evidence added; gap inference and R2 worker wording need correction, and Coder's removed Tasks product is still listed (findings 1, 5, 8). |
| 4 | closed | Both boxes.dev phrases are in different blocks; v3 records both and corrects the earlier log without implying a tier or scope. |
| 5 | closed | README banner and upstream guide verified; table distinguishes vendor-hosted removal from documented self-hosted team service. |
| 6 | partly | S31 no longer props up HIGH, but the surviving §3b count is not evidenced and VISION still cites the rebuild (finding 6). |
| 7 | partly | Supply/demand distinction and O3 are corrected in substance, but S62's composite quote must be split (finding 2). |
| 8 | closed | Residual pitch addressed under O2b; literal O2a remains the sole eliminated option. |
| 9 | partly | 9c–j corrections substantiated, subject to formatting in finding 7 and summary follow-through in finding 12. Different same-day star snapshots are not a contradiction. |
| 9a | finding not upheld | S18 says “Each cloud workspace runs in an isolated microVM”; S15 corroborates it. |
| 9b | finding not upheld | S20 says “note that they'll need a Conductor Pro account”; it is in the directions for the agent. |
| 10 | partly | All three named locations were fixed; the same Factory claim remains unqualified in two in-scope locations (finding 9). |
| 11 | closed | No required action; necessary existing third-party owner URL is not personal attribution in prose. No new personal names or handles. |
| 12 | closed | The research index now gives R1 v2 as approved while v3 is under review and R2 as approved v2. Lead-owned, not an R1 edit. |

### Source audit

Fetched 2026-11-29 Pacific. `C` = `curl --compressed -sSL`, complete decoded response-body bytes saved to disk, not transferred/compressed size. `W` = `web_fetch --raw -n 800000`, output bytes including the small tool preamble. HTTP 200 unless noted. Counts are per listed URL (except where grouped explicitly); redirects are followed and the status for the first hop is noted where material. I tried public `web_search` first (backend unavailable). I checked literal source quotations from all 98 added/replacement lines, including repeated quotations in review-log rows, against decoded rendered text, raw payload or original markdown/JSON; a historical quote of R1/a review was checked against that local record, not attributed to the vendor. The single failed source quotation is the S62 splice in L228 and its repeat in L484. The S37 availability line is in the HTML and official Markdown even though the first extraction pass omitted it. I checked the R1/review/approved-v2 files as read-only inputs and did not run git or fetch X. The HN comments are primary evidence of what those users said, not independent product or buyer verification.

| Source | URL | Tool and bytes received | Checked | Result |
|---|---|---|---|---|
| S1 | https://www.ycombinator.com/companies/conductor | C 124,725; W 124,836 | Profile Mac tagline and Acquired status | Both exact: heading and badge/payload. |
| S3 | https://www.conductor.build/changelog; https://www.conductor.build/changelog/rss.xml | C 109,992; C 375,552 | Changelog and RSS release cadence | Releases after reversal; O2a premise fails. |
| S6 | https://www.conductor.build | C 109,437 | Cloud title, joining-Meta link and branding | All present; title comparison does not establish repositioning or deal terms. |
| S13 | https://www.conductor.build/blog/claude-subscription-update | C 38,639 | Third-party SDK subscription policy | Indefinite delay, separate from Coder or runner permission. |
| S14 | https://www.conductor.build/changelog/0.77.0-early-access-multiplayer-api-background-tasks-performance | C 68,655 | Pro access at API alpha | Exact, but supplemental to S20. |
| S15 | https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud | C 61,091 | Cloud microVMs, API uses | Exact corroboration; no repair needed for 9a. |
| S17 | https://www.conductor.build/docs/cloud/faq | C 150,038 | Both Cloud FAQ price quotes and planned self-host option | Price question and answer exact. |
| S18 | https://www.conductor.build/docs/cloud/cloud-computer | C 146,319; W 146,436 | Cloud Computer microVM wording | Exact; 9a not upheld. |
| S20 | https://docs.conductor.build/api; https://www.conductor.build/docs/api | C 260,683; C 260,683; W 260,783 (canonical) | API and MCP quotes, Pro required, redirect | Exact, including the Pro caveat in the agent directions; first URL 308; 9b not upheld. |
| S22 / S28 | https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta; https://www.conductor.build/announcement | C 41,980; C 46,534 | Announcement, update and ownership phrasing | Announcement exact; 0.93.0 page has a reversal update. |
| S24 | https://news.ycombinator.com/item?id=50369503; https://hacker-news.firebaseio.com/v0/item/50374304.json; https://hacker-news.firebaseio.com/v0/item/50374171.json | C 294,974; C 312; C 191 | Original HN thread; comments 50374304 and 50374171 | Both quoted fragments exact; first is an unverified self-report. |
| S26 | https://x.com/i/status/2120975128158945374 | Exempt; not fetched | Existing corroborating post cited by v3 | No new quote attributed to it; S1 and S22 independently support the ownership-status phrasing proposed here. |
| S27 | https://www.conductor.build/changelog/0.94.2-conductor-is-back | C 37,068 | Reversal changelog | 0.94.2 announces that Conductor is not shutting down. |
| S29 | https://news.ycombinator.com/item?id=50473888; https://hacker-news.firebaseio.com/v0/item/50477646.json; https://hacker-news.firebaseio.com/v0/item/50477299.json; https://hacker-news.firebaseio.com/v0/item/50477897.json | C 27,929; C 234; C 142; C 551 | Reversal thread; comments 50477646, 50477299, 50477897 | Ownership fragment and return question exact; T3 migration is self-report. |
| S31 | https://news.ycombinator.com/item?id=50407925; https://hacker-news.firebaseio.com/v0/item/50407925.json | C 6,761; C 1,276; C linked repo 223,271 (404); API 103 (404); owner repos API 5 | Show HN title and link target | Exact title excluding page/API prefix; 2 points and 2 comments; linked GitHub page and API both 404. |
| S35 / S36 | https://code.claude.com/docs/en/self-hosted-environments; https://code.claude.com/docs/en/desktop | C 280,107; C 1,367,919 | Claude customer runners and desktop | Both vendor surfaces documented. |
| S37 | https://code.claude.com/docs/en/claude-ship | C 253,622; W 253,729; C https://code.claude.com/docs/en/claude-ship.md 7,884 | Claude Ship GA/beta split and plan | Exact in HTML span and vendor Markdown; omissions in extracted text not evidence of absence. |
| S38 / S39 | https://code.claude.com/docs/en/common-workflows; https://github.com/anthropics/claude-code | C 579,803; C 266,281; C https://raw.githubusercontent.com/anthropics/claude-code/HEAD/LICENSE.md 150 | Routines and Claude Code repo licence | Routines documented; repo terms reserve all rights. |
| S40 / S42 | https://developers.openai.com/codex/cloud; https://developers.openai.com/codex/app/worktrees | C 417,230; C 435,307 | Codex cloud and app worktrees | Supported; redirects to learn.chatgpt.com docs. |
| S46 / S47 | https://cursor.com/docs/cloud-agent; https://cursor.com/docs/cloud-agent/self-hosted | C 320,357; C 445,556 | Cursor product, cloud isolation and customer worker | Cloud agent available; Cursor retains loop; worker executes. Quoted contract extension is S110, not a product maturity label. |
| S48 | https://cursor.com/pricing | C 332,593 | Common plan comparison; price and plan titles | Cursor, Grok and X features; both prices exact. |
| S49 / S50 / S51 | https://geminicli.com/docs/core/subagents; https://geminicli.com/docs/cli/git-worktrees; https://github.com/google-gemini/gemini-cli | C 195,250; C 112,694; C 435,186 | Gemini CLI subagents, experimental worktrees, licence | Supported. |
| S52 | https://jules.google/docs | C 39,069; W 39,143 | Jules experimental operation and VM | Experimental, keeps running after user leaves; exact virtual-machine sentence. No cloud qualifier in the quoted sentence. |
| S55 | https://devin.ai/pricing | C 684,300 | Devin team surface | Team plan and multiplayer documented. |
| S57 | https://factory.ai/pricing; https://factory.com/pricing | C 368,773; C 368,773 | Redirect, BYO inference, seats, audit, on-premises claim | 308 confirmed; deployment claim exact under Enterprise features; not proof of mechanics. |
| S58 | https://docs.factory.ai/web/getting-started/overview | C 182,014 | Workstreams and local/cloud computers | Supported; current URL on docs.factory.com. |
| S61 | https://github.com/pingdotgg/t3code; https://raw.githubusercontent.com/pingdotgg/t3code/HEAD/README.md; https://api.github.com/repos/pingdotgg/t3code; https://raw.githubusercontent.com/pingdotgg/t3code/HEAD/docs/user/providers-muse.md | C 347,697; C 6,678; C 6,961; C 1,672 | Server, worktrees, licences, providers, maturity | README lists Muse, cross-agent handoff and one server; provider doc links S117. GitHub API 83,897 at 16:16 PST; repo created 2026-02-08 UTC. |
| S62 | https://t3.codes | C 90,756; W 90,837 | Fork/redistribution quote and MIT badge | Separate elements; L228/L484 composite not verbatim. |
| S66 / S67 | https://github.com/getpaseo/paseo; https://paseo.sh; https://paseo.sh/hub; https://paseo.sh/docs/hub | C 379,727; C 491,541; C 168,492; C 53,041; W 168,576 (Hub); W 53,130 (Hub docs); C https://raw.githubusercontent.com/getpaseo/paseo/HEAD/LICENSE 11,708 | Paseo daemon/OSS licence; Hub plans and team control plane; SDK/CLI/MCP quote | SDK and licence words exact. Event-triggered open, self-hosted Hub with shared history and local vendors documented. |
| S67 (linked Hub docs) | https://paseo.sh/docs/hub/concepts; https://paseo.sh/docs/hub/security; https://paseo.sh/docs/hub/self-hosting | C 55,709; C 58,830; C 60,686 | Launch path, YAML, access and self-host deployment | Event dispatch and authorization, not proof of the full governed PR lifecycle. |
| S70 / S71 | https://github.com/ParadevAI/Paradev; https://paradev.com/pricing | C 421,773; C 620,433; W 620,524 (pricing) | Paradev licence, local mode, cloud hours | Exact local/default FAQ and separate vendor cloud plans; self-hosted cloud not documented on checked pricing page. |
| S74 | https://github.com/BloopAI/vibe-kanban; https://raw.githubusercontent.com/BloopAI/vibe-kanban/HEAD/README.md | C 347,912; C 8,588 | Banner and link to self-hosting | Exact banner, documented local and remote surfaces. |
| S75 | http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown; https://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown | C 43,342; C 43,356 | Archived company statement and removal timetable | Exact rationale and fully-local plan in archive; S116 describes the subsequent supported self-host arrangement. |
| S76 | https://github.com/terragon-labs/terragon-oss | C 275,636 | Terragon snapshot | Original README says shutdown snapshot, dated 2026-01-16. |
| S79 | https://github.com/simion/termic; https://github.com/get-bb/bb; https://github.com/imbue-ai/sculptor; https://github.com/juggler-ai/juggler; https://github.com/ouijit/ouijit; https://github.com/silo-code/silo; https://github.com/bestboystudio/malini; https://github.com/bestboyhq/malini | C 446,415; C 349,795; C 336,292; C 391,603; C 326,748; C 357,503; C 379,895; C 379,895; C https://api.github.com/repos/bestboystudio/malini 7,060 | All eight paths in the changed entry | Six unchanged project URLs and both malini paths resolve; old malini path gives 301 and new owner is an organization. |
| S80 | https://boxes.dev | C 89,358; W 89,440 | Rollout controls, Teams card, plan prices | Both exact phrases are present in different blocks; rollout list does not attach a tier or deployment mechanism to BYO. |
| S81 | https://superconductor.com/pricing | C 303,243 | Muse support and existing plan/credits context | Exact substring in sign-up FAQ; plan list and eight listed keys are independently visible. |
| S82 | https://coder.com/docs/ai-coder | C 188,379 | Coder native loop, governance placement, Relay provider boundaries | Quotes exact; native, in-workspace third-party and Relay routes are distinct. |
| S83 | https://coder.com/docs/ai-coder/tasks; https://coder.com/docs/ai-coder/agents; https://coder.com/docs/ai-coder/agents/licensing-usage/; https://coder.com/docs/ai-coder/agents/tasks-to-chats-migration/ | C 244,111; C 244,111; C 211,278; C 475,366 | Redirect, native non-wrapper loop, caps and Tasks removal | 308 to Coder Agents; quote exact; removal explicit in migration docs. |
| S84 / S85 | https://coder.com/pricing; https://github.com/coder/coder | C 266,698; C 422,930; C https://raw.githubusercontent.com/coder/coder/HEAD/LICENSE 34,523 | Plan checkmarks and tiering; Coder licence | Exact FAQ; HTML shows five active agents on Community and Premium, API and third-party compatibility checked for all three, governance/branding not checked for Community. AGPL core. |
| S98 | https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents | C 79,299 | Minions, workflow, build reasons, and metric | Exact metric and name; article 2026-02-09; metric is self-report. |
| S100 | https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1 | C 111,714 | Honk, Fleet Management and metric | Exact metric and codename; article 2025-11-06; metric is self-report. |
| S109 | https://cursor.com/blog/joining-spacex | C 141,745 | Cursor acquisition statement and announcement date | Exact sentence; visible date and datePublished 2026-08-14, not an independently established legal closing date. |
| S110 | https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/ | C 357,071; W 357,219 | OpenAI model notice, ToS reason, contract window and extension | Exact excerpts; statement 2026-08-28; 2026-11-12 extension is the latest update on that page as fetched. |
| S111 | https://cursor.com | C 585,924 | Homepage models | Exact list; offering stated, not tested. |
| S112 | https://coder.com/docs/ai-coder/agent-relay | C 197,471 | Licence, plans, workers and no provider-control-plane relocation | Exact beta/Premium phrase; both provider plans confirmed; stateless relay requests workspaces; worker runs tool calls. |
| S113 | https://antigravity.google | C 219,391; W 219,467 | App, CLI, IDE, SDK, free access and homepage availability | Quoted phrases exact; public download, and organisations card says Now Available; not universal GA. |
| S114 | https://antigravity.google/docs/overview | C 336,087; W 336,176 | Worktree isolation and deployment scope | Exact subagent text. Local agent execution does not establish a customer-hosted control plane. |
| S115 | https://antigravity.google/pricing | C 188,088; W 188,171 | Prices, admin controls, consumption API and models | Exact phrases; Gemini and Claude are among offered models. |
| S113–S115 (linked docs) | https://antigravity.google/docs/enterprise/; https://antigravity.google/docs/changelog/; https://antigravity.google/terms/ | C 223,998; C 1,536,166; C 136,207 | Enterprise terms/setup and release scope | Eligible users and Google Cloud model integrations documented; not a blanket GA or self-host statement. |
| S116 | https://github.com/BloopAI/vibe-kanban/blob/main/docs/self-hosting/deploy-docker.mdx; https://raw.githubusercontent.com/BloopAI/vibe-kanban/HEAD/docs/self-hosting/deploy-docker.mdx; https://www.vibekanban.com/docs/self-hosting/deploy-docker; https://vibekanban.com/docs/self-hosting/deploy-docker | C 315,819; C 12,934; C 0 (000); C 0 (000) | Guide, both quotes and primary provenance | Title and wording exact in raw MDX, project repo; both site host variants returned zero bytes (TLS). |
| S117 | https://dev.meta.ai/docs/muse-code; https://dev.meta.ai/docs/muse-code/changelog | C 268,473; C 3,928,941; W 309,909 (overview) | Muse identity, workflow gate and integration limits | Both quotes exact; docs describe the gated feature, not a relationship to Conductor. |
| Supporting S19 / S53 / S54 / S102 | https://web.archive.org/web/20260929175413/https://www.conductor.build/pricing; https://github.blog/news-insights/company-news/welcome-home-agents/; https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent; https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents | C 67,865; C 200,611; C 694,061; C 635,217 | Archived pricing and Agent HQ context | Accepted context: archived tiers; cross-vendor preview and execution not a customer-hosted GitHub control plane. |
| Supporting S63 / S86 / S99 / S101 | https://github.com/stablyai/orca; https://ona.com; https://builders.ramp.com/post/why-we-built-our-background-agent; https://linear.app/developers/agents | C 410,279; C 317,064; C 5,654; C 506,317 | OSS substitute, governed agents, Ramp and embeddability context | Orca and Ona vendor claims; Ramp metadata only, as disclosed; Linear docs demonstrate distribution, not an R1 buyer. |
