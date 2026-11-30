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

## Confirmation of v4 (DRAFT v4, 2026-11-29)

Reviewer: GPT-6.2 Sol. Opus 5.5 authored R1 v2, v3 and v4; I wrote the v3 re-check as GPT-6.2 Sol.

### Verdict

**REVISE. Keep APPROVED v2.** v4 correctly narrows the MED-confidence market hypothesis to a combined open-edition workflow, but the evidence and implementation comparison still need correction. Nine blocking and five advisory review findings follow. R1 itself still has just one `[BLOCKING]` option con, on O2a; that is separate from this review verdict.

### Findings and exact fixes

1. **[BLOCKING — rule 1] The scoped lack-of-overlap statement for Orca is materially incomplete.** The new L318 opening “declarative per-repo change gates and audit” lists a PR and work history, then groups Orca with Paseo under a negative about pre-merge requirements and export. The Orca sitemap lists 63 `/docs` pages including the index; I fetched all 63 plus the home, bots and enterprise pages. The hosted-review docs show GitHub auto-merge respecting checks and required reviews; its orchestration CLI has coordinator-owned gates that block tasks; its attribution docs export diff metadata. The first is GitHub enforcing GitHub rules, the second is a task gate, and the third is not a system audit log. The same orchestration page even illustrates a task question about merging into a task branch; that is not an enforced gate on merging the candidate into the target repository. The bots security/connector docs distinguish what the bot is told to do from what Orca enforces. This materially narrows the absence claim, but does not turn the combined MED gap into either a proven absence or a documented equivalent.

   Append to L456, “- [S63] https://github.com/stablyai/orca”: `; Orca docs and sitemap: https://orca.dev/sitemap.xml , https://orca.dev/docs/review/github , https://orca.dev/docs/review/attribution , https://orca.dev/docs/cli/orchestration , https://orca.dev/docs/cli/reference , https://orca.dev/docs/bots/security`. Replace L318 with:

   ```markdown
     - declarative per-repo change gates and audit in an open, self-hosted edition. Overlap: Paseo Hub has repository-committed trigger YAML, sender allowlists, scoped GitHub tokens and run history; under "Keys and audit trails", its API docs describe key attribution for trigger installations, webhook rotations, manual dispatches and daemon enrollment tokens [S67]. Its GitHub-trigger docs show an agent starting when a draft pull request is marked ready for review, with pull-request write permission and a prompt to submit findings with `gh` [S120]. Orca says agent changes land in worktrees and pull requests and uses Git history, pull requests and workspace activity for attribution [S119]. Orca surfaces GitHub checks and required reviews for GitHub-enforced auto-merge, documents coordinator-owned decision gates for tasks, and can export diff attribution metadata [S63]. Coder puts AI governance in Premium; its plan table does not list audit logging for Community [S84]. On the Paseo Hub page, all 25 English Hub docs pages, all 9 English SDK docs pages and the Hub OpenAPI document, the PR example is not documented as a merge requirement, and a required candidate-change gate or exportable audit log was not found. On the 63 English Orca docs pages and its enterprise, home and bots pages, Orca-native, declarative per-repo enforcement of a candidate-change gate and an exportable system audit log were not found; host-enforced checks and diff exports are partial overlap, not equivalents (as of 2026-11-29; MED) [S63][S67][S119][S120];
   ```

   In L319, “a headless API comparable to Conductor's”, insert immediately before `Coder Agents, whose REST API` the words `Orca, whose JSON-capable CLI drives worktrees and supervised workers against a running Orca runtime, including a documented headless runtime [S63]; `. This credits an adjacent programmatic surface without asserting an equivalent HTTP contract. The fresh Hub OpenAPI lists 13 paths, none for workspace administration, session messages or transcript search; its `/projects` path is not a workspace endpoint. In L572, “| 1 (page set) | LEAD”, replace `audit 2, both in the API page's keys and attribution section` with `audit appears in the API page's "Keys and audit trails" heading and its table-of-contents link`; replace `Gaps 2 and 3 hold.` with `The Paseo-only checks support the bounded negative in gaps 2 and 3; the Orca overlap is evaluated separately in Analysis.` Replace `The O5 con is unchanged: neither Paseo Hub nor Orca documents a gate that blocks or approves the change before merge, which is still true.` with `The original O5 con did not credit Orca's host-enforced checks, task gates or diff export; see the revised gap 2 and O5 con.` Add to the [S67] Sources line beginning “- [S67] https://paseo.sh” the suffix ` ; English page-set discovery: https://paseo.sh/sitemap.xml ; Hub OpenAPI: https://hub.paseo.sh/api/openapi.json`.

2. **[BLOCKING — rule 1, literal quotation] The T3 Code splice remains as an affirmative source claim in the historical log.** The §4 evidence is fixed. The v3 row L548 beginning “| 7 | ADVISORY | Applied, with wording that differs” still says the site carries a single quote ending `as your own. MIT licensed`. In my [S62] HTML the redistribution sentence crosses only `strong` inside its enclosing span; the badge belongs to a separate group outside it. The fused text is a splice; a trailing cross-reference does not make the affirmative attribution literal. In that row replace only `and "Ship your own build. Self-host it or distribute it as your own. MIT licensed"` with `and "Ship your own build. Self-host it or distribute it as your own."; a separate badge reads "MIT licensed"`. Keep the rest of the historical record and its correction pointer.

3. **[BLOCKING — rule 1] Terragon is still classified as a demonstrated monetisation failure elsewhere.** The new Analysis and VISION Phase 0 handoff correctly distinguish [S75]'s stated business-model reason from [S76]'s shutdown snapshot. The subject is still misclassified in O2b and the R3 handoff. Replace L336 beginning “Cons: [ADVISORY] crowded with free tools” and L381 beginning “monetisation failures”, respectively:

   ```markdown
     - Cons: [ADVISORY] crowded with free tools and vendor bundles; [ADVISORY] Vibe Kanban's company cited its inability to find a business model, and Terragon published a shutdown snapshot without stating a reason in it [S75][S76].
     - shutdowns: Vibe Kanban's company cited its inability to find a business model [S75]; Terragon published a shutdown snapshot [S76], not evidence of its reason;
   ```

4. **[BLOCKING — rule 4] An open-hub extension is a viable implementation alternative not actually compared.** O1 chooses an audience, not whether to build or reuse dispatch. O5 is labelled “Do not build” and assigns “zero build cost” even to a contribution. Building the missing features atop or into a Hub is materially different both from adoption as-is and from implementing dispatch independently. [S67][S118] establish the substrate/licence, not an extension point, feasibility on this project's invariants or zero cost. Under L343 beginning “**O5: Do not build” replace the O5 heading and its two bullets, plus insert the separate implementation alternative:

   ```markdown
   - **O5: Adopt an existing OSS conductor as-is** (Orca, Paseo, Herdr, Coder Community).
     - Pros: avoids implementing a new conductor; deployment and integration still take work.
     - Cons: [ADVISORY] Paseo Hub has self-hosted dispatch, trigger YAML and run history [S67]; Orca has host-enforced review checks, task gates and diff attribution export [S63][S119]; Coder Community does not list audit logging [S84]. These are partial substitutes, not evidence of the full open-edition combination in Analysis.
   - **O6: Reuse an open hub's dispatch and build the missing open-edition features**, as an integration layer or upstream contribution (implementation alternative for O1 or O2b).
     - Pros: starts with documented self-hosted cross-vendor dispatch and shared run history in Apache-2.0 Paseo Hub [S67][S118]; concentrates new work on per-repo candidate-change gates, audit and the headless interface.
     - Cons: [ADVISORY] extension boundaries, authority over the merge path, audit completeness, the API contract and upkeep against upstream changes need a spike before committing to reuse.
   ```

   In L347, “**Verdict (from BLOCKING items alone):**”, change `O1, O2b, O3, O4 and O5` to `O1, O2b, O3, O4, O5 and O6`; leave all other verdict wording and the sole bracketed blocking con on O2a intact. Replace L349, “**Advisory preference (overrulable):**”, with `**Advisory preference (overrulable):** make O1's needs the design centre (self-hosted control plane, cross-vendor adapters, policy-as-config, audit). Compare an existing open hub with new dispatch plumbing against the same gate, audit, API and OSS installation requirements (one product binary plus Postgres in one Compose file) before choosing the implementation. Use O2b teams as the adoption funnel. Treat O3 as a hypothesis to test with interviews before building multi-tenant or white-label features.`

5. **[ADVISORY] Make the combined gap and the recipient-specific handoffs explicit.** The new L317's opening reads as if bare cross-vendor dispatch still needed to be demonstrated. The VISION handoff needs a literal replacement; the PRD and HLD lines are the gates/audit subset of the R1 conjunction, not identical to the three-part conjunction. R1's research screen for export is not an instruction to move export from Enterprise into the open core. In L317, opening “open, self-hosted, cross-vendor dispatch is covered in part”, replace the first sentence with `combined open-edition workflow (coverage in part): open, self-hosted, cross-vendor dispatch is documented for event-, schedule- and webhook-triggered work.` Replace `Coder Community self-hosts only Coder's native agent and its API [S83][S84]` with `Coder Community can host workspaces for third-party tools, but the self-hosted Coder Agents loop and API serve Coder's native agent [S83][S84]`. In L559, “| 1 | BLOCKING | Applied, with my wording”, replace `Coder Community runs only its native agent.` with `Coder Community hosts workspaces for third-party tools, but the Coder Agents loop and API serve its native agent [S83][S84].` In L560, “| 8 | BLOCKING | Applied”, replace its last sentence with `Gap 1 distinguishes the third-party workspace tools from the Coder Agents loop and API [S83][S84].`

   In L370, “**VISION.md (maintainer), new in v3, revised in v4:**”, replace its last sentence with `Replace the thesis sentence beginning "The gap is narrower than" with: The MED-confidence gap is the combination in one open edition: customer-hosted cross-vendor dispatch, declarative per-repo candidate-change gates and local audit, and a headless API comparable to Conductor's (R1 Analysis; R3 §C). Keep audit export in the existing Enterprise scope.` In L388 and L389, “**docs/design/PRD-000-platform.md (owner):**” and “**docs/design/HLD-000-platform-overview.md (owner):**”, respectively, replace `They match v4's combined gap, which stays MED, provided` with `They match the gates-and-audit subset of v4's combined MED gap; keep the wording provided` and `matches v4's combined gap, which stays MED.` with `matches the gates-and-audit subset of v4's combined MED gap; retain it.` In L387, “R3 §C quotes the older gap”, replace the last sentence with `Qualify those two competitiveness statements: Paseo Hub documents run history, key attribution and an agent PR-review example [S67][S120], and Orca documents GitHub-enforced checks, task gates and exportable diff attribution [S63][S119]. The MED hypothesis concerns the combined open-edition workflow, not absence of all checks or audit trails.` In L386, “ownership and vendor-access risk”, append ` OpenAI’s 2026-11-12 update says it temporarily extended access beyond that date [S110].` after changing `window [S110].` to `window and proposing November 12, 2026 as the shutoff date [S110].` In L368, “**VISION.md (maintainer):**”, append ` In VISION’s opening thesis, replace "every agent vendor ships a surface for its own agent (R1 §3a, §4)" with "several agent vendors document their own surfaces, with availability varying by product and rollout (R1 §3a, §4)".` Add the same action to L389 for the HLD Background clause beginning "each vendor ships a surface".

6. **[BLOCKING — rule 1, literal quotation] The moved Orca registry does not use the quoted label “machine plugins”.** The current category is “VM recipes” [S65]. Instabox says each selected workspace gets its own cloud machine; Anona and Runzivo describe per-workspace cloud microVMs; Multipass is a disposable VM recipe. These are optional placements, not a claim that all workspaces use VMs or that Orca bundles or operates each provider. Replace L167, “Orca (YC): bots triggered”, with:

   ```markdown
   - As of 2026-11-29, Orca documents bots that start work from Slack, Linear or GitHub [S64].
   - As of 2026-11-29, Orca offers companion apps for iOS and Android [S64].
   - As of 2026-11-29, Orca's plugin registry lists "VM recipes" for individual workspaces, including a cloud machine, a cloud microVM and a local Multipass VM [S65].
   ```

   In L242, “| Orca [S63]–[S65]”, set only Isolation model to `Worktree per agent; optional VM recipes per workspace (as of 2026-11-29)`. Add to [S65], ` ; Multipass example: https://orca.dev/plugins/stablyai/orca-plugins/orca-multipass-recipes ; local VM runtime: https://canonical.com/multipass/docs/latest/`. Add an R3 handoff after “R3 §C quotes the older gap”: `  - In R3 §C's "Open-source conductors" bullet, replace "Orca's machine plugins run agents on your own cloud" with "Orca documents an open-source server that can run inside the customer's network and lists optional per-workspace VM recipes, including cloud and local VM examples (R1 table 3e; [S65][S119])".` Expand the citations for the receiving document if it does not use R1's numbering.

7. **[BLOCKING — rule 3] The revised Facts still combine independent assertions.** Most old finding 7 edits pass, including the one-line Show HN title and the dated report rather than a fetch-date claim. The two ways to configure triggers and the per-step permissions were introduced in part 1; so were the npm history/licence/pricing bundles. Factory's two execution choices are separable. §5 is still under Facts: break the edited Audience 1 comparison into dated evidence, not just a longer For clause. Replace L176 “As of 2026-11-29, Hub triggers can be set up”, L178 “As of 2026-11-29, Hub "mints scoped GitHub tokens"”, L185 “As of 2026-11-29, the npm registry record”, L186 “As of 2026-11-29, Hub pricing” and L161 “As of 2026-11-29, Factory documents "local machine access"” respectively:

   ```markdown
   - As of 2026-11-29, Hub triggers can be set up in the browser [S67].
   - As of 2026-11-29, trigger YAML files committed to the repository can be deployed from the CLI [S67].
   ```

   ```markdown
   - As of 2026-11-29, Hub "mints scoped GitHub tokens" [S67].
   - As of 2026-11-29, GitHub permissions can be set for each step of a trigger [S67].
   ```

   ```markdown
   - The npm registry records 2026-08-20 as the publication date of `@getpaseo/hub` 0.5.0, its first published version [S118].
   - As of 2026-11-29, the npm registry lists `@getpaseo/hub` as Apache-2.0 [S118].
   - As of 2026-11-29, the latest `@getpaseo/hub` version listed in the registry is 0.12.0, published 2026-11-26 [S118].
   ```

   ```markdown
   - As of 2026-11-29, Paseo Hub is free to self-host under Apache 2.0 [S67].
   - As of 2026-11-29, Paseo Hosted Free is $0 per month for 50 agent runs per month and one seat [S67].
   - As of 2026-11-29, Paseo Hosted Pro is $15 per seat per month with unlimited agent runs [S67].
   ```

   ```markdown
   - As of 2026-11-29, Factory documents "local machine access" for its Factory App [S58].
   - As of 2026-11-29, Factory documents "Factory-managed cloud computers" for its Factory App [S58].
   ```

   For L295 “For: Stripe, Ramp and Spotify” and L296 “Against: the in-house builders”, use the following dated splits, including the finding 10 correction. Keep “Onboard-and-customize” below these. In L360, “Will Anthropic, OpenAI and Cursor let third-party control planes”, append ` A neutral control plane may need vendor cooperation (inference from the vendor-hosted portions of [S35][S47], not documented permission).`

   ```markdown
   **For**
   - 2026-02-09: Stripe describes its homegrown Minions [S98].
   - As of 2026-11-29, Ramp's article metadata says it built its own coding agent [S99].
   - 2025-11-06: Spotify describes its in-house Honk agent [S100].
   - As of 2026-11-29, Claude Code documents customer-run execution for cloud sessions through self-hosted environments [S35].
   - As of 2026-11-29, Cursor documents customer-run tool execution through Self-Hosted Machines [S47].
   - As of 2026-11-29, Factory advertises "On-premise deployment options" among Enterprise features [S57].
   - As of 2026-11-29, Conductor's Cloud FAQ still says it is building a self-hosted cloud offering as part of an Enterprise plan [S17].
   - As of 2026-11-29, Coder lists AI governance in Premium [S84].
   - As of 2026-11-29, Ona advertises governed background agents [S86]; see the signup limitation below.

   **Against**
   - 2026-02-09: Stripe cites its own codebase and libraries as reasons to build [S98].
   - As of 2026-11-29, Coder offers paid AI governance for self-hosted workspaces [S84].
   - As of 2026-11-29, Ona's docs say new customer signup is closed; existing customers and new members of existing organizations can continue using Ona [S86].
   - As of 2026-11-29, GitHub Agent HQ offers enterprise AI controls for third-party coding agents in public preview [S53][S102].
   - As of 2026-11-29, the GitHub Copilot coding agent documents self-hosted Actions runners [S54].
   - As of 2026-11-29, Claude Code's control plane remains Anthropic-hosted when using self-hosted runners [S35].
   - As of 2026-11-29, Cursor retains its hosted agent loop when using a customer worker [S47].
   ```

8. **[BLOCKING — rule 1] The Antigravity log attributes local agents to the wrong page.** The actual issue is the attribution in L568, not Antigravity availability. “Local agents” belongs to [S113] and [S114], not the checked enterprise page. The enterprise docs refer to the organization's Google Cloud project for model access, not a control plane run by the customer. In L568 “| 10 | ADVISORY | Applied, with my wording.” replace the last sentence with `The self-host and licence cells stay UNVERIFIED: [S113] and [S114] describe local agents; the enterprise setup docs describe access to models hosted within an organization's Google Cloud infrastructure. Those are not evidence of a customer-operated control plane.` Add the enterprise URL `https://antigravity.google/docs/enterprise/` to [S114]. In L237 “| Google Antigravity” set only Maturity to `Shipping: public app download and Google Cloud access on eligible plans are documented. The pricing page labels its For Individuals offer "Generally Available"; GA for the other offers and a product-wide GA date are unverified (as of 2026-11-29).` The badge sits on the no-subscription offer, so “offer” is more exact than “plan”.

9. **[BLOCKING — rule 1] The O2b price pro conflates billing units and listing with payment.** Devin says its Teams price is a flat $80 per month, not per seat. The Conductor and Paradev listings are $60 per user per month (Conductor's is archived); HN has a self-reported purchase and planned refund, not a paid-price observation. Replace L335 “Pros: demonstrated willingness to pay”, the R3 handoff at L382 “price anchors”, and L353 “Audience 2 engineering teams” respectively:

   ```markdown
     - Pros: team pricing anchors are $60 per user per month for archived Conductor Teams and Paradev Team at monthly billing, and a flat $80 per month for Devin Teams [S19][S71][S55]. One HN commenter reports an organisation purchase of Conductor Cloud and a planned refund (50370063 [S24]); the amount paid is not stated. OSS install as the funnel.
     - price anchors: archived Conductor Teams and Paradev Team list $60 per user per month [S19][S71]; Devin Teams lists a flat $80 per month [S55]; Superconductor prices by credits without a per-seat fee [S81];
   - Audience 2 engineering teams: **real but contested** — MED, because vendors list commercial team plans [S19][S71][S55] and one user reports a team purchase and a planned refund [S24]; free OSS and vendor bundles put pressure on price, and the original refugee premise is gone [S27].
   ```

   Also replace L300, “For: team plans existed or exist at $50–80”, with these dated observations; the two comments show examples of needs, not a count of the most common losses.

   ```markdown
   **For**
   - As of 2026-11-29, Conductor's archived Teams plan lists $60 per user per month [S19].
   - As of 2026-11-29, Paradev's Team plan lists $60 per user per month at monthly billing [S71].
   - As of 2026-11-29, Devin's Teams plan lists a flat $80 per month [S55].
   - 2026-11-04: one HN commenter reports buying Conductor Cloud for an organisation and planning a refund (50370063 [S24]); no paid amount is stated.
   - 2026-11-04: one HN commenter requests cloud webhooks, workspace/session API and isolated VMs (50370446 [S24]).
   - 2026-11-04: one HN commenter reports moving for multi-machine and remote control (50369888 [S24]).
   ```

   Add `; purchase/refund report: https://hacker-news.firebaseio.com/v0/item/50370063.json` to the [S24] source line. Append to L369 ` In VISION’s Phase 0 bullet beginning "Teams still pay", replace "Teams still pay" with "Listed team prices"; mark Conductor's price as archived and do not present list prices as payments.`

10. **[BLOCKING — rule 1] The edited Audience 1 evidence treats Ona as open to new sales.** Ona's own docs close new customer signup while allowing existing customers and new members of existing organizations to continue. The homepage shows the product and summit, not that it is accepting new customers. Use finding 7's L295–296 replacement. Add to [S86] ` ; signup status: https://ona.com/docs/ona/getting-started`. Replace L267 “Ona sells governed background agents” with three dated bullets: `- As of 2026-11-29, Ona's homepage promotes governed background agents [S86].`, `- As of 2026-11-29, Ona's Background Agents Summit lists talks from Stripe, Uber, Harvey, Cloudflare and Genentech [S86].`, and `- As of 2026-11-29, Ona's docs say new customer signup is closed; existing customers and new members joining existing organizations can continue [S86].` In the L253 Ona row set only Maturity to `Closed to new customer signup; existing organisations can continue (as of 2026-11-29)`. In L329 “Cons: [ADVISORY] Coder, Ona” replace `Coder, Ona and GitHub Agent HQ incumbents` with `Coder and GitHub Agent HQ incumbents (Ona is closed to new customer signup [S86])`. In L363 “What are the prices for Coder Premium AI governance” replace the full bullet with `- What are the prices for Coder Premium AI governance, Orca and Emdash? These were not retrieved. Ona is closed to new customer signup as of 2026-11-29 [S86].` Do not infer a shutdown of existing Ona service or that the Audience 1 MED verdict changes.

11. **[ADVISORY] Mark HN dates as Pacific and separate reports from shipped migration tooling.** As an explicit convention, keep L90's 2026-11-04 Pacific date. Existing labelled dates match Pacific, but only this comment among the compared timestamps distinguishes it from UTC; there was no stated convention. Append to L73 “Sources are the HN threads” the sentence `HN dates in this report use America/Los_Angeles (Pacific time).` Replace L86 “**Migration tooling shipped within a day**” with `**Migration tooling and self-reported rebuilds**`. Keep the literal title and qualify the first observation in L89 “As of 2026-11-29, the repository linked” as `- As of 2026-11-29, the repository linked from the Show HN returns HTTP 404 [S31]; the earlier draft reports a 2026-11-23 check with the same result.` For the date provenance append ` ; comment timestamp: https://hacker-news.firebaseio.com/v0/item/50374304.json` to [S24] and ` ; item metadata and repository link: https://hacker-news.firebaseio.com/v0/item/50407925.json` to [S31]. Neither the 404 nor a thread establishes the rebuild.

12. **[ADVISORY] Make the AI-2 handoff a testable action.** The HLD's Option 4 is for workspace execution, not Coder's native agent loop, so the primary comparator is the workspace API. Replace L390 “**docs/plans/ (owner):**” with `- **docs/plans/ (owner):** in coordination with the HLD owner, update PLAN-000 AI-2 and the source HLD open item to name Coder's Workspace REST API (https://coder.com/docs/reference/api/workspaces) as the execution-substrate comparator with a Paseo-class daemon. Test the documented workspace lifecycle against leases, fencing, outbound-only runners and I2 rather than assuming these properties. Do not use the removed Tasks API [S83] or treat the native Coder Agents API as third-party orchestration [S82][S83]. Keep the same owner, choice and approval dependencies. PLAN-000 cites R1 only through the HLD Inputs line, which correctly names approved v2 while v4 is a draft. No other changed R1 assertion was found in docs/plans/.` Under the existing HLD handoff in L389 add `The HLD's Option 3 reuses daemon plumbing under a baton server; if the hub-reuse alternative is retained, compare it separately against the same requirements.`

13. **[ADVISORY] Finish the moved-source notes for the current Codex and Vibe Kanban references.** The seven listed redirects check out. The extra [S41] URL leads to a legacy-environment page; that page points to the current sharing, network and secret settings. The Vibe Kanban GitHub blob was unavailable in my check, but the same file on GitHub's raw service was readable. Replace L434 “- [S41] https://developers.openai.com/codex/cloud/environments” with `- [S41] https://developers.openai.com/codex/cloud/environments (as of 2026-11-29 redirects with HTTP 308 to the legacy-environment docs at https://learn.chatgpt.com/docs/environments/cloud-environment); current Cloud environments guide: https://learn.chatgpt.com/docs/environments/cloud-environments`. Append ` ; same checked-in guide in raw form: https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/docs/self-hosting/deploy-docker.mdx` to L509, “- [S116] Vibe Kanban self-hosting guide”. In L572 after the seven redirect notes add `The [S41] destination is for legacy environments; the current network and secret settings are documented on the successor guide listed under [S41]. Emdash Classic's worktrees are documented in [S72]; [S73] now describes Emdash 2.0 and links to Classic.`

14. **[ADVISORY] Align Factory's tier name in the comparison table with its source.** In L240 “| Factory [S57][S58]” replace only `≤10 seats Team` with `≤10 seats on Teams`. Keep the correctly attributed Enterprise on-premises claim unchanged. The site's [S57] card is Teams, not Team.

### Rulings on A, B and C

| Item | Ruling and evidence |
|---|---|
| A1 | Accept “dispatch” and “agents on customer-run daemons”. [S67] locates execution and describes what triggers; it does not promise where each provider performs orchestration or inference. My v3 proposed “agent loops” wording was stronger than needed. |
| A2 | Accept the Facts cross-reference rather than duplicate bullets. [S22], [S109] and [S110] support the three dated announcements/notice statements already in Facts; vendor feature overlap has its own documentation and the HN comment is explicitly one person's view. |
| A3 | Keep the combined gap with partial coverage, not a third standalone gap for dispatch and not just two unrelated gaps. VISION needs the combined wording; PRD and HLD already state the gates/audit subset, not the headless-API conjunction. Use finding 5's handoff; do not turn audit export into an open-edition requirement. |
| B1 | Yes, split the bullet, but treat the recipes as optional per-workspace placements. [S64] documents Slack/Linear/GitHub bots and mobile apps; [S65] lists the “VM recipes” category and cloud machine/microVM/Multipass examples. Use finding 6's Facts and Isolation cell. |
| B2 | Yes: change “≤10 seats Team” to “≤10 seats on Teams”. [S57] says Teams and lists up to 10 seats; the Enterprise self-hosting attribution stays. |
| B3 | Yes in substance. [S115]'s “Generally Available” label belongs to the no-subscription For Individuals offer; [S113] and [S115] show shipping/access. It supplies neither a product-wide GA date nor formal GA of organization offers. Call it an offer, not a subscription plan. |
| B4 | Yes: [S37] says Team/Enterprise, then gives explicit exclusions, so replace my loose “eligible … customers” with plan scope and, if needed, the documented exclusions. “Approval-policy check” is accurate. [S52] documents autonomous work and a VM, not the exact “asynchronous” description I proposed. |
| B5 | Yes. AI-2 should name the Workspace REST API as HLD Option 4's execution-substrate comparator and explicitly exclude removed Tasks/native Agents for that test. Keep the HLD and PLAN text in sync; this review does not edit either. |
| B6 | Yes. L295 mixes independently dateable claims, and L296 mixes evidence with inference. Split and date both; source Ona's actual availability, and separate vendor control-plane evidence from the cooperation inference. |
| C1 | Accept the Paseo PR example and retain MED for a bounded native gate/system-audit gap. A posted review with write permission is not required approval or a merge check. No documented Paseo enforcement was found on the complete English set. Orca prevents the joint negative as written: GitHub enforces required reviews/checks, Orca tasks have decision gates, and diff attribution is exportable. Credit each without confusing it with the combined gap. |
| C2 | Yes: use the exact heading “Keys and audit trails” and describe the four attributed actions, not an exportable audit log. The apparent two hits are the same heading in content and TOC; see finding 1 for exact wording. |
| C3 | Not supported by that page. [S113] and [S114] say “local agents”; the enterprise page documents access to models in an organization's Google Cloud infrastructure. Neither is proof of a customer-run control plane; exact replacement in finding 8. |
| C4 | Keep November 4 if Pacific is declared: item 50374304 is Nov 4 at 18:21:29 Pacific, Nov 5 at 02:21:29 UTC. HN launch, announcement, Show HN and reversal dates checked also match Pacific, but do not distinguish the two conventions. The draft did not explicitly state one. |
| C5 | Use the registry's “VM recipes”, not “machine plugins”; the moved registry, home page and README give zero whole-phrase hits for the latter in the fetched text. Replace the R3 phrase as in finding 6: local server is separate from optional cloud or local VM placement. |
| C6 | L88 is one quoted title. All new/edited primary Facts assertions have a bullet, section or reported date, but L295 explicitly dates only Factory; L296 needs its linked split. Also split the independent terms in L161, L176, L178, L185 and L186; don't split a feature list within a literal quotation or the terms of a single tier. |
| C7 | Add O6 (build the missing gates, audit and headless interface atop or into an existing open hub). O5 as written conflates adopting with engineering an extension and its “zero build cost” does not travel. Keep the O1 audience preference but compare substrates before choosing; keep O2a the sole bracketed blocking con and only elimination. |
| C8 | Keep the Nov 29 draft date, Nov 23 baseline, v2 approval and MED/MED/LOW audience confidence. Fix audience 2's price evidence, Ona signup availability, the AI-2/HLD handoff, Orca vocabulary and R3 price/gap copy; the split runner/model questions stand. The seven redirects are correct; add the independently seen [S41] legacy/current split, [S116] raw fallback, and distinguish [S73] from Classic [S72]. The R3 ownership-risk bullet should mention the temporary extension so the notice is not the latest apparent state. |

### Disposition of v3 re-check findings

| v3 finding | Status | Evidence and scope |
|---|---|---|
| 1 | Partly | Paseo coverage, fees, scoped dispatch and removal of LOW confirmed; revise the analysis for Orca and state handoff scope exactly. |
| 2 | Partly | The two live §4 quotes are valid; the reaffirmed historical log still prints the fused quotation. |
| 3 | Closed | Features separated from acquisitions and model access; dated source facts suffice. |
| 4 | Closed | [S13] supports the adjacent SDK terms/pause; [S110] covers model supply and temporary extension, not runner permissions. |
| 5 | Closed | [S112] says the relay claims the session and requests provisioning; the provider worker runs the tool calls, with orchestration/inference provider-side. |
| 6 | Partly | HIGH for basic local substitutability now has concrete support [S61][S66][S70][S74][S78], but the two monetisation failures survive in O2b and the R3 handoff. |
| 7 | Partly | The original title, pricing and product groups were mostly split; dated HN wording is valid in Pacific time. New Hub bundles and the edited Factory/Audience 1 bullets still need rule 3 fixes. |
| 8 | Closed | [S83] redirects to Agents and linked migration confirms deprecation and removal of Tasks and its API. Facts/table distinguish Agents, third-party workspace tools and Relay. |
| 9 | Closed | Enterprise deployment wording in §3a, §5 and 3e is clearly an advertised option, not proof of a shipped on-premises control plane. Correct the separate tier-name nit. |
| 10 | Partly | Maturity now has the documented individual-offer GA badge and distinguishes broader status. The updated review log cites the wrong page for local agents; retain UNVERIFIED on control plane/licence. |
| 11 | Closed | The visible YC badge says “Acquired”; the Conductor homepage link corroborates the joining announcement, not legal close terms or a new event. |
| 12 | Closed | Meta conditions Workflows on both engine and rollout; no unsupported standalone row. T3's raw README confirms the exact integrations list; Superconductor's card lists the Muse plan separately from its API-key providers. |
| 13 | Closed | §3's baseline and exceptions are explicit. A refreshed star snapshot is not needed to check the original observation. |

### Source audit

All evidence rows below are my own `curl -LsS --compressed` fetches on 2026-11-29; sizes are decoded response bytes, not wire lengths. Lead copies and checks were comparison aids, not substitutes for the rows below. A 404 or 503 is classified only as that HTTP observation. The two doc inventories are exact English sitemap path matches: 25/25 Hub (11 nested), 9/9 SDK and 63/63 Orca `/docs` pages (including `/docs` itself). The Hub landing page is outside its 25-doc count, making 26 Hub inputs; adding nine SDK pages gives 35, with OpenAPI separate. Orca's home, bots and enterprise pages are three supplemental inputs. Search used visible text, whole-word and phrase patterns (including merge variants, approvals, checks, audit, export, transcript and branch protection), with full HTML/official Markdown and surrounding hits for disputed claims. These are documentation results, not deployment tests or proof a capability could not be configured.

| Source | Requested URL or verified official destination | Copy / tool | HTTP / decoded bytes | Checked | Result |
|---|---|---|---:|---|---|
| S1 | <https://www.ycombinator.com/companies/conductor> | Reviewer / curl compressed | 200, 124,827 B | YC description and badge | Mac description; Acquired is YC’s label, not deal terms |
| S2 | <https://hacker-news.firebaseio.com/v0/item/44594584.json> | Reviewer / curl compressed | 200, 960 B | Original Show HN timestamp | Jul 17 PT and UTC |
| S3 | <https://www.conductor.build/changelog> | Reviewer / curl compressed | 200, 109,992 B | Conductor changelog | Releases continued after the reversal |
| S6 | <https://www.conductor.build> → <https://www.conductor.build/> | Reviewer / curl compressed | 200, 109,437 B | Title and announcement link | Cloud title and link corroborate different statements |
| S13 | <https://www.conductor.build/blog/claude-subscription-update> | Reviewer / curl compressed | 200, 38,639 B | Claude Agent SDK subscription policy | Conductor said it applied; changes delayed, not runner permission |
| S15 | <https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud> | Reviewer / curl compressed | 200, 61,091 B | Cloud API examples | Vendor says people built UI clients and internal tools |
| S17 | <https://www.conductor.build/docs/cloud/faq> | Reviewer / curl compressed | 200, 150,038 B | Cloud self-host scope | FAQ says Enterprise offering is still being built |
| S19 | <http://web.archive.org/web/20260929175413/https://www.conductor.build/pricing> | Reviewer / curl compressed | 200, 67,843 B | Archived Teams price | $60 per user per month, not proof of payment |
| S20 | <https://docs.conductor.build/api> → <https://www.conductor.build/docs/api> | Reviewer / curl compressed | 200, 260,683 B | Cloud API scope | Workspace/session endpoints, read-only SQL search and MCP |
| S22 | <https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta> | Reviewer / curl compressed | 200, 41,980 B | Public joining announcement | 0.93.0 records the Nov 4 announcement, not closing terms |
| S23 | <http://web.archive.org/web/20261106225120/https://www.conductor.build/announcement> | Reviewer / curl compressed | 200, 60,688 B | Archived announcement | Original shutdown schedule, not what actually happened |
| S24 | <https://news.ycombinator.com/item?id=50369503> | Reviewer / curl compressed | 200, 294,974 B | Announcement thread | Comments are self-reports |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50374171.json> | Reviewer / curl compressed | 200, 191 B | Desktop comparison | One comment’s opinion |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50369503.json> | Reviewer / curl compressed | 200, 835 B | Announcement timestamp | Nov 4 PT and UTC |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50374304.json> | Reviewer / curl compressed | 200, 312 B | Comment body, author’s report, timestamp | Nov 4 PT / Nov 5 UTC; not verified rebuild |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50370063.json> | Reviewer / curl compressed | 200, 369 B | Team Cloud purchase and refund report | No disclosed price |
| S27 | <https://www.conductor.build/changelog/0.94.2-conductor-is-back> | Reviewer / curl compressed | 200, 37,068 B | Reversal | Official 0.94.2 confirms Conductor is back |
| S29 | <https://news.ycombinator.com/item?id=50473888> | Reviewer / curl compressed | 200, 27,929 B | Reversal thread | Audience context, not adoption statistics |
| S29 | <https://hacker-news.firebaseio.com/v0/item/50473888.json> | Reviewer / curl compressed | 200, 344 B | Reversal thread date | Nov 12 PT and UTC |
| S29 | <https://hacker-news.firebaseio.com/v0/item/50477646.json> | Reviewer / curl compressed | 200, 234 B | Owner/trust objections | Self-reported; a residual pitch is not a shutdown |
| S30 | <https://docs.paradev.com/migrate-from-conductor> | Reviewer / curl compressed | 200, 583,660 B | Migration docs | Exact cited URL confirms import/mappings; not proof of ship time |
| S31 | <https://news.ycombinator.com/item?id=50407925> | Reviewer / curl compressed | 200, 6,761 B | Show HN | Submission exists; its title is its author’s claim |
| S31 | <https://hacker-news.firebaseio.com/v0/item/50407925.json> | Reviewer / curl compressed | 200, 1,276 B | Title, timestamp and actual repository URL | Exact title prefixed by Show HN; Nov 7 PT and UTC |
| S31 | <https://github.com/jahala/conducted/> | Reviewer / curl compressed | 404, 223,271 B | Open the linked repository | Exact linked repo returned 404; rebuild remains unverified |
| S34 | <https://code.claude.com/docs/en/claude-code-on-the-web> | Reviewer / curl compressed | 200, 433,664 B | Cloud execution | Isolated managed VM; customer setup is separate |
| S35 | <https://code.claude.com/docs/en/self-hosted-environments> | Reviewer / curl compressed | 200, 280,107 B | Runner boundary | Customer executes; Anthropic keeps the hosted control plane |
| S36 | <https://code.claude.com/docs/en/desktop> | Reviewer / curl compressed | 200, 1,377,545 B | Desktop sessions and diff/PR features | Parallel sessions with optional worktree isolation |
| S37 | <https://code.claude.com/docs/en/claude-ship> | Reviewer / curl compressed | 200, 253,618 B | Plans and feature status | Team/Enterprise, GA review, beta Steward and Approvals |
| S37 | <https://code.claude.com/docs/en/claude-ship.md> | Reviewer / curl compressed | 200, 7,884 B | Exact policy and exclusions | Pull-request policy check; ZDR, HIPAA and key exclusions stated |
| S38 | <https://code.claude.com/docs/en/common-workflows> | Reviewer / curl compressed | 200, 579,807 B | Scheduled tasks | Cloud routines documented |
| S39 | <https://github.com/anthropics/claude-code> | Reviewer / curl compressed | 200, 266,285 B | License location | Use the raw license for the text |
| S39 | <https://raw.githubusercontent.com/anthropics/claude-code/main/LICENSE.md> | Reviewer / curl compressed | 200, 150 B | License text | All rights reserved |
| S40 | <https://developers.openai.com/codex/cloud> → <https://learn.chatgpt.com/docs/cloud> | Reviewer / curl compressed | 200, 417,230 B | Codex Cloud and review | 308 then 200; own workspace; GitHub/GitLab and review documented |
| S41 | <https://developers.openai.com/codex/cloud/environments> → <https://learn.chatgpt.com/docs/environments/cloud-environment> | Reviewer / curl compressed | 200, 396,459 B | Former Codex environments link | 308 then 200; legacy guide explicitly links the current one |
| S41 | <https://learn.chatgpt.com/docs/environments/cloud-environments> | Reviewer / curl compressed | 200, 524,356 B | Current Codex cloud environments | Published environments, network access and secrets documented |
| S42 | <https://developers.openai.com/codex/app/worktrees> → <https://learn.chatgpt.com/docs/environments/git-worktrees> | Reviewer / curl compressed | 200, 435,307 B | Worktrees and mobile control | 308 then 200; connected computer/remote environment |
| S46 | <https://cursor.com/docs/cloud-agent> | Reviewer / curl compressed | 200, 320,357 B | Cursor cloud isolation and parallel runs | Isolated VMs and parallel execution |
| S47 | <https://cursor.com/docs/cloud-agent/self-hosted> | Reviewer / curl compressed | 200, 445,556 B | Customer-hosted worker | Provider retains inference/planning/agent loop |
| S48 | <https://cursor.com/pricing> | Reviewer / curl compressed | 200, 332,593 B | Pricing table | Teams $30+/user/month; custom Enterprise |
| S49 | <https://geminicli.com/docs/core/subagents> → <https://geminicli.com/docs/core/subagents/> | Reviewer / curl compressed | 200, 195,250 B | Gemini CLI subagents | Documented |
| S50 | <https://geminicli.com/docs/cli/git-worktrees> → <https://geminicli.com/docs/cli/git-worktrees/> | Reviewer / curl compressed | 200, 112,694 B | Gemini CLI worktrees | Experimental |
| S51 | <https://github.com/google-gemini/gemini-cli> | Reviewer / curl compressed | 200, 435,182 B | Gemini CLI license | Apache-2.0 |
| S52 | <https://jules.google/docs> | Reviewer / curl compressed | 200, 39,069 B | Jules description and VM | Experimental and autonomous; not the proposed async wording |
| S52 | <https://jules.google/> | Reviewer / curl compressed | 200, 35,507 B | Jules homepage vs docs | Use the docs for the description/VM |
| S53 | <https://github.blog/news-insights/company-news/welcome-home-agents/> | Reviewer / curl compressed | 200, 200,611 B | Agent HQ announcement | Cross-vendor announcement is not broad GA |
| S54 | <https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent> → <https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github> | Reviewer / curl compressed | 200, 694,061 B | GitHub agent environment | 301 then 200; Copilot coding agent supports self-hosted Actions runners; do not generalize to every preview integration |
| S55 | <https://devin.ai/pricing> | Reviewer / curl compressed | 200, 281,809 B | Devin prices and concurrency | Teams is flat $80/month; up to 100; session limits described |
| S56 | <https://docs.devin.ai/enterprise/vpc/overview> → <https://docs.devin.ai/enterprise/deployment/overview> | Reviewer / curl compressed | 200, 518,218 B | Devin hosted network boundary | 308 then 200; VPC/PrivateLink/IPSec; Cognition retains brain |
| S57 | <https://factory.ai/pricing> → <https://factory.com/pricing> | Reviewer / curl compressed | 200, 368,773 B | Factory plan cards | Teams, up to 10; Business audit; Enterprise advertises on-premises |
| S58 | <https://docs.factory.ai/web/getting-started/overview> → <https://docs.factory.com/factory-app/overview> | Reviewer / curl compressed | 200, 182,014 B | Factory App docs | Two 308s then 200; local/cloud computers and Workstreams documented |
| S61 | <https://github.com/pingdotgg/t3code> | Reviewer / curl compressed | 200, 347,688 B | T3 repository | Worktrees and open code; use raw README for exact agents |
| S61 | <https://raw.githubusercontent.com/pingdotgg/t3code/main/README.md> | Reviewer / curl compressed | 200, 6,678 B | T3 list | Exact sequence, including Muse Code, fx and any ACP agent |
| S62 | <https://t3.codes> → <https://t3.codes/> | Reviewer / curl compressed | 200, 90,756 B | T3 quote continuity | Redistribution line crosses only inline strong; MIT badge separate |
| S63 | <https://github.com/stablyai/orca> | Reviewer / curl compressed | 200, 410,279 B | Orca repo | Worktrees, bots, mobile and runtime; not the machine-plugins phrase |
| S63 | <https://orca.dev/docs/activity> | Reviewer / curl compressed | 200, 122,368 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/claude-code> | Reviewer / curl compressed | 200, 120,337 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/codex> | Reviewer / curl compressed | 200, 127,945 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/codex-hot-swap> | Reviewer / curl compressed | 200, 121,485 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/cursor-cli> | Reviewer / curl compressed | 200, 117,461 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/glm-agent> | Reviewer / curl compressed | 200, 154,186 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/hibernation> | Reviewer / curl compressed | 200, 127,647 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/hooks-memory> | Reviewer / curl compressed | 200, 120,368 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/native-chat> | Reviewer / curl compressed | 200, 179,073 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/session-history> | Reviewer / curl compressed | 200, 135,746 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/supported> | Reviewer / curl compressed | 200, 137,600 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/agents/usage-tracking> | Reviewer / curl compressed | 200, 126,592 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/android-apk> | Reviewer / curl compressed | 200, 119,050 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/bots> | Reviewer / curl compressed | 200, 145,035 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/bots/connectors> | Reviewer / curl compressed | 200, 143,061 B | Orca code-host connector | Distinguishes prompted approval/merge from what Orca enforces |
| S63 | <https://orca.dev/docs/bots/import> | Reviewer / curl compressed | 200, 126,146 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/bots/security> | Reviewer / curl compressed | 200, 144,834 B | Orca security | Separate prompt-level bot directions from enforced boundaries |
| S63 | <https://orca.dev/docs/bots/use-cases> | Reviewer / curl compressed | 200, 157,078 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/browser/design-mode> | Reviewer / curl compressed | 200, 121,211 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/browser/overview> | Reviewer / curl compressed | 200, 141,918 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/browser/profiles> | Reviewer / curl compressed | 200, 121,765 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/cli/automations> | Reviewer / curl compressed | 200, 188,351 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/cli/computer-use> | Reviewer / curl compressed | 200, 154,040 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/cli/orchestration> | Reviewer / curl compressed | 200, 244,535 B | Orca orchestration | Coordinator decision blocks a task; supervised workers and JSON interface |
| S63 | <https://orca.dev/docs/cli/overview> | Reviewer / curl compressed | 200, 150,043 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/cli/reference> | Reviewer / curl compressed | 200, 449,363 B | Orca CLI reference | Running runtime, including headless; do not equate with Conductor REST |
| S63 | <https://orca.dev/docs/cli/skills> | Reviewer / curl compressed | 200, 184,350 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/cli/worktree-checkpoints> | Reviewer / curl compressed | 200, 128,450 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/editing/file-explorer> | Reviewer / curl compressed | 200, 124,305 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/editing/markdown> | Reviewer / curl compressed | 200, 129,719 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/editing/monaco> | Reviewer / curl compressed | 200, 125,403 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/editing/viewers> | Reviewer / curl compressed | 200, 129,896 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/first-session> | Reviewer / curl compressed | 200, 125,848 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/github-errors> | Reviewer / curl compressed | 200, 157,622 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/install> | Reviewer / curl compressed | 200, 130,691 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/migrate-from-conductor> | Reviewer / curl compressed | 200, 165,656 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/mobile> | Reviewer / curl compressed | 200, 165,080 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/model/agents-sessions> | Reviewer / curl compressed | 200, 132,924 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/model/quick-open> | Reviewer / curl compressed | 200, 128,124 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/model/session-restore> | Reviewer / curl compressed | 200, 125,172 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/model/tabs-panes-splits> | Reviewer / curl compressed | 200, 126,519 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/model/worktrees> | Reviewer / curl compressed | 200, 171,480 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/notifications> | Reviewer / curl compressed | 200, 121,837 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/recipes/design-mode-fix> | Reviewer / curl compressed | 200, 117,056 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/recipes/jump-worktrees> | Reviewer / curl compressed | 200, 117,161 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/recipes/parallel-agents> | Reviewer / curl compressed | 200, 117,503 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/recipes/remote-worktrees> | Reviewer / curl compressed | 200, 117,888 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/recipes/review-ai-diff> | Reviewer / curl compressed | 200, 116,969 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/remote-servers> | Reviewer / curl compressed | 200, 177,527 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/review/annotate-ai-diff> | Reviewer / curl compressed | 200, 121,121 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/review/attribution> | Reviewer / curl compressed | 200, 116,562 B | Orca diff attribution | Can export diff metadata; not a system audit export |
| S63 | <https://orca.dev/docs/review/commit-push> | Reviewer / curl compressed | 200, 136,250 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/review/diff-viewer> | Reviewer / curl compressed | 200, 122,107 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/review/github> | Reviewer / curl compressed | 200, 136,730 B | Orca hosted PR review | GitHub applies required checks/reviews for auto-merge |
| S63 | <https://orca.dev/docs/review/jira> | Reviewer / curl compressed | 200, 127,921 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/review/linear> | Reviewer / curl compressed | 200, 124,681 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/settings> | Reviewer / curl compressed | 200, 190,467 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/ssh> | Reviewer / curl compressed | 200, 151,094 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/telemetry> | Reviewer / curl compressed | 200, 132,747 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/terminal> | Reviewer / curl compressed | 200, 151,619 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/troubleshooting> | Reviewer / curl compressed | 200, 134,629 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/docs/ways-to-run> | Reviewer / curl compressed | 200, 147,107 B | Full Orca English documentation search | Included in bounded scan; see decisive pages separately |
| S63 | <https://orca.dev/sitemap.xml> | Reviewer / curl compressed | 200, 120,052 B | Orca page inventory | 63 English /docs URLs including index; all fetched |
| S63 | <https://orca.dev/bots> | Reviewer / curl compressed | 200, 315,742 B | Orca bots product page | Separate product page; provider, workspace and trigger overlap |
| S63 | <https://orca.dev/docs> | Reviewer / curl compressed | 200, 121,132 B | Orca documentation index | Included in complete English Orca docs scan |
| S63 | <https://raw.githubusercontent.com/stablyai/orca/main/README.md> | Reviewer / curl compressed | 200, 21,678 B | Orca raw README | Supports product concepts; not the disputed phrase |
| S64 | <https://www.onorca.dev> → <https://orca.dev/?__orca_moved=1&> | Reviewer / curl compressed | 200, 722,129 B | Orca home | 307 then 200; worktrees, bots, iOS and Android |
| S65 | <https://www.onorca.dev/plugins?kind=machines> → <https://orca.dev/plugins?__orca_moved=1&kind=machines> | Reviewer / curl compressed | 200, 3,943,167 B | Orca moved registry | 307 then 200; VM recipes, cloud machine and microVM; no machine-plugins phrase |
| S65 | <https://canonical.com/multipass/docs/latest/> | Reviewer / curl compressed | 200, 54,750 B | Multipass VM documentation | Local virtual-machine runtime |
| S65 | <https://orca.dev/plugins/stablyai/orca-plugins/orca-multipass-recipes> | Reviewer / curl compressed | 200, 120,383 B | Orca Multipass recipe | Disposable Multipass workspace option |
| S65 | <https://orca.dev/plugins?kind=machines> | Reviewer / curl compressed | 200, 3,943,794 B | Canonical Orca registry | Same category and cloud recipe evidence |
| S66 | <https://github.com/getpaseo/paseo> | Reviewer / curl compressed | 200, 379,723 B | Paseo repo | Daemon, worktrees and current integrations |
| S66 | <https://raw.githubusercontent.com/getpaseo/paseo/main/LICENSE> | Reviewer / curl compressed | 200, 11,708 B | Paseo license | Apache-2.0 |
| S66 | <https://raw.githubusercontent.com/getpaseo/paseo/main/README.md> | Reviewer / curl compressed | 200, 10,499 B | Paseo raw README | Multiple providers plus per-worktree sessions |
| S67 | <https://paseo.sh/sitemap.xml> | Reviewer / curl compressed | 200, 112,346 B | Paseo page inventory | 25 English Hub docs, 11 nested; 9 English SDK docs; all fetched; decoded sitemap retained without header |
| S67 | <https://paseo.sh/> | Reviewer / curl compressed | 200, 491,541 B | Paseo home | MCP/CLI/SDK; do not reinsert the unsupported 35+ count |
| S67 | <https://paseo.sh/hub> | Reviewer / curl compressed | 200, 168,492 B | Hub and pricing | Customer daemons, dispatch and shared runs; free self-hosted; hosted Free and $15 Pro |
| S67 | <https://paseo.sh/docs/hub/activity> | Reviewer / curl compressed | 200, 53,705 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/api> | Reviewer / curl compressed | 200, 60,739 B | Hub API scope and audit wording | Key attribution; audit heading plus TOC repeat only |
| S67 | <https://paseo.sh/docs/hub/concepts> | Reviewer / curl compressed | 200, 55,709 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/configuration> | Reviewer / curl compressed | 200, 55,282 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/configuration/reference> | Reviewer / curl compressed | 200, 63,820 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/daemons> | Reviewer / curl compressed | 200, 57,953 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/faq> | Reviewer / curl compressed | 200, 57,773 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/github> | Reviewer / curl compressed | 200, 54,908 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/hosted> | Reviewer / curl compressed | 200, 49,683 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub> | Reviewer / curl compressed | 200, 53,041 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/quickstart> | Reviewer / curl compressed | 200, 56,477 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/security> | Reviewer / curl compressed | 200, 58,830 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/self-hosting> | Reviewer / curl compressed | 200, 60,686 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/self-hosting/discord-app> | Reviewer / curl compressed | 200, 52,947 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/self-hosting/github-app> | Reviewer / curl compressed | 200, 55,623 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/self-hosting/linear-app> | Reviewer / curl compressed | 200, 53,469 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/self-hosting/slack-app> | Reviewer / curl compressed | 200, 54,671 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/tools> | Reviewer / curl compressed | 200, 55,156 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers> | Reviewer / curl compressed | 200, 65,338 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers/discord> | Reviewer / curl compressed | 200, 54,934 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers/linear> | Reviewer / curl compressed | 200, 58,540 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers/schedules> | Reviewer / curl compressed | 200, 57,339 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers/slack> | Reviewer / curl compressed | 200, 55,334 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/docs/hub/triggers/webhooks> | Reviewer / curl compressed | 200, 58,141 B | Full English Hub documentation search | Included in bounded scan; relevant matches assessed in context |
| S67 | <https://paseo.sh/pricing> | Reviewer / curl compressed | 404, 25,965 B | Off-path price probe | 404 is not absence; use the Hub landing page |
| S67 | <https://paseo.sh/docs/sdk/agents> | Reviewer / curl compressed | 200, 62,899 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/events> | Reviewer / curl compressed | 200, 60,723 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk> | Reviewer / curl compressed | 200, 51,107 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/provider-options> | Reviewer / curl compressed | 200, 60,058 B | SDK merge/gate matches | Config merges and shell permission gate, not candidate-change gates |
| S67 | <https://paseo.sh/docs/sdk/providers> | Reviewer / curl compressed | 200, 55,106 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/quickstart> | Reviewer / curl compressed | 200, 53,814 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/recipes> | Reviewer / curl compressed | 200, 54,324 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/reference> | Reviewer / curl compressed | 200, 80,420 B | Full English SDK documentation search | Included in bounded scan; daemon SDK is not Hub API |
| S67 | <https://paseo.sh/docs/sdk/workspaces> | Reviewer / curl compressed | 200, 57,175 B | SDK workspace scope | Daemon-owned workspace, not a Hub REST workspace endpoint |
| S67 | <https://hub.paseo.sh/api/openapi.json> | Reviewer / curl compressed | 200, 36,927 B | Hub OpenAPI paths | 13 paths; no workspace admin, session messages or transcript query |
| S68 | <https://github.com/herdrdev/herdr> | Reviewer / curl compressed | 200, 312,987 B | Herdr repository | Product context for as-is option; not proof of the complete conjunction |
| S70 | <https://github.com/ParadevAI/Paradev> | Reviewer / curl compressed | 200, 421,765 B | Paradev repo | Local worktrees and platform context |
| S70 | <https://raw.githubusercontent.com/ParadevAI/Paradev/main/README.md> | Reviewer / curl compressed | 200, 28,063 B | Paradev raw README | Multi-agent worktrees and automation interfaces |
| S71 | <https://paradev.com/pricing> | Reviewer / curl compressed | 200, 620,429 B | Paradev pricing and FAQ | Monthly Team $60/user; cloud quota and enterprise controls; reviewed self-host claim |
| S72 | <https://github.com/generalaction/emdash> | Reviewer / curl compressed | 200, 303,844 B | Emdash Classic repo | Isolated Git worktrees documented in Classic |
| S73 | <https://emdash.sh> → <https://emdash.com/> | Reviewer / curl compressed | 200, 54,528 B | Emdash destination | 301 then 200; 2.0 early access and separate Classic; no worktree test expected here |
| S74 | <https://github.com/BloopAI/vibe-kanban> | Reviewer / curl compressed | 200, 347,911 B | Vibe Kanban repo | Sunsetting banner and multi-agent/local worktree product |
| S74 | <https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/README.md> | Reviewer / curl compressed | 200, 8,588 B | Vibe Kanban raw README | Banner and documented developer workflow |
| S75 | <http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown> | Reviewer / curl compressed | 200, 43,344 B | Archived Vibe Kanban company shutdown notice | Business-model reason expressly stated; project continuing |
| S76 | <https://github.com/terragon-labs/terragon-oss> | Reviewer / curl compressed | 200, 275,630 B | Terragon repo | Shutdown snapshot; inspected README does not state the cause |
| S78 | <https://github.com/smtg-ai/claude-squad> | Reviewer / curl compressed | 200, 315,406 B | Claude Squad repo | Multiple agent CLIs and per-task isolation; AGPL |
| S81 | <https://superconductor.com/pricing> → <https://www.superconductor.com:443/pricing> | Reviewer / curl compressed | 200, 303,243 B | Superconductor pricing | Muse plan; separate list of eight key providers; credits, not per seat |
| S82 | <https://coder.com/docs/ai-coder> | Reviewer / curl compressed | 200, 188,379 B | Coder AI product and Relay boundary | Separate Agent API, hosted provider orchestration and workspace execution |
| S83 | <https://coder.com/docs/ai-coder/agents> | Reviewer / curl compressed | 200, 244,111 B | Coder Agents docs | Native, self-hosted loop and API; not a multi-provider CLI wrapper |
| S83 | <https://coder.com/docs/ai-coder/tasks> → <https://coder.com/docs/ai-coder/agents> | Reviewer / curl compressed | 200, 244,111 B | Former Coder Tasks URL | Redirects; does not make Tasks current |
| S83 | <https://coder.com/docs/ai-coder/agents/tasks-to-chats-migration/> | Reviewer / curl compressed | 200, 475,366 B | Coder Tasks migration | Explicitly deprecated and removed, including API |
| S83 | <https://coder.com/docs/reference/api/workspaces> | Reviewer / curl compressed | 200, 401,351 B | Coder Workspace REST reference | Distinct workspace lifecycle surface, not a spike result |
| S84 | <https://coder.com/pricing> | Reviewer / curl compressed | 200, 266,698 B | Coder plan comparison | Third-party workspace CLIs and Premium governance; Community audit logging not listed |
| S85 | <https://github.com/coder/coder> | Reviewer / curl compressed | 200, 422,929 B | Coder repo | Community AGPL-3.0 basis |
| S86 | <https://ona.com> → <https://ona.com/> | Reviewer / curl compressed | 200, 317,064 B | Ona product/summit | Product and event evidence, not new-customer eligibility |
| S86 | <https://ona.com/docs> → <https://ona.com/docs/ona/getting-started> | Reviewer / curl compressed | 200, 197,569 B | Ona signup docs | Closed to new customer signup; existing orgs can continue |
| S86 | <https://ona.com/stories/ona-joins-openai> | Reviewer / curl compressed | 200, 148,203 B | Ona acquisition statement | Separately dated closing statement; not substitute for availability notice |
| S98 | <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents> | Reviewer / curl compressed | 200, 79,299 B | Stripe Minions | Vendor’s own build evidence and attributed weekly count |
| S99 | <https://builders.ramp.com/post/why-we-built-our-background-agent> | Reviewer / curl compressed | 200, 5,654 B | Ramp meta description | Own-agent and early-access wording; article body not relied on |
| S100 | <https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1> | Reviewer / curl compressed | 200, 111,714 B | Spotify Honk | Vendor’s own build evidence and attributed merged-PR count |
| S102 | <https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents> | Reviewer / curl compressed | 200, 635,217 B | GitHub third-party agents | Public preview and administrative enablement |
| S109 | <https://cursor.com/blog/joining-spacex> | Reviewer / curl compressed | 200, 141,745 B | Cursor ownership announcement | Date of announcement, not independently verified closing |
| S110 | <https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/> | Reviewer / curl compressed | 200, 356,989 B | OpenAI supply notice and update | Change-of-control rationale and temporary extension; not runner permission |
| S111 | <https://cursor.com> → <https://cursor.com/> | Reviewer / curl compressed | 200, 585,924 B | Cursor homepage model list | Vendors offered on page; not a contract guarantee |
| S112 | <https://coder.com/docs/ai-coder/agent-relay> | Reviewer / curl compressed | 200, 197,471 B | Coder Agent Relay | Relay claims/requisitions; provider worker executes calls; beta/Premium and provider tiers |
| S113 | <https://antigravity.google> → <https://antigravity.google/> | Reviewer / curl compressed | 200, 219,391 B | Antigravity home | Public download and local agents |
| S114 | <https://antigravity.google/docs/overview> | Reviewer / curl compressed | 200, 336,087 B | Antigravity overview | Isolated Git worktrees and local agents; customer-run control plane not established |
| S114 | <https://antigravity.google/docs/enterprise/> | Reviewer / curl compressed | 200, 223,998 B | Antigravity enterprise setup | Org Cloud model access; zero visible exact local-agents phrase |
| S115 | <https://antigravity.google/pricing> | Reviewer / curl compressed | 200, 188,088 B | Price and availability cards | GA badge scoped to no-subscription For Individuals; organization offers separate |
| S116 | <https://github.com/BloopAI/vibe-kanban/blob/main/docs/self-hosting/deploy-docker.mdx> | Reviewer / curl compressed | 503, 56,635 B | Vibe Kanban GitHub blob | 503; no substantive evidence from this response |
| S116 | <https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/docs/self-hosting/deploy-docker.mdx> | Reviewer / curl compressed | 200, 12,934 B | Same checked-in Docker guide | Documents hosted cloud ending and self-hosted organisations/projects/issues |
| S117 | <https://dev.meta.ai/docs/muse-code> | Reviewer / curl compressed | 200, 309,810 B | Muse docs | Engine and rollout conditions are explicit |
| S118 | <https://registry.npmjs.org/@getpaseo/hub> | Reviewer / curl compressed | 200, 53,834 B | Hub npm package record | First publish, Apache-2.0 and latest version on the fetched record |
| S119 | <https://orca.dev/enterprise> | Reviewer / curl compressed | 200, 76,177 B | Orca Enterprise page | Customer-hostable open server, PRs and activity attribution claims |
| S120 | <https://paseo.sh/docs/hub/triggers/github> | Reviewer / curl compressed | 200, 61,807 B | GitHub-ready-for-review example | Scoped write access to post review; no required approval/merge mechanism in example |
| S120 | <https://paseo.sh/docs/hub/triggers/github.md> | Reviewer / curl compressed | 200, 8,247 B | Same PR recipe, official Markdown | Confirmed permission and prompt in YAML context |

### Learnings / mistakes

- My v3 “customer-side agent loops”, “eligible … customers” and “asynchronous” replacements were stronger or less precise than the primary pages; verify replacements as strictly as the text under review.
- My first-pass Hub main-content extraction counted the heading once; raw HTML resolves the second visible hit as a table-of-contents link, not evidence of a second audit surface.
- An extra off-path Paradev lookup returned 404. The actual cited migration URL returned 200; a guessed URL does not test the claim.
- The Show HN linked repository must come from the item JSON. I rechecked that exact URL rather than counting an unrelated repository 404, and the timestamp is not the event's independent verification.
- Sitemap enumeration turned up nested docs and competitor functionality the first audit omitted; read context around matches and distinguish host-enforced merge rules, task gates, attribution export and system audit.
- The author fixed the live T3 quotation but left the old affirmative splice in the response log; a pointer is not a correction of literal attribution.
- Review-log statements need the same evidence check as their target cells: an enterprise model-access page does not become evidence for local execution.
- The lead's T3-list and Emdash-worktree failed probes used the wrong extraction or surface; the raw README and the separate Classic repo resolve them.
- Quoted plan prices are not amounts paid, and a team-flat price cannot become a seat-price anchor.

## Confirmation of v5 (DRAFT v5, 2026-11-29)
Reviewer: GPT-6.2 Sol. Author (v2–v5): Opus 5.5.
An earlier GPT-6.2 Sol thread began this confirmation and stopped without a verdict. I checked every finding, ruling and disposition below in this thread against the draft, its predecessors and the source copies identified in the audit.

### Verdict

**REVISE. Keep v2 as the approved version.** Six blocking findings remain: compound Facts and five source-scope or quotation errors. The underlying MED judgment on the combined open-edition gap and the options verdict survive. Of the 14 v4 findings, 12 are closed and 2 are partly closed (7 and 9). The advisory items do not determine the verdict.

### Findings and exact fixes

1. **[BLOCKING — rule 3] Changed Facts still group independent assertions.** The author fixed the cited v4 Factory, Paseo and registry history groups and most of the Audience 1 groups. Two correct quotations in one bullet do not make its two assertions one Fact; conversely, a continuous quote is not a splice just because a bullet needs splitting. Use these replacements:

   At `- Docs: "Conductor lets you run`, replace the line with:

   ```markdown
   - As of 2026-11-29, Conductor's docs say "Conductor lets you run Claude Code, Codex, Cursor, and OpenCode in parallel." [S7]
   - As of 2026-11-29, Conductor's docs say "Each task gets its own workspace, branch, files, terminal, diff, and review path." [S7]
   ```

   At `- Claude Code cloud sessions run on vendor VMs`, replace the line with:

   ```markdown
   - As of 2026-11-29, Claude Code documents an isolated Anthropic-managed VM for standard cloud sessions [S34].
   - As of 2026-11-29, Claude Code documents self-hosted environments for cloud sessions on customer infrastructure, in public beta on Team and Enterprise plans and off by default [S35].
   ```

   At `- As of 2026-11-29, Orca's plugin registry lists`, replace the line with the following. In the Orca row, replace the Isolation cell beginning `Worktree per agent; optional VM recipes` with `Worktree per agent; optional per-workspace VM recipes [S65]. Separately, the documented Cloud VM setup is Experimental [S123] (as of 2026-11-29).` In the proposed R3 wording at `  - In R3 §C's "Open-source conductors" bullet`, replace `; its docs list per-workspace environments (Cloud VM) under Experimental` with `. Separately, Orca documents its Cloud VM setup for per-workspace environments under Experimental`. Keep the citation instruction. The registry install path and the setup toggle do not establish a registry-wide runtime prerequisite.

   ```markdown
   - As of 2026-11-29, Orca's plugin registry lists "VM recipes" for individual workspaces, including a cloud machine, a cloud microVM and a local Multipass VM [S65].
   - As of 2026-11-29, Orca documents its Cloud VM setup for per-workspace environments under Settings, Experimental [S123].
   ```

   At `- 2026-06-11: Ona announced an agreement`, replace the line with:

   ```markdown
   - 2026-06-11: Ona announced an agreement to join OpenAI as part of the Codex team [S124].
   - 2026-08-10: Ona's post says the transaction closed on this date and that Ona is now part of OpenAI (update read 2026-11-29) [S124].
   ```

   At `  - As of 2026-11-29, Conductor's Cloud FAQ answers`, use:

   ```markdown
     - As of 2026-11-29, Conductor's Cloud FAQ says "Not yet, but we are building a self-hosted cloud offering." in answer to whether users can use their own cloud machines [S17].
     - As of 2026-11-29, the FAQ invites those interested in exploring that offering as part of an Enterprise plan to contact the team [S17].
   ```

   At `  - As of 2026-11-29, GitHub documents third-party coding agents`, replace the line with:

   ```markdown
     - As of 2026-11-29, GitHub says third-party coding agents are "currently in public preview" [S102].
     - As of 2026-11-29, GitHub says coding agents must be enabled in account settings, organization policies or the "Agents" section of an enterprise's AI controls [S102].
   ```

   At `- Against: strong free OSS options`, replace the line with the following. The star counts are the existing dated table snapshots, not current measurements. The shutdown reversal is what invalidates the pitch; it does not measure how many users did or did not return. The competitor-pressure judgment is already in O2b and the per-audience verdict, as judgment.

   ```markdown
   - Against:
     - In the table 3e snapshots, the four open-source alternatives T3 Code, Orca, Herdr and Paseo range from about 25k to 135k GitHub stars (2026-11-23 baseline, with T3 Code measured on 2026-11-29) [S61][S63][S66][S68].
     - 2026-11-04: one HN commenter describes Claude Code Desktop as a substitute for Conductor (50374171 [S24]).
     - 2026-04-10: announcing the shutdown, Vibe Kanban's company said "we couldn't find a business model that we could get excited about" [S75].
     - 2026-01-16: Terragon's dated repository notice describes the repository as a snapshot at the time of shutdown [S76].
     - 2026-11-04: one HN commenter says there is "clearly no moat in this" (50374681 [S24]).
     - 2026-11-13: Conductor's changelog confirmed its shutdown reversal [S27].
   ```

   At `- For: on 2026-11-04, one HN commenter`, use the three separate Facts in finding 3. At `- Against: no buyer found`, replace the line with the following. The buyer-search result is already stated in §4 and the LOW verdict. The archive badge is a repository observation, not a statement of the vendor's operating status.

   ```markdown
   - Against:
     - As of 2026-11-29, E2B publishes SDKs for running its sandboxes [S91].
     - As of 2026-11-29, Vercel publishes a template for running coding agents with Vercel Sandbox [S90].
     - As of 2026-11-29, GitHub marks the linked Daytona repository archived; service status is UNVERIFIED [S92].
   ```

2. **[BLOCKING — rule 1] The PRD handoff upgrades a refund in progress into an outcome.** Item 50370063 reports buying into the cloud setup and pursuing a refund, not a documented amount or completed refund. At `- **docs/design/PRD-000-platform.md (owner):**` replace `one self-reported purchase followed by a refund` with `one HN comment reporting that the commenter had bought into Conductor's cloud setup and was pursuing a refund, with no amount stated (50370063 [S24])`. Keep the proposed PRD price wording. At `- Audience 2 engineering teams:`, replace the whole line with:

   ```markdown
   - Audience 2 engineering teams: **real but contested** — MED, because team plans carry list prices (Conductor's on an archived page) [S19][S71][S55] and one HN commenter reports buying into Conductor's cloud setup and being in the process of getting a refund, without stating an amount (50370063 [S24]); free OSS and vendor bundles put pressure on price, and the original refugee premise is gone [S27].
   ```

3. **[BLOCKING — rule 1] Audience 3 turns Cursor deployment guides into observed customer hosting and market evidence.** [S47] describes reference architectures, not measured customer deployments or an established standalone market. Keep the cited supply-side and self-reported observations; do not count the §5 HN anecdote twice or as evidence of a B2B2B buyer. Replace `- For: on 2026-11-04, one HN commenter` with:

   ```markdown
   - For:
     - 2026-11-04: one HN commenter reported that cloud webhooks, a workspace/session API and isolated VMs had been "a massive productivity boost" and asked for products that "can match Conductor Cloud, not just Conductor Local" (50370446 [S24]).
     - 2026-07-30: Conductor reported users building UI clients with its API [S15].
     - As of 2026-11-29, Cursor lists partner deployment guides for Self-Hosted Machines, including E2B, Daytona, Modal and Vercel [S47].
   ```

   In §4 at `- Closest signals are building blocks, not purchases`, replace `sandbox partners that host Cursor workers [S47]` with `Cursor's deployment guides for running workers on partner infrastructure [S47]`. In §3a at `- Cursor Self-Hosted Machines:`, replace `Partner hosts include E2B, Daytona, Modal, Vercel and Coder (eleven partner guides as of 2026-11-25) [S47][S48].` with `Cursor lists eleven partner deployment guides, including E2B, Daytona, Modal, Vercel and Coder (as of 2026-11-29) [S47].` Append ` ; partner guides: https://cursor.com/docs/cloud-agent/self-hosted/integrations` to the [S47] Sources line.

4. **[BLOCKING — rule 1] O1 and table 3e blur which GitHub agents support self-hosted runners.** [S54] scopes the runner capability to the Actions-based environment for Copilot in the cloud; [S102] documents third-party coding agent preview and enterprise AI controls but does not establish the same runner choices for those agents. At `  - Cons: [ADVISORY] Coder and GitHub Agent HQ incumbents`, replace the whole line with:

   ```markdown
     - Cons: [ADVISORY] Coder and GitHub are incumbents (Ona is closed to new customer signup as of 2026-11-29 [S86]). GitHub is the strongest incumbent in this comparison: Agent HQ offers third-party coding agents in public preview under enterprise AI controls [S102], and, separately, Copilot in the cloud supports self-hosted runners in its GitHub Actions-based environment [S54]; [ADVISORY] Cursor's agent loop stays vendor-hosted even with customer-side workers [S47]; [ADVISORY] long enterprise cycles.
   ```

   In `| GitHub Agent HQ [S53][S54][S102]`, replace the Isolation cell `Cloud sandbox; Actions runner (incl. self-hosted); Remote custom env` with `Copilot in the cloud: cloud sandbox, Actions (supports self-hosted runners), or Remote custom environment [S54] (as of 2026-11-29)`; replace Self-host `Execution only (runner/remote); control plane is GitHub` with `Copilot in the cloud: execution environment only; equivalent runner support for third-party agents is UNVERIFIED [S54][S102]`.

5. **[BLOCKING — rule 1] The §1 FAQ extract still turns an Enterprise invitation into a product scope.** The §5 comparison distinguishes the development statement from the contact invitation. §1 joins the question heading to a separate answer paragraph in one quotation, a cross-element splice. Within the answer paragraph, the elision also drops the invitation language, changing what the FAQ says. At `- "Can I use my own cloud machines instead of Conductor's?`, use the following. In the Conductor table row, replace the Self-host cell `No ("being built" for Enterprise)` with `No self-hosted cloud offered in the FAQ; one is in development, and the vendor invites Enterprise enquiries [S17] (as of 2026-11-29)`.

   ```markdown
   - As of 2026-11-29, Conductor's Cloud FAQ says users cannot yet use their own cloud machines instead of Conductor's and says "Not yet, but we are building a self-hosted cloud offering." [S17]
   - As of 2026-11-29, the FAQ asks those interested in exploring that offering as part of an Enterprise plan to contact the team [S17].
   ```

6. **[ADVISORY] Apply feature status to the credited surface, without transferring it.** The eligibility evidence, analysis and recommendations should agree. At `- **VISION's premise needs two corrections.**`, change `GitHub Agent HQ is cross-vendor [S53][S102]` to `GitHub Agent HQ supports third-party coding agents in public preview [S53][S102]`; there and at `  - Pros: the strongest build-own evidence`, change `in public beta on Team and Enterprise plans, as of 2026-11-29` to `in public beta on Team and Enterprise plans and off by default, as of 2026-11-29`. At `  - customer-side execution patterns where the loop stays`, use `  - customer-side execution with a vendor-managed control plane or agent loop (as of 2026-11-29): Claude Code self-hosted environments (public beta on Team and Enterprise plans, off by default) with Anthropic-hosted orchestration [S35]; Cursor Self-Hosted Machines, with Cursor running the agent loop [S47];`.

   At `  - a headless API comparable to Conductor's`, change `[S20] documents endpoints for` to `[S20] labels Conductor's API beta and documents endpoints for`; change `its Remote Orca Servers page, which documents the headless orca serve host, marks that feature beta [S123]` to `Orca labels Remote Orca Servers beta and documents the headless orca serve host for that use [S123]`. At `- Supply side (as of 2026-11-29): "The Conductor API lets`, use `- Supply side (as of 2026-11-29): Conductor's beta API lets users manage its cloud workspaces programmatically [S20].` At `  - Pros: API-first fits VISION`, change `exposes an API and MCP server (supply-side signals in §4, as of 2026-11-29)` to `documents a beta API and an MCP server (supply-side signals in §4, as of 2026-11-29 [S20])`. At `  - Conductor's API and SQL-over-transcripts design`, use `  - Conductor's beta API and its read-only SQL-over-transcripts design (as of 2026-11-29) [S20];`. In the Conductor 3e row replace `Multiplayer, org cloud computer, API` with `Multiplayer, org cloud computer, beta API [S20] (API status as of 2026-11-29)`.

   At `- 2026-11-25 (0.101.0): multi-repo workspaces`, change `multi-repo workspaces, to` to `experimental multi-repo workspaces, to`. At `- Requested or missing: open-sourcing the app`, change `shipped in 0.101.0 on 2026-11-25` to `introduced as experimental in 0.101.0 on 2026-11-25`. In the Claude Code + Desktop row, replace `Code Review, approvals policy, agent teams (exp.)` with `Code Review (GA), Claude Approvals (public beta) [S37]; agent teams (experimental) [S33]`. Keep Antigravity’s individual-offer GA label; do not import extension GA into a row about the app and offers.

7. **[ADVISORY] Add the new-signup boundary to Ona's §3c profile.** That profile describes a product, not an assertion of availability, but another dated bullet would prevent a misleading comparison. After `- Ona: "Enterprise software factory"`, insert `- As of 2026-11-29, Ona's docs say new customer signup is closed; existing customers and new members joining existing organizations can continue using Ona [S86].` Do not infer acquisition causality or a vendor model-access change.

8. **[ADVISORY] Keep new source notes in the v5 log.** In the v4 log row beginning `1 (page set)` tagged LEAD, remove exactly `The [S41] destination is for legacy environments; the current network and secret settings are documented on the successor guide listed under [S41]. Emdash Classic's worktrees are documented in [S72]; [S73] now presents Emdash, and its card for Emdash Classic says new development has moved to Emdash 2.0.` That wording already appears in substance with the evidence in the v5 row for finding 13. Keep the three narrow v4 page-set corrections for finding 1, the two erroneous Coder assertions corrected under v5 finding 5, and the narrow literal/citation corrections to the T3 and Antigravity rows.

9. **[BLOCKING — rule 1, literal quotation] The corrected cloud-needs anecdote still has a cross-paragraph splice in §2.** The two revised §5 lines accurately distinguish what helped from the request; the unchanged §2 quote fuses the first paragraph's feature list with the question in the second. At `- Conductor Cloud specifically:`, replace the entire line with:

   ```markdown
   - 2026-11-04: one HN commenter says that cloud webhooks, a workspace/session API and isolated VMs have been "a massive productivity boost" and asks for products that "can match Conductor Cloud, not just Conductor Local" (50370446 [S24]).
   ```

10. **[ADVISORY] Make the combined-gap handoffs point to current Analysis.** At `- **VISION.md (maintainer), new in v3, revised in v4 and v5:**`, replace `v4 does not support that clause as a standalone gap:` with `The current R1 Analysis does not support that clause as a standalone gap:`. At `  - R3 §C quotes the older gap as`, replace `v4 restates it (as of 2026-11-29):` with `R1's current Analysis qualifies it (as of 2026-11-29):`. Preserve the underlying clauses and citations [S66][S67][S119]. The quotes identifying the recipient's old text are not vendor wording.

### Rulings on A and B

| Item | Ruling and evidence |
|---|---|
| A1 | Accept the author's wording rather than require verbatim substitution. [S120]'s agent PR review is an example, not a merge requirement; [S119] supports every agent change and who ran what. The bounded negatives distinguish from host-enforced checks, task gates and diff export, and disclose the untested community index hits. |
| A2 | Accept the citation instruction. R3's Sources explicitly cites R1 S61–S73; the server statement needs [S119], and the Cloud VM setup qualifier needs the Settings and Ways to run pages in [S123], not the Remote Servers page. |
| A3 | Keep beta but scope it to Remote Orca Servers. [S123] labels that feature, not all headless uses of the command; the [S63] CLI reference explicitly mentions both uses. |
| A4 | Accept basic audit. VISION uses it for Core and places audit export in Enterprise. The research gap and its screen for export do not change those product requirements. |
| A5 | Accept the separate LEAD row. The earlier row describes the original citation fix and the later row identifies its incremental status and citation edits. Do not rewrite the historical account of the first edit to imply it already contained the later one. |
| A6 | Accept one [S123] row for Settings, Ways to run and Remote Orca Servers. Each URL is distinct and the body/handoff must select the relevant one(s). |
| A7 | Accept v2 approval without reproducing the status word. PLAN-000's Inputs quotes HLD's Inputs, and neither should promote a draft. |
| A8 | Separate the documented Cloud VM setup from the optional registry recipes in Facts, the isolation cell and the proposed R3 handoff. [S65]'s Multipass manual install is through Plugins; neither that entry nor the Experimental setup instructions establish its runtime prerequisite. The two Run on cards show related placement, not which toggle they require. No registry-wide silence claim is necessary. |
| A9 | Do not add extension GA to the current 3e row. [S114] expressly calls the named IDE extensions GA, but the row credits the app, local agents, models and access offers, not those extensions. [S115]'s individual-offer badge does not extend to organizations. If IDE extensions are added later, label them separately. |
| A10 | Remove the marks and name the invalidated shutdown premise. These are not [S27]'s words. The BRIEF uses the phrase as shorthand for a prohibited pitch, not as primary-source testimony; the dated reversal, not a claim that all departed users returned, is what [S27] establishes. See finding 1's split. |
| B1 | Uphold the feature-scoped rule, not status transfer. [S63][S123] label Orca orchestration (including task gates and supervised workers) Experimental, its panel/switch temporarily unavailable, and Remote Orca Servers beta. Generic CLI registration has conflicting instructions; [S65] labels one Upstash recipe Experimental, not all registry recipes. [S35] labels Claude's customer-side environment public beta, on two plans, off by default; R2 is still unqualified and Analysis/O1 omit the default. Claude Ship Code Review is GA, PR Steward and Claude Approvals are public beta [S37]; retain the label where a comparison credits the specific feature. Agent teams remain experimental [S33]. [S20] labels the Conductor API beta; carry that status in its comparison and handoffs. [S102] limits third-party coding agents to public preview; keep it attached to the O1 incumbent claim. [S112] labels Relay beta/Premium; [S115]'s offer and [S114]'s extensions are distinct (A9). [S105] calls multi-repo workspaces experimental; the changed §2 summary should retain that scope. |
| B2 | Uphold nested For/Against lists; overrule the compound exceptions. L322's enablement is independently dateable from preview; L311, L320 and L323 each describe a feature or policy with its applicability. L314 joins a product-development statement to an independent contact invitation. The terms of a single tier and each comment’s account of one episode can remain together. L336, L340 and L341 pack independent sources and sometimes inference into one bullet; move market interpretation to Analysis or Recommendations. This follows BRIEF rule 3 and the v4 B6/C6 distinctions, not a ban on semicolons. |
| B3 | Uphold Pacific dates. I matched the complete 50-ID set to 50 API responses; all 13 UTC/Pacific differences are accounted for. Of those 13, only 50374304 is expressly assigned its item date in its body line: Nov 4 18:21:29 Pacific, Nov 5 02:21:29 UTC. Launch, announcement/reversal, rebuild and dated §5 comments check out; L97's Nov 25 is a changelog date, not the HN date. Pricing archive, publication and fetch dates remain distinct. |
| B4 | Uphold real but contested — MED as a demand hypothesis, not confirmed payment or market size. [S19][S71][S55] establish list prices with different units; 50370063 reports buying into the setup and doing a refund, with no amount or completed outcome. Free alternatives and the single reported desktop substitute support pressure, not a price cap; [S27] defeats the shutdown-dependent pitch. Uphold the VISION owner wording and R3's card-specific price correction [S19][S81]; uphold the PRD's proposed list-price/pressure text but fix the accompanying completed-refund claim. |
| B5 | Uphold both. [S54] redirects to the Copilot-in-the-cloud docs; the Nov 29 stamp belongs on the newly checked name and choice of environments, with self-hosted runners scoped to Actions. The Show HN title and metadata [S31] are a claim and a link; I observed the linked page return 404 on Nov 29. No other-day check is needed for a dated HTTP observation; it proves nothing about deployment, the rebuild or later availability. The earlier date remains attributed to the earlier draft, not this fetch. |
| B6 | Take the Ona clarification, as its own dated bullet in §3c: [S86] limits availability while preserving service to existing organizations. Do not insert Ona into R3's model-supply handoff; [S124] records agreement and close, not linkage to signup or a change in model access. Do not add the proposed VISION handoff: “built in-house” is VISION’s synthesis, not a vendor quote. Stripe's post [S98] and Ramp's article metadata [S99] report their own builds, and [S100] describes Spotify integrating Honk into its own Fleet Management implementation. That supports internal implementation, not that every component was built from scratch. |
| B7 | Uphold L340’s corrected HN quotations and requested cloud comparison, not its other clauses; replace the stale combined quotation in §2 too. The public-beta and plan qualifiers in L349/L363 are on [S35]; carry off-by-default there and the same scoped label at L412. [S86] supports L350's new-signup limitation. [S19] supports L420's distinct Pro/Teams units and Pro collaboration; L406 correctly gives proposed VISION wording for price pressure and the documented Claude caveat rather than quoting a vendor as the author of that handoff. |
| B8 | Uphold. O5 adoption as-is differs from O6 reuse plus engineering. O2a is the sole bracketed blocking con (L367) and sole elimination; L385 correctly leaves the other six viable. VISION specifies a product binary plus Postgres in one Compose file, not infrastructure-free installation. L387 orders the comparison, not the answer, as v4 finding 4 requires. |
| B9 | Uphold narrow in-place repair of affirmative source errors. Diff: L591 splits exactly the T3 quote, L611 changes only Antigravity's last, misattributed sentence, and L615 makes all three authorized Paseo/Orca substitutions. L602 and L603 also make only the two Coder corrections named in v4 finding 5. Overrule L615’s additional Codex and Emdash sentences: although v4 finding 13 proposed this location, those are new source notes, not corrections of false assertions in the historical row. The evidence is already recorded in the new v5 row for finding 13. |
| B10 | Own HN API census reproduces 50 (46 comments, 4 stories), 13 UTC day differences, 19,732 decoded bytes. Own Orca sitemap: 681 URLs, 63 docs and 612 plugin details (120,398 B), versus 679/63/610 (120,052 B); the English doc set is unchanged. Own Paseo sitemap: 290 URLs, same 25 English Hub and 9 English SDK paths, matching 25/25 and 9/9 complete reviewer copies, plus a separate landing page and a 13-path OpenAPI document. Byte and scoped text comparisons are in the source audit. The two reviewer [S55] variants differ in wording; the repeat fetch and the lead copy reproduce the published price card. A response-size change alone is not a contradiction. |
| B11 | Keep the DRAFT v5 title/date and approved v2 baseline; keep Audience 1 MED and Audience 3 LOW, and retain Audience 2 MED with the B4 correction. Keep the separated runner-permission and model-supply questions, and the three unverified price questions. In PLAN-000, the bounded scan found relevant Paseo/Coder uses in AI-2, not independent support for other changed assertions. The moved URLs work; distinguish [S41] legacy from current, and preserve [S54]’s new Copilot scope. [S121] and [S122] separate Workspaces from Builds; use the relevant [S123] page per status; [S124] records the Ona deal, not why signup closed. Update affected handoffs rather than the receiving documents: R2 lacks the Claude qualifier, PRD overstates the refund, and the VISION/R3 gap notes should distinguish a historical v4 description from the current Analysis. |

### Disposition of v4 findings

| v4 finding | Status | Evidence and scope |
|---|---|---|
| 1 | Closed | The combined MED hypothesis credits GitHub-enforced auto-merge, Experimental orchestration task gates and diff metadata export, and distinguishes a JSON CLI from an equivalent headless API. Complete matching reviewer doc sets support the bounded absences; the catalog exceptions are disclosed. [S63][S65][S67][S84][S119][S120]. |
| 2 | Closed | [S62]'s redistribution phrase is in one span with inline emphasis; the MIT badge is in a separate group. L591 now quotes them separately and keeps the correction pointer. |
| 3 | Closed | O2b and the R3 handoff use the qualified [S75] statement about the company. [S76]'s January 16 snapshot states no reason on the two searched pages; the lines do not attribute one. |
| 4 | Closed | O5 and O6 are distinct and viable; the shared comparison, not a prior build/reuse choice, is the preference. [S67][S118] document the reuse substrate, not a guaranteed extension boundary. |
| 5 | Closed | Documented trigger-based dispatch is partial coverage of a combined gap. [S83][S84] distinguish third-party workspace tools from the native agent loop/API. VISION's proposed basic audit is not Enterprise export; PRD and HLD describe a gates/audit subset, and R3's absolute claims are qualified. |
| 6 | Closed | [S65]'s literal category, the optional cloud/local examples and [S119]'s separately documented server replace the old machine-plugins claim. The R3 handoff provides the additional sources. The juxtaposed status statements need their own new fix. |
| 7 | Partly | The five specified Factory, Hub and npm groups are split and sourced. Most of the Audience 1 work passes, and the cooperation inference has moved to Open questions. However, L314 and L322 retain independently dateable Facts; the remaining compound changed Facts are identified separately. [S35][S47][S53][S54][S57][S58][S67][S98]–[S100][S102][S118]. |
| 8 | Closed | [S113] and the [S114] overview say “local agents”; enterprise setup is organization-scoped Google Cloud model access. The v4 log attribution is corrected, the enterprise URL is listed, and the no-subscription For Individuals badge on [S115] is scoped as an offer, not product-wide GA. |
| 9 | Partly | [S19][S71][S55][S81] support the separate units and snapshot prices; the HN evidence is dated and not a paid-price observation. O2b and §5 For do not claim a completed refund. The PRD handoff at L427 still does; the verdict should use in-progress wording too. |
| 10 | Closed | [S86] expressly closes new customer signup and preserves existing organizations; its homepage and summit describe the offer and speakers, not availability. §4, §5, 3e, O1 and Open questions carry the limitation. [S124] is separate acquisition chronology. |
| 11 | Closed | The date convention and the narrower migration heading are in place. The calendar-sensitive November 4 comment is November 5 UTC. [S31] is a Show HN title plus a dated HTTP observation, not verification of the rebuild. |
| 12 | Closed | [S121] lists 23 Workspaces operations; [S122] documents start/stop/delete as workspace-build transitions, not Workspaces operations. The handoff preserves AI-2/HLD dependencies, identifies the spike as a test, not a result, and excludes removed Tasks and the native Agents loop as substitutes [S82][S83]. |
| 13 | Closed | [S41] distinguishes the legacy documentation and the current guide; [S116] adds the identical checked-in guide in raw form. [S72] supplies Classic worktrees; [S73] identifies the new-development line on the Classic card. The source correction is closed; finding 8 overrules the proposed historical log placement, not the source result. |
| 14 | Closed | [S57] places the up-to-ten-seat claim on Teams. The Factory cell says Teams and still treats Enterprise on-premises as advertised. |

### Source audit

All rows marked reviewer use full decoded bodies from `curl -LsS --compressed` with a browser user agent on **2026-11-29 Pacific** (23:39–23:55 PST). Measurements refer to the individual copies in each row, not to transfer lengths. Earlier reviewer and lead copies are explicitly marked; I identify those copies separately where they clarify a different report or fetch result; no new finding relies on them in place of my own evidence. HTTP 200 plus curl exit 0 is evidence of receipt, not implementation. Quotation checks use a text node or contiguous inline content; main-text counts remove navigation, headers and footers unless noted. I checked the current draft against the byte-identical saved v5, the saved v4 and their diff. Proposed handoff wording is the review's or R1's wording, not vendor quotations; VISION, R3, PRD-000, HLD-000 and PLAN-000 text quoted as existing was checked in those documents. The dated PLAN-000 AI-2 test is not a validation result. The lead’s final check output is useful for structure and change scope; it does not adjudicate quotation continuity or whether a claim follows from the page.

**B10: counts and scope.** The full sitemap-defined scopes are 63/63 Orca docs, 25/25 English Hub docs (11 nested), and 9/9 English SDK docs. The Hub landing page is a 35th Paseo HTML input; OpenAPI is separate. Orca's six supplementary pages (home, bots, enterprise, changelog, download and plugin index) are outside its 63. Of the Orca sitemap's 681 URLs, 612 are plugin details; the lead's 679/610 copy has the same docs set. The 610 figure in R1 names the author's own snapshot; do not silently replace it with a later count. The plugin index is not a search of those detail pages.

- Paseo: the word `audit` occurs once in content (the API heading), twice including its table-of-contents link. The literal plural `audit trails` has the same 1/2 counts; the singular whole phrase `audit trail` has zero. In main text I reproduce one `merge` and one `gate` (both SDK provider options); the v5 row also reports one; the old v4 historical row reported two. The root `approv` pattern matches 13 in four main-text pages (CLI login, permission and provider prompts/options), not the historical 17 across seven. The relevant whole-phrase results for audit log, export, retention, required checks, branch protection, status check, transcript(s) and session message(s) are zero in this corpus. The separate OpenAPI has 13 paths and 13 HTTP operations; its `TriggerExport` schema is not an export endpoint for audit records. None of those counts negates the attributed operations, allowlists, GitHub scopes, run history or PR-example overlap.
- Orca: my docs main text has six `audit` hits (examples and share-link review), no `audit log` or `audit trail`, one `required reviews` in GitHub auto-merge docs, and five `gates` hits; removing only noncontent scripts/styles and retaining the visible outline yields six `gates` across orchestration and skills. Singular `gate` also occurs in other contexts and is not a direct count of candidate-change gates. The 11 main-text `export` hits include session/history, settings or workspace transfer and diff attribution; no `exportable` or `merge gate`. The separate enterprise page has one `audit trail`; the plugin index has two, as well as community workflow/approval panels. This is not a product-wide negative, and no plugin, merge path or deployment was executed.
- Registry: the filtered landing and full index each have 11 visible case-insensitive `VM recipes` matches, including three title occurrences separate from eight labels; 19 case-insensitive raw HTML hits. No `machine plugins`. My case-insensitive `cloud VM` hit on the full index is a BoxCompute description, not the capitalized settings label. The Multipass page has no visible whole-word `experimental`, `beta`, `preview` or `toggle`; its `cloud VM` hit is a related plugin. Singular or plural `VM recipe` was absent in the 63-doc search. The five main-text `plugin` hits (skills, settings, telemetry; 1/3/1) exclude shared navigation; this is not the same as the author's navigation-inclusive extraction. The Run on cards and the experimental Upstash recipe are explicitly outside any inference about a registry-wide prerequisite.
- Response comparisons: [S19] 67,843 and 67,844 versus 67,839 B; [S41] legacy/current 396,444/524,371 versus 396,459/524,356 B; [S55] 281,809 versus 684,300 B; [S65] 3,959,750 versus 3,943,797 B; [S75] 43,338 and 43,340 versus 43,345 B; [S76] repository 275,637 versus 275,630 B; [S116] blob 349,017 versus 349,016 B, raw 12,934 B both; [S31] linked 404 body 223,277 versus 223,271 B. One Devin body says shared on-demand credits for up to 100 members and separately states the flat $80 monthly price. My repeat fetch returned the 684,300 B layout with `Up to 100 users` and `$80 per month`, also on the lead copy. Both have zero whole-phrase `per seat` matches; the variant does not invalidate the dated author record. The legacy/current Codex guides have 4/19 whole-word `network` and 0/8 `secret` or 4/14 `secrets` in my visible extraction; suffix-inclusive counts differ, but the current guide still has both settings. The remaining cited [S7], [S8], [S9], [S17], [S27], [S35], [S43], [S53], [S54], [S57], [S58], [S62], [S64], [S71], [S73], [S81], [S83], [S84], [S86], [S98]–[S102], [S113]–[S115] and [S118]–[S124] checks and body sizes are tabulated below; [S44] is 754,926 versus 754,941 B. Archive and GitHub wrappers can change without changing the quoted passages.
- Other count checks: [S72] has five visible whole-word matches across `worktree` and `worktrees` (one singular, four plural), versus the author’s six; [S73] has neither form and has one `Emdash 2.0`, on the Classic card. [S54] has 21 visible `Copilot in the cloud` matches (17 in main) and no `Copilot coding agent` or `AI controls`. [S35] has two `beta` and zero `preview`; [S47] has neither. In [S113], [S114] overview, [S114] enterprise and [S115], `local agents` yields 1/1/0/0 and neither `control plane` nor `self-host` occurs. [S115] has one `Generally Available`; [S114] overview has one `GA`. [S99] has three metadata matches for the build claim and zero visible; [S100] has no whole term `in-house`. [S124] has no `signup`, `sign up` or `new customers`. On the [S76] repository and README, the two-plus-one raw `shutdown` or `shut down` hits point to the snapshot notice; I found no whole-word or phrase hits for the reason terms `business model`, `revenue`, `monetisation`, `monetization` or `reason for`.
- HN: all 50 referenced IDs, including the 2025 launch, match the lead's final 50 JSON filenames; 46 comments and four stories, 13 UTC/Pacific day differences. The job G report mentions an earlier tally of 41; it is not the final file's tally. I reproduced the public page 404 linked by the story, not the author's independent GitHub API 404.

| Source | Requested URL or public entry and destination | Copy | HTTP and decoded B | Checked and result |
|---|---|---|---|---|
| S1 | <https://www.ycombinator.com/companies/conductor> | Reviewer | 200, 124,623 | Company description and acquisition badge; not deal terms. |
| S2 | <https://news.ycombinator.com/item?id=44594584> | Reviewer | 200, 159,393 | July 2025 launch thread; story date corroborated by HN API. |
| S3 | <https://www.conductor.build/changelog> | Reviewer | 200, 109,992 | Release index; separate reversal and post-reversal changes. |
| S6 | <https://www.conductor.build> | Reviewer | 200, 109,437 | Announcement and signup link, not proof signup reopened. |
| S7 | <https://docs.conductor.build> → <https://www.conductor.build/docs> (308, 308) | Reviewer | 200, 131,360 | Two adjacent but separate paragraphs support two quotations and dated Facts. |
| S8 | <https://www.conductor.build/docs/faq> | Reviewer | 200, 139,535 | Local execution and sandbox wording on the unmoved FAQ. |
| S9 | <https://docs.conductor.build/workflow> → <https://www.conductor.build/docs/concepts/workflow> (308, 308) | Reviewer | 200, 130,514 | Workflow doctrine and separate branch/working-tree description; not a sandbox claim. |
| S13 | <https://www.conductor.build/blog/claude-subscription-update> | Reviewer | 200, 38,639 | SDK policy applied to Conductor; June 15 delay. Not permission to run third-party control planes. |
| S15 | <https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud> | Reviewer | 200, 61,091 | Vendor reports customers making UI clients and other tools with the API; not B2B2B buyers. |
| S17 | <https://www.conductor.build/docs/cloud/faq> | Reviewer | 200, 150,038 | Question is a heading; the separate answer paragraph has two sentences: development versus Enterprise contact invitation. |
| S18 | <https://www.conductor.build/docs/cloud/cloud-computer> | Reviewer | 200, 146,319 | Isolated microVM wording scoped to Conductor cloud workspaces. |
| S19 | <http://web.archive.org/web/20260929175413/https://www.conductor.build/pricing> | Reviewer | 200, 67,844 | September 29 archive: Pro $50/month with collaboration up to five Pro users; Teams $60/user/month. Price labels paraphrased from cards. |
| S20 | <https://docs.conductor.build/api> → <https://www.conductor.build/docs/api> (308) | Reviewer | 200, 260,683 | Beta API; cloud workspace, session-message and transcript-SQL scope, Pro account prerequisite, and distinct MCP server. |
| S22 | <https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta> | Reviewer | 200, 41,980 | Dated announcement of joining Meta; not evidence of terms. |
| S24 | <https://news.ycombinator.com/item?id=50369503> | Reviewer | 200, 294,974 | Main HN announcement thread; comment reports versus documented provider behavior. |
| S27 | <https://www.conductor.build/changelog/0.94.2-conductor-is-back> | Reviewer | 200, 37,068 | November 13 changelog confirms the reversal, not outcomes for every user. |
| S29 | <https://news.ycombinator.com/item?id=50473888> | Reviewer | 200, 27,929 | Reversal thread and residual trust sentiment; not retention data. |
| S30 | <https://docs.paradev.com/migrate-from-conductor> | Reviewer | 200, 583,660 | Migration docs support mappings and tooling, not rebuild time. |
| S31 | <https://news.ycombinator.com/item?id=50407925> | Reviewer | 200, 6,761 | Show HN title is self-report, with date and repository link confirmed in JSON. |
| S31 | Repository URL in the [S31] item’s `url` field (account name omitted) | Reviewer | 404, 223,277 | Public repo returned 404 on this date; not proof the repository never existed or a reproduction of the author’s API check. |
| S33 | <https://code.claude.com/docs/en/agent-teams> | Reviewer | 200, 450,530 | Agent teams marked experimental. |
| S34 | <https://code.claude.com/docs/en/claude-code-on-the-web> | Reviewer | 200, 433,664 | Standard Claude cloud sessions use isolated Anthropic-managed VMs. |
| S35 | <https://code.claude.com/docs/en/self-hosted-environments> | Reviewer | 200, 280,107 | Self-hosted environments public beta on Team and Enterprise, off by default; Anthropic-hosted orchestration. |
| S36 | <https://code.claude.com/docs/en/desktop> | Reviewer | 200, 1,377,545 | Claude desktop evidence for isolation and review surfaces. |
| S37 | <https://code.claude.com/docs/en/claude-ship> | Reviewer | 200, 253,618 | Claude Ship for eligible organizations: Code Review GA; PR Steward and Claude Approvals public beta. |
| S40 | <https://developers.openai.com/codex/cloud> → <https://learn.chatgpt.com/docs/cloud> (308) | Reviewer | 200, 417,245 | Codex cloud task workspaces and review flow at moved destination. |
| S41 | <https://developers.openai.com/codex/cloud/environments> → <https://learn.chatgpt.com/docs/environments/cloud-environment> (308) | Reviewer | 200, 396,444 | Moved destination is Codex Cloud (Legacy), with own environment and network settings and a pointer to the current guide. |
| S41 | <https://learn.chatgpt.com/docs/environments/cloud-environments> | Reviewer | 200, 524,371 | Current network and secret controls; not a second copy of the legacy page. |
| S42 | <https://developers.openai.com/codex/app/worktrees> → <https://learn.chatgpt.com/docs/environments/git-worktrees> (308) | Reviewer | 200, 435,322 | Codex app Git worktree guide at moved destination. |
| S43 | <https://developers.openai.com/codex/enterprise> → <https://learn.chatgpt.com/docs/enterprise/admin-setup> (308) | Reviewer | 200, 423,406 | Managed configuration is a separate enterprise policy layer. |
| S44 | <https://developers.openai.com/codex/pricing> → <https://learn.chatgpt.com/docs/pricing> (308) | Reviewer | 200, 754,926 | Plan-inclusion sentence on moved pricing document; 754,941 B on the lead fetch. |
| S45 | <https://github.com/openai/codex> | Reviewer | 200, 320,405 | Codex CLI repository for the distinct open CLI scope. |
| S46 | <https://cursor.com/docs/cloud-agent> | Reviewer | 200, 320,357 | Vendor-documented Cursor cloud agents; distinct from customer-side execution. |
| S47 | <https://cursor.com/docs/cloud-agent/self-hosted> | Reviewer | 200, 445,556 | Cursor runs loop, inference and planning; worker-side execution; partner guides are reference architectures. |
| S47 | <https://cursor.com/docs/cloud-agent/self-hosted/integrations> | Reviewer | 200, 229,084 | Eleven partner links, separately from reference templates; documentation, not adoption. |
| S48 | <https://cursor.com/pricing> | Reviewer | 200, 332,593 | Cursor pricing, not evidence of actual partner deployments. |
| S53 | <https://github.blog/news-insights/company-news/welcome-home-agents/> | Reviewer | 200, 200,611 | Dated Agent HQ announcement; not current third-party preview status. |
| S54 | <https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent> → <https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github> (301) | Reviewer | 200, 694,061 | Copilot in the cloud, three environment choices; self-hosted runner support on the Actions choice. |
| S54 | <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/configure-runner-for-coding-agent> | Reviewer | 200, 640,589 | Separate admin runner instructions for GitHub Copilot; no extension to all third-party agents. |
| S54 | <https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-runners> | Reviewer | 200, 639,798 | Setup evidence for the Copilot in the cloud Actions-based environment. |
| S55 | <https://devin.ai/pricing> | Reviewer | 200, 684,300 | Teams price and size, no whole-phrase per seat; see both reviewer variants and dated author copy. |
| S55 | <https://devin.ai/pricing> | Reviewer | 200, 281,809 | Alternate layout: flat $80/month and up to 100 members for shared on-demand credits; no per-seat hit. |
| S56 | <https://docs.devin.ai/enterprise/vpc/overview> → <https://docs.devin.ai/enterprise/deployment/overview> (308) | Reviewer | 200, 518,218 | Dedicated Cognition-managed deployment scope, not a self-run control plane. |
| S57 | <https://factory.ai/pricing> → <https://factory.com/pricing> (308) | Reviewer | 200, 368,773 | Teams cards contain the ten-seat claim; separate Free, Business and Enterprise claims. |
| S58 | <https://docs.factory.ai/web/getting-started/overview> → <https://docs.factory.com/factory-app/overview> (308, 308) | Reviewer | 200, 182,014 | Factory App overview names local access, Factory-managed cloud computers, and Workstreams separately. |
| S61 | Public T3 Code repository URL in R1 Sources [S61] | Reviewer | 200, 347,693 | T3 Code repository evidence for licence and multi-agent app; do not read current stars as the old table snapshot. |
| S62 | <https://t3.codes> | Reviewer | 200, 90,756 | Redistribution sentence continuous across inline strong; MIT badge in different markup group. |
| S63 | <https://orca.dev/bots> | Reviewer | 200, 315,742 | Supplemental bounded search: documented integrations. |
| S63 | <https://orca.dev/changelog> | Reviewer | 200, 108,026 | Supplemental bounded search: changelog. |
| S63 | <https://orca.dev/docs/bots/security> | Reviewer | 200, 144,834 | Bot enforcement versus instructions to a model. |
| S63 | <https://orca.dev/docs/cli/orchestration> | Reviewer | 200, 244,535 | Coordinator-owned decision gates and supervised workers; Experimental panel and switch temporarily unavailable. |
| S63 | <https://orca.dev/docs/cli/overview> | Reviewer | 200, 150,043 | Contradictory General placement for CLI registration, not a consistent feature-wide status. |
| S63 | <https://orca.dev/docs/cli/reference> | Reviewer | 200, 449,363 | JSON CLI talks to a running runtime; orca serve also has general headless uses. |
| S123 (also S63 docs) | <https://orca.dev/docs/remote-servers> | Reviewer | 200, 177,527 | Beta specifically on Remote Orca Servers. |
| S63 | <https://orca.dev/docs/review/attribution> | Reviewer | 200, 116,562 | Diff metadata export, not a system audit log. |
| S63 | <https://orca.dev/docs/review/github> | Reviewer | 200, 136,730 | Auto-merge waits for GitHub enforcement of checks and required reviews. |
| S123 (also S63 docs) | <https://orca.dev/docs/settings> | Reviewer | 200, 190,467 | Documented Cloud VM setup under Experimental; separate Plugins section. |
| S123 (also S63 docs) | <https://orca.dev/docs/ways-to-run> | Reviewer | 200, 147,107 | Per-workspace VM setup; not a registry-wide toggle requirement. |
| S63 | <https://orca.dev/download> | Reviewer | 200, 77,433 | Supplemental bounded search: download page. |
| S63 | <https://orca.dev/> | Reviewer | 200, 722,086 | Supplemental bounded search: bots/mobile and app scope. |
| S63 | <https://raw.githubusercontent.com/stablyai/orca/main/README.md> | Reviewer | 200, 21,678 | Parallel agent/worktree README evidence; no registry-wide runtime conclusion. |
| S63 | <https://github.com/stablyai/orca> | Reviewer | 200, 410,281 | Open-source Orca repository; star count in R1 is a dated baseline. |
| S63 | <https://orca.dev/sitemap.xml> | Reviewer | 200, 120,398 | 681 URLs; same 63 docs as author snapshot, 612 plugin detail URLs not searched. |
| S63 | <https://orca.dev/docs> and all matching English sitemap entries | Reviewer | 200 × 63, 9,048,502 | Complete English documentation; included settings, ways-to-run, orchestration, attribution and GitHub review. |
| S67 | <https://paseo.sh/docs/hub> and all matching English sitemap entries | Reviewer | 200 × 25, 1,421,905 | Complete English Hub set; individual key pages also listed. |
| S67 | <https://paseo.sh/docs/sdk> and all matching English sitemap entries | Reviewer | 200 × 9, 535,626 | Complete English SDK set; provider-options hits disclosed. |
| S64 | <https://www.onorca.dev> → <https://orca.dev/?__orca_moved=1&> (307) | Reviewer | 200, 722,086 | Mobile and bots; redirected to Orca homepage. |
| S65 | <https://www.onorca.dev/plugins?kind=machines> → <https://orca.dev/plugins?__orca_moved=1&kind=machines> (307) | Reviewer | 200, 3,959,750 | Filtered catalog: literal VM recipes, individual workspace placements; no machine plugins. |
| S65 | <https://canonical.com/multipass/docs/latest/> | Reviewer | 200, 54,750 | Separate Multipass runtime docs, not Orca installation prerequisites. |
| S65 | <https://orca.dev/plugins> | Reviewer | 200, 3,970,769 | Two audit-trail mentions, workflow/approval panels, Run on cards and specifically Experimental Upstash recipe. |
| S65 | <https://orca.dev/plugins/stablyai/orca-plugins/orca-multipass-recipes> | Reviewer | 200, 120,383 | Plugin install via Settings, Plugins; no whole-word experimental, beta, preview or toggle in visible text. |
| S66 | <https://raw.githubusercontent.com/getpaseo/paseo/main/README.md> | Reviewer | 200, 10,499 | Paseo licence and supported agents; distinguish daemon and Hub. |
| S66 | <https://github.com/getpaseo/paseo> | Reviewer | 200, 379,725 | Paseo repository licence and documented support; star count is an older snapshot. |
| S67 | <https://paseo.sh/docs/hub/api> | Reviewer | 200, 60,739 | Key attribution and Hub operation scope; audit heading and TOC, not export capability. |
| S67 | <https://paseo.sh/docs/hub/concepts> | Reviewer | 200, 55,709 | Scoped GitHub tokens, roles and connected daemons. |
| S67 | <https://paseo.sh/docs/hub/github> | Reviewer | 200, 54,908 | GitHub setup and workflow context; example is on S120. |
| S67 | <https://paseo.sh/docs/hub/triggers> | Reviewer | 200, 65,338 | Trigger types, YAML, configuration and run routing. |
| S67 | <https://paseo.sh/docs/sdk/provider-options> | Reviewer | 200, 60,058 | Main-text merge and gate hits concern provider options. |
| S67 | <https://paseo.sh/> | Reviewer | 200, 492,561 | Paseo Apache 2.0 and MCP, CLI and SDK product descriptions. |
| S67 | <https://paseo.sh/hub> | Reviewer | 200, 168,492 | Self-hosted and hosted alternatives; Free and Pro prices and tiers; executions on own machines. |
| S67 | <https://hub.paseo.sh/api/openapi.json> | Reviewer | 200, 36,927 | 13 paths/13 operations; TriggerExport schema is not a system audit endpoint. |
| S67 | <https://paseo.sh/pricing> | Reviewer | 404, 25,965 | Guessed route returned 404; actual Hub tier cards are on the Hub page. |
| S67 | <https://paseo.sh/sitemap.xml> | Reviewer | 200, 112,346 | 290 URLs; 25 English Hub paths, including 11 nested, and nine matching SDK paths. |
| S68 | <https://github.com/herdrdev/herdr> | Reviewer | 200, 312,993 | Herdr repository evidence and licence; star counts are dated baseline metadata. |
| S69 | <https://herdr.dev> | Reviewer | 200, 62,205 | Herdr own-machine and free tool evidence. |
| S70 | <https://github.com/ParadevAI/Paradev> | Reviewer | 200, 421,763 | Paradev licence and open-source comparator. |
| S70 | <https://raw.githubusercontent.com/ParadevAI/Paradev/main/README.md> | Reviewer | 200, 28,063 | Paradev interfaces and worktree comparison, distinct from an open cloud control plane. |
| S71 | <https://paradev.com/pricing> | Reviewer | 200, 620,429 | Monthly and annual Team price distinction; no paid-price observation. |
| S72 | <https://github.com/generalaction/emdash> | Reviewer | 200, 303,845 | Emdash Classic repository, not current product’s worktree documentation. |
| S72 | <https://raw.githubusercontent.com/generalaction/emdash/main/README.md> | Reviewer | 200, 5,244 | Classic product scope and worktrees. |
| S73 | <https://emdash.sh> → <https://emdash.com/> (301) | Reviewer | 200, 54,528 | Redirected product site; new development wording is on the Emdash Classic card. |
| S74 | <https://github.com/BloopAI/vibe-kanban> | Reviewer | 200, 347,912 | Vibe Kanban licence and independent conductor scope. |
| S75 | <http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown> | Reviewer | 200, 43,340 | Archived April 10 company shutdown explanation is continuous; project continues independently. |
| S75 | <http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown> | Reviewer | 200, 43,338 | First reviewer archive response in this thread; the same company explanation is present. |
| S76 | <https://github.com/terragon-labs/terragon-oss> | Reviewer | 200, 275,637 | January 16 shutdown snapshot; no stated shutdown reason identified on repository and README. |
| S76 | <https://raw.githubusercontent.com/terragon-labs/terragon-oss/main/README.md> | Reviewer | 200, 3,890 | As-is shutdown snapshot; no stated shutdown reason in that source. |
| S78 | <https://github.com/smtg-ai/claude-squad> | Reviewer | 200, 315,408 | Claude Squad open-source substitute and licence. |
| S81 | <https://superconductor.com/pricing> → <https://www.superconductor.com:443/pricing> (301) | Reviewer | 200, 303,243 | Superconductor credits with no per-seat charge. |
| S82 | <https://coder.com/docs/ai-coder> | Reviewer | 200, 188,379 | Workspace execution and distinct Coder agent surfaces. |
| S83 | <https://coder.com/docs/ai-coder/agents> | Reviewer | 200, 244,111 | Native self-hosted Agents loop; not a third-party-tool wrapper. |
| S83 | <https://coder.com/docs/ai-coder/agents/tasks-to-chats-migration/> | Reviewer | 200, 475,366 | Tasks API removed; Agents Chats API is the native successor. |
| S83 | <https://coder.com/docs/ai-coder/tasks> → <https://coder.com/docs/ai-coder/agents> (308) | Reviewer | 200, 244,111 | Old Tasks docs redirect to Agents. |
| S84 | <https://coder.com/pricing> | Reviewer | 200, 266,698 | Community hosts third-party tools; plan grid scopes governance and does not list Community audit logging. |
| S86 | <https://ona.com> | Reviewer | 200, 317,064 | Homepage markets governed background agents and lists summit speakers; not new-signup evidence. |
| S86 | <https://ona.com/docs/ona/getting-started> | Reviewer | 200, 197,569 | New customer signup closed; existing customers/organizations continue. |
| S90 | <https://github.com/vercel-labs/coding-agent-template> | Reviewer | 200, 436,041 | Vercel template is a supply-side building block. |
| S91 | <https://github.com/e2b-dev/E2B> | Reviewer | 200, 328,452 | E2B sandbox SDKs are a supply-side building block. |
| S92 | <https://github.com/daytonaio/daytona> | Reviewer | 200, 289,671 | Repository archive badge; operating service status not established. |
| S95 | <https://orkes.io> | Reviewer | 200, 242,694 | Orkes workflow category comparator. |
| S96 | <https://temporal.io/solutions/ai> | Reviewer | 200, 312,800 | Temporal durable-execution category comparator. |
| S98 | <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents> | Reviewer | 200, 79,299 | Dated Stripe homegrown agent claims and build reasons. |
| S99 | <https://builders.ramp.com/post/why-we-built-our-background-agent> | Reviewer | 200, 5,654 | Ramp build/early access as metadata only, not an independently retrieved article body. |
| S100 | <https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1> | Reviewer | 200, 111,714 | Spotify’s internal Honk and Fleet Management implementation; not a literal in-house quotation. |
| S101 | <https://linear.app/developers/agents> | Reviewer | 200, 506,317 | Linear agent integration is adjacent supply, not direct buyer evidence. |
| S102 | <https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents> | Reviewer | 200, 635,217 | Third-party preview and account/org/enterprise enablement; not self-hosted runner support. |
| S103 | <https://www.conductor.build/changelog/0.95.0-agents-that-manage-your-local-workspaces> | Reviewer | 200, 47,755 | Settings moved into the app in 0.95.0. |
| S105 | <https://www.conductor.build/changelog/0.101.0-multi-repo-workspaces> | Reviewer | 200, 46,495 | Multi-repo workspaces introduced as experimental. |
| S109 | <https://cursor.com/blog/joining-spacex> | Reviewer | 200, 141,745 | Cursor’s SpaceX acquisition announcement. |
| S110 | <https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/> | Reviewer | 200, 356,989 | Change-of-control notice, proposed Nov 12 shutoff and temporary model-access extension. |
| S112 | <https://coder.com/docs/ai-coder/agent-relay> | Reviewer | 200, 197,471 | Agent Relay Premium Beta; relay dispatch is not the workspace worker’s tool execution. |
| S113 | <https://antigravity.google> | Reviewer | 200, 219,391 | App download and one local agents hit; no control-plane attribution. |
| S114 | <https://antigravity.google/docs/overview> | Reviewer | 200, 336,087 | One local agents hit; named IDE extensions, not the app/offers, expressly GA. |
| S114 | <https://antigravity.google/docs/enterprise/> | Reviewer | 200, 223,998 | Organization-scoped Google Cloud model access; no self-host or control plane hit. |
| S115 | <https://antigravity.google/pricing> | Reviewer | 200, 188,088 | One Generally Available badge, on the individual offer; not all offers. |
| S116 | <https://github.com/BloopAI/vibe-kanban/blob/main/docs/self-hosting/deploy-docker.mdx> | Reviewer | 200, 349,017 | 200 reviewer blob; earlier reviewer rate-limited. Same guide title and content. |
| S116 | <https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/docs/self-hosting/deploy-docker.mdx> | Reviewer | 200, 12,934 | Raw guide supports a self-hosted team server; matches checked-in file. |
| S117 | <https://dev.meta.ai/docs/muse-code> | Reviewer | 200, 309,811 | Meta Muse Code surface and qualified workflow-rollout availability. |
| S118 | <https://registry.npmjs.org/@getpaseo/hub> | Reviewer | 200, 53,834 | Nine versions; first 0.5.0 Aug 20, latest 0.12.0 Nov 26; Apache-2.0. |
| S119 | <https://orca.dev/enterprise> | Reviewer | 200, 76,177 | Open-source server, every change in worktree/PR, and one explicitly advertised audit trail. |
| S120 | <https://paseo.sh/docs/hub/triggers/github> | Reviewer | 200, 61,807 | PR trigger and prompt quote continuous in code; not a required merge gate. |
| S121 | <https://coder.com/docs/reference/api/workspaces> | Reviewer | 200, 401,351 | 23 Workspaces operations. Lifecycle mutations belong to Builds. |
| S122 | <https://coder.com/docs/reference/api/builds> | Reviewer | 200, 384,962 | Builds documents workspace lifecycle; 12 operations listed including one labelled removed. |
| S122 | <https://coder.com/docs/reference/api/builds/create-workspace-build/> | Reviewer | 200, 603,467 | Build creation supports start, stop and delete transitions, not invariant compliance. |
| S124 | <https://ona.com/stories/ona-joins-openai> | Reviewer | 200, 148,103 | June agreement and August closing update; does not connect acquisition to signup or model access. |
| S2, S24, S29, S31 | `https://hacker-news.firebaseio.com/v0/item/{id}.json` (50 cited IDs) | Reviewer | 200 × 50, 19,732 | Complete ID and timestamp census; 46 comments, four stories, 13 UTC/Pacific differences. |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50370063.json> | Reviewer | 200, 369 | Self-reported cloud purchase and refund in process; no amount. |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50370446.json> | Reviewer | 200, 417 | Reported feature benefit and request are in different paragraphs; neither is buyer verification. |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50374171.json> | Reviewer | 200, 191 | One substitution report, qualified by harness and model support. |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50374681.json> | Reviewer | 200, 223 | One commenter’s no-moat opinion. |
| S24 | <https://hacker-news.firebaseio.com/v0/item/50374304.json> | Reviewer | 200, 312 | Nov. 4 Pacific / Nov. 5 UTC; self-reported rebuild. |
| S31 | <https://hacker-news.firebaseio.com/v0/item/50407925.json> | Reviewer | 200, 1,276 | Title and metadata; source of the separately checked repository link. |
| S55 | <https://devin.ai/pricing> | Lead, curl compressed | 200, 684,300 | Saved Nov. 29 layout matches the reviewer repeat fetch and supports the historic card wording. |
| S63 | <https://orca.dev/sitemap.xml> | Lead, curl compressed | 200, 120,052 | 679 URLs, 610 plugin details. Exact same documentation set as reviewer’s later same-day sitemap. |
| S75 | <https://www.vibekanban.com/blog/shutdown> | Earlier reviewer, curl compressed | 000, 0 | TLS failure, curl exit 35. Not evidence about the live page’s contents. |
| S75 | <http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown> | Earlier reviewer, curl compressed | 200, 43,337 | Earlier archive response; separate from both reviewer archive copies. |
| S116 | <https://github.com/BloopAI/vibe-kanban/blob/main/docs/self-hosting/deploy-docker.mdx> | Earlier reviewer, curl compressed | 429, 1,474 | Rate-limited blob; not evidence of its contents. |
| S116 | <https://raw.githubusercontent.com/BloopAI/vibe-kanban/main/docs/self-hosting/deploy-docker.mdx> | Earlier reviewer, curl compressed | 200, 12,934 | Readable raw guide; byte length matches reviewer fetch. |

### Learnings / mistakes

- Reviewer: I initially had only the smaller Devin response. The later independent fetch and the saved lead body reproduced the card cited by the author; record variants instead of treating different bytes as a contradiction (rule 1).
- Author: A pursued refund became a completed refund in the PRD handoff, and a hosting guide became evidence of hosting and of market demand. Keep status, reference architecture and observed outcomes separate (rule 1).
- Earlier reviewer: The partial closed the old split-Facts finding before reconciling the later audience text. Recheck independent dated claims and their handoffs before assigning closure (rule 3).


## Confirmation of v6 (DRAFT v6, 2026-11-30)
Reviewer: GPT-6.2 Sol. Author (v2–v6): Opus 5.5.

### Verdict
**REVISE.** Keep R1 at DRAFT v6 and keep v2 as the approved baseline. Five blocking findings and one advisory remain. Nine of the ten v5 findings are closed and one is partly closed; four lead items are closed and two are partly closed. The repaired primary-source quotations stand. The blockers concern Facts structure, the scope and carry-through of changed evidence, and the difference between possible supply and observed demand. The combined open-edition gap remains MED; only O2a is eliminated. No audience label, confidence or option recommendation changes.

### Findings and exact fixes

1. **[BLOCKING — rule 3] The one-fact rule was applied to the old punch list, not to every Facts line v6 touched.** The two changelog items at L73 have independent scopes; the HN requests at L106 are three subjects plus one independent release; L131 joins runtime architecture to a separately countable list of guides; L308 joins five independently sourced building blocks. L69 joins the early brief, the reversal and open operational questions. L43 may keep the shared Cloud Computer feature and its applicability together, but still needs its observation date under ruling 11. These are not quotation defects. Keep the one comment/one episode and one feature/eligibility exceptions from v5 B2.

   Replace L43 beginning `- Org-level "Cloud Computer"` with:

   ```markdown
   - As of 2026-11-30, Conductor documents an org-level "Cloud Computer" that supplies new cloud workspaces with shared repositories (up to 50 GitHub repos), environment variables, secrets and software from the active build. The install script runs during the build, and the active build can be an earlier successful build the organization reactivated [S18].
   ```

   Replace L69 beginning `- **Correction to the project's prior knowledge:**` with the following. The schedule is historical, not observed service state; L423 stays open and retains the paid-tier question.

   ```markdown
   **Correction to the project's prior knowledge**
   - 2026-11-04: Conductor's Cloud wind-down schedule, summarized in the earlier project brief, set 2026-11-13 as the date Cloud would become read-only [S23].
   - 2026-11-04: The same schedule set 2026-11-20 as the date Cloud would shut down and deletion of Cloud user data would start [S23].
   - 2026-11-04: For the local Mac app, the schedule summarized in the earlier brief promised new models and critical bug fixes until early 2027, when the local wind-down would start [S23].
   - 2026-11-12: Conductor's co-founder announced that development would continue [S25].
   - 2026-11-13: Conductor's 0.94.2 changelog confirmed that the announced shutdown was canceled [S27].
   - As of 2026-11-30, the homepage links to the signup page [S6].

   Whether Cloud went read-only or deleted any data before the reversal and whether sign-ups have reopened remain UNVERIFIED (see Open questions).
   ```

   Replace L73 beginning `- 2026-11-25 (0.101.0): experimental multi-repo workspaces` with:

   ```markdown
   - 2026-11-25 (0.101.0): Conductor introduced an experimental multi-repo workspace setting to "work on several repositories at once from within one workspace" [S105].
   - 2026-11-25 (0.101.0): agents in local workspaces can add folders, clone repositories and create projects "after checking with you first" [S105].
   ```

   Replace L106 beginning `- Requested or missing: open-sourcing the app` with:

   ```markdown
   - 2026-11-04: HN commenters called for open-sourcing the Conductor app or its core (50369888, 50369909 and 50374718 [S24]).
   - 2026-11-04: HN commenters described needing multi-machine control or the ability to run work on their own networked devices (50369888, 50371142 and 50371299 [S24]).
   - 2026-11-05: one HN commenter said Conductor did not work well for work spanning several repositories (50377216 [S24]). See §1 (Post-draft changes).
   ```

   Replace L131 beginning `- Cursor Self-Hosted Machines: the customer's worker` with:

   ```markdown
   - As of 2026-11-30, Cursor documents Self-Hosted Machines as customer-managed workers that run the tools while Cursor runs the agent loop [S47].
   - As of 2026-11-30, Cursor lists eleven partner guides for running Self-Hosted Machines workers, including E2B, Daytona, Modal, Vercel and Coder [S47].
   ```

   Replace L308 beginning `- Closest signals are building blocks, not purchases:` with:

   ```markdown
   Closest signals are building blocks, not purchases:
   - As of 2026-11-30, Vercel publishes a coding-agent template that uses Vercel Sandbox [S90].
   - As of 2026-11-30, LangChain's open-swe repository describes an open-source asynchronous coding agent [S89].
   - As of 2026-11-30, Linear documents how to build and distribute agents for its platform [S101].
   - As of 2026-11-30, Cursor provides partner guides for running Self-Hosted Machines workers on partner platforms [S47].
   - As of 2026-11-30, Coder's Premium plan lists "Customizable branding" [S84].
   ```

2. **[BLOCKING — rule 1] The proposed VISION edit loses the documented runner condition and leaves execution location ambiguous.** [S53]'s announcement is broader than the current setup documentation [S54]. Do not write that a runner documented for Copilot as a product is available in every environment, or that third-party agent execution has been shown to happen inside GitHub's cloud. The governance plane is the safe location claim. The absence is bounded to [S125]'s two articles; each navigation has one third-party-agent link, not a configuration instruction. R3 §4 L58 uses the launch phrasing without this current distinction; HLD-000 §3.3 treats it as the precedent for runner reuse. R2 L77 already distinguishes runner environments from the third-party preview; PRD-000 L12–14 does not claim runner scope.

   At L435 beginning `- **VISION.md (maintainer), new in v3`, remove the three sentences starting `In the same paragraph, the sentence beginning` and insert the following as a separate bullet immediately after that line, then insert the R3 bullet below under `- **R3 business case:**`. At L433 beginning `- **VISION.md (maintainer):** the v1 items`, replace `Agent HQ now hosts Claude and Codex in public preview [S102].` with `GitHub lists Claude and Codex as third-party coding agents in public preview (as of 2026-11-30) [S102]; in VISION Phase 0 use "offers access to" instead of "hosts" in the bullet beginning "Agent HQ hosts Claude and Codex".` Under the HLD bullet beginning `- **docs/design/HLD-000-platform-overview.md (owner):**` append the HLD sentence below. These are recipient instructions, not additional execution claims.

   ```markdown
   - **VISION.md (maintainer), GitHub runner scope:** in the opening thesis, replace the sentence beginning "GitHub Agent HQ is the strongest cross-vendor incumbent" with: As of 2026-11-30, GitHub Agent HQ is the strongest cross-vendor incumbent in this comparison. GitHub offers access through paid Copilot and describes enterprise policies and audit logging in its GitHub-hosted control plane [S53]; third-party coding agents are in public preview [S102]. Separately, GitHub documents self-hosted runners for Copilot in the cloud in its GitHub Actions-based environment [S54]. Not found in the main text of the two Copilot runner configuration articles: runner settings for third-party coding agents (as of 2026-11-30) [S125]. Third-party runner support remains UNVERIFIED.
   ```

   ```markdown
     - In R3 §4's Agent HQ bullet beginning `GitHub "Agent HQ", published`, attribute the original compute wording to the 2025-10-28 announcement [S53]; add: As of 2026-11-30, GitHub documents self-hosted runners for Copilot in the cloud in its GitHub Actions-based environment [S54]. That is separate from third-party coding agent public preview [S102]; third-party runner support remains UNVERIFIED (not found in the main text of the two Copilot runner configuration articles [S125]).
   ```

   ```markdown
   In the HLD Background sentence beginning "Prior attempts narrow the gap", replace the GitHub Agent HQ clause with "GitHub Agent HQ provides a GitHub-hosted control plane with third-party coding agents in public preview (R1 §3a, table 3e; as of 2026-11-30)" [S53][S102]; do not infer where each third-party agent executes. In §3.3 Option 3, replace the Pros clause beginning "Reuses an existing runner fleet" with: Can reuse an existing CI runner fleet; the precedent is Copilot in the cloud in its GitHub Actions-based environment (R1 §3a, table 3e; as of 2026-11-30) [S54].
   ```

3. **[BLOCKING — rule 1] The Cloud FAQ correction stops at one R3 bullet, and the BRIEF handoff says no work remains.** An invitation to discuss an Enterprise plan is not a statement of exclusive product eligibility or firm launch scope. R3's §A parenthesis repeats the earlier interpretation, and its hypothetical PR and open question inherit it. The historical R3 §4 splice is cited as receiver text; the replacement direction itself is largely sound. The API is documented for Conductor cloud workspaces and labelled beta. Prefer affirmative documented scope rather than a tested claim about what the API rejects.

   Replace L436 beginning `- **BRIEF.md (maintainer):**` with:

   ```markdown
   - **BRIEF.md (maintainer):** in What we already know, replace the Enterprise-only description of Conductor self-hosting with: As of 2026-11-30, Conductor's Cloud FAQ says it is building a self-hosted cloud offering and invites those interested in exploring it as part of an Enterprise plan to contact the team [S17] (R1 §1). The invitation does not establish an Enterprise-only offer.
   ```

   At L453 beginning `  - In R3 §C's "Open-source conductors" bullet`, leave the Orca and Sources instructions intact. Replace the two sentences starting `In R3 §4's Conductor bullet` with this separate bullet under the same R3 parent:

   ```markdown
     - In R3 §4's opening Conductor bullet, replace the Git-host clause and the self-hosting clause (retain the transcript-storage sentence separately) with: As of 2026-11-30, Conductor's Cloud FAQ answers the question about other Git hosts with "Not yet. Cloud workspaces support GitHub repositories. Use local workspaces for repositories hosted elsewhere." On using one's own cloud machines, it says "Not yet, but we are building a self-hosted cloud offering." It separately invites those interested in exploring that offering as part of an Enterprise plan to contact the team [S17]. In the same bullet and the Conductor threat-map entry in §C, describe the documented API as a beta API for Conductor cloud workspaces [S20] (as of 2026-11-30). In §A's Audience 1 entry, remove `, Conductor (self-hosting as an Enterprise plan still being built)` from the monetizing comparables. After the sentence ending `(§1, §3, §4).`, add: Separately, Conductor says a self-hosted cloud offering is in development; the FAQ invites Enterprise enquiries but does not establish a shipped or priced offer (as of 2026-11-30) [S17]. In §F, replace "the self-hosted Enterprise option" with "the self-hosted cloud offering" and keep the hypothetical non-shipment assumption. In Open questions ask: When might Conductor ship its self-hosted cloud offering, will it stay cross-vendor, and what will the plan and pricing terms be [S17]? In Handoffs to R1 replace "Conductor's Enterprise self-host status" with "Conductor's self-hosted cloud offering".
   ```

   At L390 beginning `  - Pros: the strongest build-own evidence`, replace only `Conductor itself planned this [S17]` with `Conductor's Cloud FAQ says it is building a self-hosted cloud offering (as of 2026-11-30) [S17]`.

4. **[BLOCKING — rule 1] The receiving R3 timeline repeats the repaired X splice and misstates the prompt.** R3 §4 L55 cites the same post and reply as R1 §1. The source separates the announcement heading from the next paragraph; the question was whether the acquisition fell through, not whether the team had left Meta. The dated changelog confirms the reversal, not legal ownership; the full changelog separately records removal of the Cloud banner. The BRIEF paragraph singled out by the author also treats ownership as verified. At L436 beginning `- **BRIEF.md (maintainer):**`, append `In the same bullet, retain that Conductor is proprietary but replace the ownership assertion with: Conductor announced it was joining Meta [S22] and later said it was continuing development there [S26]; legal ownership and deal terms remain UNVERIFIED.` Insert below the R3 FAQ handoff (do not edit the receiving documents here):

   ```markdown
     - In R3 §4's timeline entry beginning `2026-11-12: co-founder post`, paraphrase the announcement instead of joining its paragraphs: On 2026-11-12 the co-founder said Conductor would continue development [S25]. Asked on X "Did acquisition fall through?", the co-founder replied "nope, we're doing it here at Meta!!" [S26]. On 2026-11-13 Conductor's 0.94.2 changelog confirmed the reversal [S27]; the full changelog records removal of the Cloud shutdown banner [S3]. Leave deal structure and ownership UNVERIFIED.
   ```

5. **[BLOCKING — rule 1] The Audience 3b evidence summary still suggests evidence of embedders.** Cursor documents reference designs, Linear documents distribution of agents and Coder lists a branding feature; none of those citations identifies a third-party conductor buyer. R3 §A L85 also turns the feature-benefit paragraph of 50370446 into the request; the second paragraph asks for a comparable product, not a white-label deal. Its confidence rationale calls both items self-reported, though the API examples are reported by the vendor. Do not remove the positive supply signals or raise or lower the verdict on this account. Replace L369 beginning `- R3 v4 splits this audience into 3a/3b` with the first bullet below. Insert the second under `## Analysis`, after L375 beginning `- **Vendor surfaces overlap.**`. Add the third under L445 beginning `- **R3 business case:**`:

   ```markdown
   - As of 2026-11-30, [R3 v4 §A](R3-business-case.md) distinguishes agent-product startups (3a) from possible embedders (3b).
   ```

   ```markdown
   - **Embedder demand remains unverified.** Confidence LOW: Cursor's partner guides [S47], Linear's agent integrations [S101] and Coder's branding feature [S84] are supply-side signals (as of 2026-11-30), and §4 found no primary example of a buyer embedding a third-party conductor for its own end users.
   ```

   ```markdown
     - In R3 §A's Audience 3b bullet, replace the text starting `Signals are weak:` through the end of the bullet with: Signals are weak. On 2026-07-30, Conductor reported that its API users had built mobile apps, UI clients and internal tools such as Slackbots [S15]. On 2026-11-04, one HN commenter reported a productivity benefit from cloud webhooks, a workspace/session API and isolated VMs, and separately asked for alternatives comparable to Conductor Cloud (50370446 [S24]). A later channel, to test in direct conversations (§G). (LOW: one vendor report and one user report, no identified buyer.)
   ```

6. **[ADVISORY] Two handoffs still name the replaced draft.** At L455 `- **docs/design/HLD-000-platform-overview.md (owner):**` and L456 `- **docs/plans/ (owner):**`, replace only `while v5 is a draft` with `while the current R1 revision is a draft`. Keep HLD's actual citation to the approved v2 baseline until a revision is approved. PLAN-000's Inputs row repeats the HLD Inputs text explicitly; no change to the comparator, AI-2 dependencies or the older dated search record is indicated.

### Rulings on A and B

| Item | Ruling |
|---|---|
| A1 | Accept the thematic label at L102. It gives the Pacific date, identifies a single self-reported episode, cites 50370446 [S24], and quotes paragraphs 1 and 2 separately. No need to substitute the reviewer's lead-in. |
| A2 | Appending is not itself a defect. Separate bullets are preferable here because the VISION gap and runner requests, and the R3 Orca and Conductor requests, have different recipients within those documents and different evidence. Revise the content as in B3; no format-only finding. |
| A3 | Accept attribution to the earlier brief on the supplied first-edition copy, L49–51, not on reconstructed wording or a version-history search. The attribution fix passes; the composition of L69 does not. See B2. |
| A4 | Accept the L91–93 split. The affected line had two reports, now one per dated bullet; neither requires restoration of the old elision. See B1. |
| B1 | Uphold. Ruling 11 controls the edited Facts as a whole. In [S24], 50377383 is Nov. 5 Pacific and the complete inner quotation sits in a single paragraph; 50374681 is Nov. 4 Pacific and the second quotation is literal. Both item IDs are pinpoints under the section's shared [S24] citation. The original line-target list does not require leaving the two statements fused. |
| B2 | Uphold the lead's reading of the supplied first-edition brief, L49–51: it records the read-only and shutdown schedule, deletion afterwards, and local support through early 2027 before winding down. L69 no longer pretends to quote it. [S25][S27] establish reversal, and [S6] links to a signup URL without establishing reopened service. The historical attribution, reversal and the two operational unknowns are distinct; see finding 1. |
| B3 | Partly uphold. At L435 the old VISION L8 words are quoted correctly; the proposed replacement is not a vendor quotation. [S53] supports policy, audit and a GitHub-hosted control plane; [S102] supports third-party preview; [S54] scopes documented Copilot self-hosted runners to the Actions environment. The replacement drops that last restriction and leaves execution and control-plane location conflated. R3 §4 L50's old FAQ strings and plain API clause are correctly identified as R3's own; the two new FAQ fragments are each literal in their respective [S17] paragraphs and the beta wording is a proposed paraphrase of [S20]. Keep that direction; extend it to the uses identified in findings 2–4. |
| B4 | Uphold with a classification caveat. L10 is the report's own heading shorthand; L103 contains an explicit editorial gloss inside the HN excerpt (50372271, paragraph 1), not verbatim bracketed words; L377 and L392 are premise and option labels, not vendor quotations. All four lines are byte-identical to v5. At L241 the phrase is inside one [S86] heading across an inline line break, not across separate blocks. Of the 13 handoff candidates, the L433 vendor-lock phrase summarizes prior R1, the three other L433 candidates and the two L434 candidates are proposed or current R1 wording, L436 names the current BRIEF heading, and the L435, L447, two L453, L454 and L455 candidates are recipient proposals. The L453 old FAQ extracts quote the receiving document, which joins those spans; they are not new R1 vendor quotations. I found no off-page vendor or HN quotation on the changed lines after checking source and paragraph identity; the new VISION proposal still fails on meaning, not literalness. |
| B5 | BRIEF L49: add a handoff because R1 now separates product development from the Enterprise invitation, and L436 incorrectly says no open item. Adopt the author's FAQ distinction, not the current exclusivity inference, and distinguish the team's public statements from verified legal ownership. BRIEF L52: no independent handoff required; the existing cross-vendor label is supported, and adding the public-preview caveat is a lead edit after approval (R1 §3a/table 3e, not §1). HLD-000 L15: reject the author's proposed runtime wording; clarify the control plane versus execution in the R1 handoff, rather than saying all third-party execution occurs in one host's cloud. Leave all three receivers frozen pending approval. |
| B6 | Uphold L3, the 2026-11-30 draft date and v2 as the approved baseline. Retain all audience labels/confidences: L418 uses the same literal in-progress refund as the PRD handoff, and no primary 3b buyer was found. Only O2a remains eliminated; the combined MED gap and the O5/O6 comparison stand. L423 and L425 remain open; a signup link and documents about vendor-controlled portions do not settle them. Keep earlier fetch dates on untouched observations. L425 is a permission question, not evidence that each vendor already ships a self-hosted runner. [S125] has two separately titled Copilot pages; both titles match their headings, the two links work, and L259's scoped absence stands with navigation disclosed in the log. Fix the stale 3b evidence characterization and handoffs, including the two status-reference phrases. |

### Disposition of v5 findings and lead items

| v5 item | Status | Evidence |
|---|---|---|
| 1 — split Facts | Closed | The eight specified groups in §§1, 3a, 3b, 4 and 5 are split. [S7], [S34]/[S35], [S65]/[S123], [S124], [S17] and [S102] support the distinct claims and the two Orca carry-throughs. The catalog's Instabox, Anona and Multipass entries are examples, not proof of a shared toggle prerequisite. The four dated star snapshots still range from 25k to 135k; the HN substitution and moat remarks are separate opinions; [S75], [S76] and [S27] give three distinct event facts. [S91], [S90] and [S92] support the separate Audience 3 bullets; the archive badge is not evidence the service shut down. Separate newly touched lines are considered below. |
| 2 — refund | Closed | The second paragraph of HN 50370063 [S24] supports the same in-progress wording in the Audience 2 verdict and PRD handoff. It gives no amount or outcome; [S19][S71][S55] are list prices and [S27] defeats the shutdown premise. |
| 3 — Cursor guides | Partly | [S47] calls these reference architectures and names the customer's worker and Cursor's loop separately. I counted eleven external links under Partner guides; the reference templates are outside that list. The rewritten passages no longer infer deployment or a standalone buyer market; [S15] separately reports UI clients. The stale Audience 3b summary still treats supply-side signals as indirect evidence of the embedder segment; see finding 5. [S48] carries the pricing claims, not the worker or guides. New Facts-format issue tracked separately. |
| 4 — Copilot runner scope | Closed | [S54] places self-hosted runners in the Actions-based Copilot-in-the-cloud choice. [S102] gives third-party public preview and controls, not equivalent runner support; [S125] consists of a cloud-agent and a code-review page. [S53] names Agent HQ and its control plane. The new recipient wording is checked separately in B3. |
| 5 — Cloud FAQ | Closed | [S17]'s question heading and answer paragraph are no longer one quotation; the product-development statement and the Enterprise invitation are distinct in §1, table 3e and Audience 1. [S19] is an earlier differently worded FAQ and remains the archived pricing citation; removing it from the two §1 bullets loses no evidence needed there. |
| 6 — feature status | Closed | [S35] supports public beta, Team and Enterprise, off by default and an Anthropic-hosted control plane; [S47] supports Cursor's vendor-run loop. [S33] and [S37] support the three separate labels on the Claude row. [S20] supports the API beta and MCP server across §4, Analysis, O3, table 3e and the handoffs; [S123] scopes beta to Remote Orca Servers. [S105] labels multi-repo workspaces experimental, not the separate local-agent release item. The Antigravity row is unchanged. |
| 7 — Ona signup | Closed | The §3c insertion [S86] carries both the signup boundary and the existing-organization exception, not a shutdown or model-supply inference. |
| 8 — historical log | Closed | v5 L615 differs only by one 305-byte removal; the v5 finding-13 row still carries the Codex and Emdash source notes. The remainder of the old log is unchanged. |
| 9 — cross-paragraph HN quote | Closed | [S24] item 50370446, 2026-11-04 Pacific: the feature benefit is in paragraph 1 and the request is in paragraph 2. The §2 and §5 fragments now each stay in one paragraph. |
| 10 — current Analysis | Closed | The VISION and R3 text no longer calls v4 the current analysis. [S66][S67][S119] support the limited dispatch and server clauses; neither disproves the combined MED gap. |
| Lead (a) — Git hosts FAQ | Closed | §1 quotes one answer paragraph from [S17]; the shared Cloud Computer feature and 50-repository cap are separately supported by [S18]. |
| Lead (b) — reversal post | Closed | The three quoted text paragraphs are separate in [S25]; the fourth mirror paragraph is emoji only and is not quoted. [S26] confirms the actual prompt and answer; the description is dated to the fetch as a profile field, not to the post. R3's retained use belongs to item (f). |
| Lead (c) — desktop comments | Closed | Both §2 facts are dated 2026-11-04 Pacific; 50371521 stops before the original period, without moving the later question mark. 50374171 keeps its harness/model exception. |
| Lead (d) — earlier brief | Partly | The supplied first-edition brief, L49–51, supports the unquoted account. The current brief is not the source of those old words. The revised line still groups independent facts and an open question (finding 1). The current brief handoff is a separate issue (finding 3). |
| Lead (e) — observer comments | Closed | The full inner quotation and the isolated word illustrative match 50377383 after typographic normalization. It was Nov. 5 Pacific; 50374681 was Nov. 4. The two comments are now separate Facts. |
| Lead (f) — receiving docs | Partly | Both requested handoffs are present. The VISION recipient wording drops the Actions-only qualification and can still imply GitHub hosts self-hosted execution. The R3 §4 FAQ/API direction is supported in substance, but other R3 uses of the corrected facts were missed; HLD also generalizes the runner precedent. See B3 and the findings. |

### Source audit

The byte comparison reproduced 86 added and 40 removed lines. The one authorized edit to the old log was the exact 305-byte removal; the older source corrections and v5 finding-13 row remain. The new log has 11 rows. Grouped diff blocks and the public signup URL explain the lead checker's three apparent failures; passing the structural checks is not the same as passing the Facts and handoff review.

The reviewer fetched each web source below with `curl -LsS --compressed` and a browser user agent, including HN item JSON and X post JSON through the cited mirror. All returned HTTP 200 and exit 0. The date is **2026-11-30 Pacific** for every time in the reviewer rows; the byte counts are decoded response bodies, not header or extraction lengths. Multiple entries are separate captures. Archived page dates and event dates are not fetch dates. Article/visible-body counts exclude script, style, hidden nodes and similar non-content; where stated I used case-insensitive whole-word or whole-phrase matches. Quotations were checked within a text node or across inline tags only, or in the indicated single HN/X paragraph. Typographic apostrophes and quotation marks were normalized for presentation.

| Source | URL or public document | Copy and tool; Pacific time and decoded bytes | Check and result |
|---|---|---|---|
| S3 | Full changelog: <https://www.conductor.build/changelog> | Reviewer, curl; 02:33:50, 109,992 B | Records removal of the Conductor Cloud shutdown banner independently of the reversal paragraph. |
| S6 | Conductor homepage: <https://www.conductor.build/> | Reviewer, curl; 02:26:22, 109,437 B; 02:32:42, 109,437 B | Links to the signup URL; endpoint behavior, reopened access and paid-tier terms were not tested. |
| S7 | Conductor introduction: <https://docs.conductor.build> → <https://www.conductor.build/docs> | Reviewer, curl; 02:24:58, 131,360 B | Two separate paragraphs support L24 and L25, including final punctuation. |
| S15 | Conductor Cloud release: <https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud> | Reviewer, curl; 02:24:58, 61,091 B; 02:32:42, 61,091 B; 02:47:10, 61,091 B | July 30 release reports users building mobile apps, UI clients and internal tools; not evidence of a white-label buyer. |
| S17 | Conductor Cloud FAQ: <https://www.conductor.build/docs/cloud/faq> | Reviewer, curl; 02:24:58, 150,038 B; 02:32:42, 150,038 B; 02:39:38, 150,038 B | Two distinct answer paragraphs support the GitHub/local distinction and the self-hosting status. Enterprise is mentioned in an invitation, which does not establish an exclusivity condition. |
| S18 | Cloud Computer: <https://www.conductor.build/docs/cloud/cloud-computer> | Reviewer, curl; 02:26:22, 146,319 B; 02:32:42, 146,319 B | Documents what new workspaces inherit from the active build, up to 50 GitHub repositories, install software and activation of a previous successful build. |
| S19 | Conductor pricing, archived 2026-09-29: <http://web.archive.org/web/20260929175413/https://www.conductor.build/pricing> | Reviewer, curl; 02:24:58, 67,840 B | Lists distinct Pro and Teams prices and older FAQ wording. No money paid or Enterprise-only restriction is established by the capture. |
| S20 | Conductor API docs: <https://docs.conductor.build/api> → <https://www.conductor.build/docs/api> | Reviewer, curl; 02:26:22, 260,683 B; 02:32:42, 260,683 B; 02:39:38, 260,683 B | Beta; documents cloud workspace control, read-only transcript SQL and the Conductor MCP server. No API rejection or authorization test performed. |
| S22 | Conductor 0.93.0: <https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta> | Reviewer, curl; 02:34:32, 41,980 B | Original November 4 announcement: Cloud schedule and local new models and critical fixes through early 2027. Also the primary wording on joining Meta. |
| S23 | Conductor shutdown announcement, archived 2026-11-06: <http://web.archive.org/web/20261106225120/https://www.conductor.build/announcement> | Reviewer, curl; 02:34:32, 60,692 B; 02:46:54, 60,692 B | Separate dated schedule cards for November 13 read-only and November 20 shutdown and beginning of Cloud data deletion; FAQ describes local wind-down starting in early 2027. |
| S24 | HN 50369888: <https://hacker-news.firebaseio.com/v0/item/50369888.json> | Reviewer, curl; 02:26:23, 824 B; 02:32:43, 824 B | Nov. 4 Pacific; requests open source in paragraph 1 and reports the Orca move for machine/remote control separately in paragraph 2. |
| S24 | HN 50369909: <https://hacker-news.firebaseio.com/v0/item/50369909.json> | Reviewer, curl; 02:26:23, 291 B; 02:32:43, 291 B | Nov. 4 Pacific; asks for open source. |
| S24 | HN 50370063: <https://hacker-news.firebaseio.com/v0/item/50370063.json> | Reviewer, curl; 02:24:58, 369 B; 02:33:50, 369 B | Nov. 4 Pacific; three paragraphs. Paragraph 2 has the in-progress refund wording used in L418 and L454. The comment states no amount or outcome. |
| S24 | HN 50370446: <https://hacker-news.firebaseio.com/v0/item/50370446.json> | Reviewer, curl; 02:24:58, 417 B; 02:32:43, 417 B; 02:47:10, 417 B | Nov. 4 Pacific; paragraph 1 reports what improved productivity; paragraph 2 requests Cloud rather than merely Local alternatives. L102/L362 quote separate spans; it is the same commenter in both. |
| S24 | HN 50371142: <https://hacker-news.firebaseio.com/v0/item/50371142.json> | Reviewer, curl; 02:26:23, 373 B; 02:32:43, 373 B | Nov. 4 Pacific; describes needing one tool for a multi-machine setup. |
| S24 | HN 50371299: <https://hacker-news.firebaseio.com/v0/item/50371299.json> | Reviewer, curl; 02:26:23, 380 B; 02:32:43, 380 B | Nov. 4 Pacific; reports wanting to run work on personally networked devices. |
| S24 | HN 50371521: <https://hacker-news.firebaseio.com/v0/item/50371521.json> | Reviewer, curl; 02:26:22, 185 B | Nov. 4 Pacific; L88 ends the quotation before the source period, without importing the question mark from the next sentence. |
| S24 | HN 50372271: <https://hacker-news.firebaseio.com/v0/item/50372271.json> | Reviewer, curl; 02:26:23, 588 B | Nov. 4 Pacific; unchanged L103 adds the marked explanatory bracket within a quotation from paragraph 1. |
| S24 | HN 50374171: <https://hacker-news.firebaseio.com/v0/item/50374171.json> | Reviewer, curl; 02:24:58, 191 B | Nov. 4 Pacific; the literal desktop comparison includes the harness/model qualification at L87/L353. |
| S24 | HN 50374681: <https://hacker-news.firebaseio.com/v0/item/50374681.json> | Reviewer, curl; 02:24:58, 223 B | Nov. 4 Pacific; one paragraph contains the moat opinion used at L93 and L356. |
| S24 | HN 50374718: <https://hacker-news.firebaseio.com/v0/item/50374718.json> | Reviewer, curl; 02:26:23, 229 B; 02:32:43, 229 B | Nov. 4 Pacific; asks for open-sourcing the core or app in paragraph 2. |
| S24 | HN 50377216: <https://hacker-news.firebaseio.com/v0/item/50377216.json> | Reviewer, curl; 02:26:23, 478 B; 02:32:43, 478 B | Nov. 5 Pacific; paragraph 1 reports difficulty with work across repos. The Nov. 25 release is a different source and event. |
| S24 | HN 50377383: <https://hacker-news.firebaseio.com/v0/item/50377383.json> | Reviewer, curl; 02:26:23, 259 B | Nov. 5 Pacific; the full inner quotation and illustrative fragment occur in one paragraph, normalizing smart punctuation only. |
| S25 | X post via mirror JSON: <https://api.fxtwitter.com/i/status/2120973052024598620> | Reviewer, curl; 02:26:22, 5,224 B; 02:32:42, 5,224 B; 02:46:54, 5,224 B | Nov. 12 Pacific; three separate quoted text paragraphs and a fourth emoji-only paragraph. Account description is a separate field observed on the fetch date. |
| S26 | X question via mirror JSON: <https://api.fxtwitter.com/i/status/2120974877700083950> | Reviewer, curl; 02:26:22, 2,170 B; 02:32:42, 2,170 B | Nov. 12 Pacific; asks if the acquisition fell through, not if the team had left Meta. |
| S26 | X reply via mirror JSON: <https://api.fxtwitter.com/i/status/2120975128158945374> | Reviewer, curl; 02:26:22, 1,487 B; 02:32:42, 1,487 B | Nov. 12 Pacific; literal reply after the mention says work will continue at Meta. This is not legal ownership evidence. |
| S27 | Conductor 0.94.2: <https://www.conductor.build/changelog/0.94.2-conductor-is-back> | Reviewer, curl; 02:24:58, 37,068 B; 02:32:42, 37,068 B; 02:46:54, 37,068 B | Nov. 13 release confirms the reversal; heading and first paragraph are separate. |
| S33 | Claude Code agent teams: <https://code.claude.com/docs/en/agent-teams> | Reviewer, curl; 02:26:22, 450,530 B | Agent teams are Experimental; the designation is not for all Claude Code features. |
| S34 | Claude Code on the web: <https://code.claude.com/docs/en/claude-code-on-the-web> | Reviewer, curl; 02:24:58, 433,664 B | A single span says the default VM is Anthropic-managed; self-hosting is an alternative, not the default. |
| S35 | Claude self-hosted environments: <https://code.claude.com/docs/en/self-hosted-environments> | Reviewer, curl; 02:24:58, 280,107 B; 02:33:50, 280,107 B | Public beta, off by default, Team/Enterprise. The control plane remains Anthropic-hosted; L439 quotes its queue placement literally. |
| S37 | Claude Ship: <https://code.claude.com/docs/en/claude-ship> | Reviewer, curl; 02:26:22, 253,618 B | Code Review GA, PR Steward and Claude Approvals public beta. Supports the scoped 3e labels and the unchanged distinct bullets in §3a. |
| S47 | Cursor Self-Hosted Machines: <https://cursor.com/docs/cloud-agent/self-hosted> | Reviewer, curl; 02:24:58, 445,556 B; 02:32:42, 445,556 B | The customer worker runs tools; Cursor runs the loop. The main article calls the guides and templates reference architectures and says the customer owns infrastructure and validation. |
| S47 | Cursor partner guide index: <https://cursor.com/docs/cloud-agent/self-hosted/integrations> | Reviewer, curl; 02:24:58, 229,084 B; 02:32:42, 229,084 B | Eleven links in the main list after the Partner guides heading; reference templates are separate. Linking those guides does not observe a deployment. |
| S48 | Cursor pricing: <https://cursor.com/pricing> | Reviewer, curl; 02:24:58, 332,593 B; 02:33:50, 332,593 B | Pricing source retained for its price claims. Whole-phrase searches for Self-Hosted Machines and partner guides gave zero in the main element and visible body, so this is not the citation for L131. |
| S53 | Agent HQ announcement: <https://github.blog/news-insights/company-news/welcome-home-agents/> | Reviewer, curl; 02:24:58, 200,611 B; 02:32:43, 200,611 B; 02:39:38, 200,611 B | Names Agent HQ, describes the policy/audit control plane and access under a paid Copilot subscription. Its 2025 compute wording is broader than the scope of the current docs on runners. |
| S54 | Copilot environment matrix: <https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent> → <https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github> | Reviewer, curl; 02:24:58, 694,061 B; 02:32:43, 694,061 B; 02:39:38, 694,061 B | Self-hosted runners are supported for the Actions-based choice and excluded from cloud sandboxes. Whole-word third-party: 2 in main, both about services; 3 in visible body, including the navigation link. Agent HQ: 0 in both. |
| S55 | Devin pricing: <https://devin.ai/pricing> | Reviewer, curl; 02:24:58, 684,300 B | Teams card states $80 per month and Up to 100 users, which also appears in the table. Treat this as list price and capacity, not spend. |
| S61 | T3 Code repository: <https://github.com/pingdotgg/t3code> | Reviewer, curl; 02:36:21, 347,709 B | R1 L352 uses the historical API observation named in table 3e. The newer repository page is a distinct snapshot; not a new star count for that bullet. |
| S63 | Orca repository: <https://github.com/stablyai/orca> | Reviewer, curl; 02:36:21, 410,291 B | Historical 135k is the number paired with this source in table 3e, not a new measurement in this round. |
| S63 | Orca orchestration CLI: <https://orca.dev/docs/cli/orchestration> | Reviewer, curl; 02:40:41, 244,535 B | Supervised workers are part of the Experimental orchestration feature; the UI panel and switch are temporarily unavailable per the docs. |
| S63 | Orca CLI reference: <https://orca.dev/docs/cli/reference> | Reviewer, curl; 02:40:41, 449,363 B | Orca serve is also documented for headless environments; the Remote Orca Servers beta label is not a generic CLI maturity label. |
| S65 | Orca VM recipe catalog: <https://www.onorca.dev/plugins?kind=machines> → <https://orca.dev/plugins?__orca_moved=1&kind=machines> | Reviewer, curl; 02:24:58, 4,002,741 B | Eleven whole-phrase VM recipes hits in visible text. Instabox, Anona and Multipass descriptions support the distinct examples, not a shared switch prerequisite. |
| S65 | Orca Multipass recipe: <https://orca.dev/plugins/stablyai/orca-plugins/orca-multipass-recipes> | Reviewer, curl; 02:24:58, 120,383 B | Corroborates a local VM recipe; the catalog and product Experimental settings are different evidence. |
| S66 | Paseo repository: <https://github.com/getpaseo/paseo> | Reviewer, curl; 02:26:22, 379,741 B | Apache-2.0 repository and provider scope; 25k in the R1 table is the older baseline, not measured anew here. |
| S67 | Paseo Hub overview: <https://paseo.sh/hub> | Reviewer, curl; 02:26:22, 168,492 B | Distinguishes self-hosted and hosted Hub and describes the team surface. Not evidence of the whole proposed gate/audit/API combination. |
| S67 | Paseo Hub core concepts: <https://paseo.sh/docs/hub/concepts> | Reviewer, curl; 02:26:22, 55,709 B | A trigger maps event, schedule or webhook to a target daemon that starts or continues an agent. |
| S67 | Paseo Hub docs: <https://paseo.sh/docs/hub> | Reviewer, curl; 02:40:41, 53,041 B | Confirms the hosted and self-hosted distinction in the Hub documentation. |
| S67 | Paseo TypeScript SDK: <https://paseo.sh/docs/sdk> | Reviewer, curl; 02:40:41, 51,107 B | The TypeScript library drives a Paseo daemon; do not identify its API with the Hub API. |
| S68 | Herdr repository: <https://github.com/herdrdev/herdr> | Reviewer, curl; 02:36:21, 313,003 B | 53k in the R1 table is the older baseline, not measured anew here. |
| S71 | Paradev pricing: <https://paradev.com/pricing> | Reviewer, curl; 02:24:58, 620,429 B | Team $60 per user per month at monthly billing, not confirmed spend. |
| S75 | Vibe Kanban shutdown announcement, archived 2026-10-27: <http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown> | Reviewer, curl; 02:24:58, 43,344 B | Apr. 10 announcement, shutdown and literal business-model clause. It is this company’s account, not a reason attributed to Terragon. |
| S76 | Terragon repository and rendered README: <https://github.com/terragon-labs/terragon-oss> | Reviewer, curl; 02:24:58, 275,653 B | One dated January 16 snapshot notice describes the repository at shutdown. |
| S84 | Coder pricing: <https://coder.com/pricing> | Reviewer, curl; 02:26:22, 266,698 B; 02:32:43, 266,698 B | Premium includes Customizable branding. A listed vendor feature is not a customer deployment or purchase for an embedding use case. |
| S86 | Ona homepage: <https://ona.com> | Reviewer, curl; 02:26:22, 317,064 B | The L241 substring is in one heading across an inline line break. Cross-node is not cross-paragraph. |
| S86 | Ona signup docs: <https://ona.com/docs/ona/getting-started> | Reviewer, curl; 02:24:58, 197,569 B | One block says signup is closed and existing organizations and new members joining them can continue; no evidence of service shutdown. |
| S89 | LangChain open-swe: <https://github.com/langchain-ai/open-swe> | Reviewer, curl; 02:26:22, 346,621 B; 02:32:43, 346,611 B; 02:39:38, 346,615 B | README describes an open-source asynchronous coding agent; supply, not a sale. |
| S90 | Vercel coding-agent template: <https://github.com/vercel-labs/coding-agent-template> | Reviewer, curl; 02:24:58, 436,057 B; 02:32:43, 436,044 B | GitHub README documents a coding-agent template using Vercel Sandbox. |
| S91 | E2B repository: <https://github.com/e2b-dev/E2B> | Reviewer, curl; 02:24:58, 328,468 B | GitHub README identifies SDKs for starting and controlling sandboxes. |
| S92 | Daytona repository: <https://github.com/daytonaio/daytona> | Reviewer, curl; 02:24:58, 289,688 B | Archive banner applies to this repository; service status is left UNVERIFIED. |
| S101 | Linear agent platform: <https://linear.app/developers/agents> | Reviewer, curl; 02:26:22, 506,318 B; 02:32:43, 506,316 B | Documents building agents internally or for distribution to other organizations; not a conductor buyer. |
| S102 | Third-party coding agents: <https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents> | Reviewer, curl; 02:24:58, 635,217 B; 02:32:43, 635,217 B; 02:39:38, 635,217 B | Public preview and enablement at account/org/enterprise level. Whole-word Agent HQ and self-hosted: 0 in body and main. Each runner-link label occurs once in navigation and zero times in main. |
| S105 | Conductor 0.101.0: <https://www.conductor.build/changelog/0.101.0-multi-repo-workspaces> | Reviewer, curl; 02:26:22, 46,495 B; 02:32:42, 46,495 B; 02:39:38, 46,495 B | Nov. 25 experimental multi-repo setting and separate local-agent file/project capability; both literal fragments reproduced. |
| S119 | Orca enterprise page: <https://orca.dev/enterprise> | Reviewer, curl; 02:24:58, 76,177 B | Documents its open-source always-on server inside the customer’s network and separates it from other surfaces. |
| S123 | Orca settings: <https://orca.dev/docs/settings> | Reviewer, curl; 02:24:58, 190,467 B | Cloud VM setup controls are under Experimental. |
| S123 | Orca ways to run: <https://orca.dev/docs/ways-to-run> | Reviewer, curl; 02:24:58, 147,107 B | Cloud VM is the documented per-workspace setting under Experimental; distinguish it from the examples indexed by the plugin catalog. |
| S123 | Remote Orca Servers: <https://orca.dev/docs/remote-servers> | Reviewer, curl; 02:26:22, 177,527 B | Explicit beta for Remote Orca Servers; includes a headless Orca serve host for that use. |
| S124 | Ona transaction announcement: <https://ona.com/stories/ona-joins-openai> | Reviewer, curl; 02:24:58, 148,103 B | Agreement dated June 11 and a separate update dating close to Aug. 10; does not tie signup closure to the transaction. |
| S125 | Copilot cloud-agent runner article: <https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/configure-runner-for-coding-agent> | Reviewer, curl; 02:24:58, 640,589 B; 02:32:43, 640,589 B; 02:39:38, 640,589 B | Source title equals H1. Whole words third-party, Claude and Codex: 0 each in main; visible body is 1, 0, 0 respectively, with the one navigation link. |
| S125 | Copilot code-review runner article: <https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-runners> | Reviewer, curl; 02:24:58, 639,798 B; 02:32:43, 639,798 B; 02:39:38, 639,798 B | Source title equals H1. Whole words third-party, Claude and Codex: 0 each in main; visible body is 1, 0, 0 respectively, with the one navigation link. |
| BRIEF, first edition | docs/process/BRIEF.md, L49–51 of the supplied first edition | Lead-supplied copy; local read; 4,487 B | Confirms the old schedule and phase-out description; I did not reconstruct version history. |
| BRIEF, current | docs/process/BRIEF.md L40–54 | Repository working copy; local read; 5,377 B | Enterprise-only claim and cross-vendor wording assessed separately in B5. |
| VISION | VISION.md L8, L15–16, L42 and L79 | Repository working copy; local read; 12,591 B | Confirmed runner target, separate preview bullet, audit split and open self-host question. |
| R2 | docs/research/R2-technical-landscape.md L41, L44, L76–77 | Repository working copy; local read; 48,270 B | Customer execution versus vendor control/loop; needs Claude rollout qualifiers, not a new GitHub runner generalization. |
| R3 | docs/research/R3-business-case.md L50, L55, L58, L81–85, L111–114, L147, L201–210 | Repository working copy; local read; 48,737 B | Verified the cited recipient words and affected FAQ/API, reversal, runner and demand carry-throughs. |
| PRD-000 | docs/design/PRD-000-platform.md L12–14 and audience/Background bullets | Repository working copy; local read; 42,252 B | Source of quoted handoff strings; no PRD runner overclaim in the cited background lines. |
| HLD-000 | docs/design/HLD-000-platform-overview.md L8, L15 and L453–455 | Repository working copy; local read; 81,506 B | Verified the approved v2 input, the GitHub clause and the §3.3 runner precedent; not the HLD §2 reuse option. |
| PLAN-000 | docs/plans/PLAN-000-platform-alpha.md, Inputs and AI-2 | Repository working copy; local read; 87,373 B | Input status and existing comparator stay; the handoff is a spike, not validation. |
| R1 v5 | R1 text immediately before this revision | Lead-supplied snapshot; byte compare; 159,698 B | Baseline for changed-line, old-log and retained excerpt comparisons. SHA-1 `96f8f99948d7d97c65b2d29f15226a1972848722`. |
| R1 v6 | docs/research/R1-market-landscape.md | Repository working copy; byte compare; 180,547 B | Matches the supplied v6 snapshot byte for byte; cited line numbers refer to this copy. SHA-1 `0535249e2b8f1823a4a4f38c7fcb28049a5fde15`. |
| Prior review | docs/research/R1-market-landscape.review.md L1263–1601 | Repository working copy; local read; 258,144 B | Used the v5 dispositions, rulings and historical dated observations; did not rerun the whole-market page census. SHA-1 `d438c8ecb27c5aadbe4f63dc00ef673c3c9cafba`. |
| Author report | Author’s v6 report, as received and preserved by the lead | Lead-supplied report copy; local read; 22,917 B | Attribution for the author’s own checks and reasons, not a substitute for a blocking-source fetch. |
| Quotation aid | Lead’s v6 whole-file quotation output | Lead-supplied aid; local read; 43,551 B | Reports 292 quotations on 199 lines, 18 for reading; classification and changed-line rulings addressed in B4. |
| Structure aid | Lead’s v6 structure output and explanatory notes | Lead-supplied output and notes; local read; 3,290 B and 1,058 B | Two apparent failures were adjacent diff groups; the third matched a public signup URL as a possible path. None was accepted as a finding. |

### Learnings / mistakes

- Reviewer: I initially carried the local support date into the split without also retaining the wind-down; checking the first-edition brief against the archived announcement caught the omission. Verify both what a replacement adds and what it removes (rules 1 and 3).
- Author: The VISION rationale had the Actions-based condition but the proposed edit dropped it. Check the exact recipient sentence, not just its explanation, for the same source scope (rule 1).
- Lead check: Adjacent changes were counted by diff hunk rather than by line and a public URL matched a machine-path test. Inspect both bounds before classifying a checker failure as a document defect.
