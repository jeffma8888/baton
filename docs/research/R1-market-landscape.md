# R1 — Market landscape: conductor platforms

> Status: DRAFT v5 (revises DRAFT v4 for the findings of the 2026-11-29 confirmation round, verdict REVISE; APPROVED v2 stays the approved version until v5 is confirmed by that reviewer; see R1-market-landscape.review.md). Author: Opus · R1 market landscape. Date: 2026-11-29 (facts as of 2026-11-23 unless stamped otherwise).
> Research question: the market landscape for conductor platforms (orchestration surfaces for running many coding agents in parallel in isolated workspaces with review and merge flow).

## Facts

### 1. Conductor (conductor.build, YC S24)

Facts as of 2026-11-23 unless stamped; later releases are under "Post-draft changes".

**Identity and funding**
- YC profile: "Run a team of coding agents on your Mac"; founded 2024 by two co-founders; 8 employees; San Francisco. [S1]
- YC launch: the founders ran Claude Code in three cloned directories. The v1 pitch was "start a new Claude in an isolated copy of your codebase" with review/PR/merge, and "It's free—we use your existing Claude Code login." [S1]
- 2025-07-17: Show HN "Conductor, a Mac app that lets you run a bunch of Claude Codes at once" (228 points, 115 comments). [S2]
- 2025-07-18: earliest changelog entry found (0.0.16, "Terminal Improvements"). [S106]
- 2026-03-30: $22M Series A (Spark, Matrix); claims 10x user growth since January 2026; ambition: "the platform for managing huge AI organizations, available everywhere from your phone to your VPC." [S4]
- 2026-04-02: acqui-hired the founder of "cmd" (AI in Xcode). [S5]
- Homepage (fetched 2026-11-23) claims "Trusted by 100k+ builders" and shows large-company logos. This is a vendor claim, not independently verified. [S6]
- As of 2026-11-29, Conductor's homepage title reads "Conductor - Run a team of coding agents in the cloud" [S6].
- As of 2026-11-29, its YC profile still reads "Run a team of coding agents on your Mac" [S1].

**Product (as of 2026-11-23)**
- Docs: "Conductor lets you run Claude Code, Codex, Cursor, and OpenCode in parallel. Each task gets its own workspace, branch, files, terminal, diff, and review path". [S7]
- Isolation model (local): one git worktree + branch per workspace on the user's Mac; "Agents run directly on your system without sandboxing." [S8][S9]
- Workflow doctrine: "The workspace is the unit of delegation. The branch and pull request are the unit of integration." It includes inline diff comments sent back to the agent, an agent "Review" action, a Checks tab (CI, deployments, comments), and PR, merge and archive. [S9]
- Agent support timeline: Claude Code at launch [S1]; Codex added 2025-10-31 (0.18.0) [S10]; Cursor Composer added 2026-06-08 (0.63.0) [S11]; OpenCode added 2026-06-23 (0.69.0) [S12].
- Uses the Claude Agent SDK to drive Claude Code; was exposed to an Anthropic third-party-subscription policy change (announced 2026-05-13, delayed indefinitely 2026-06-15). [S13]
- Bring-your-own subscriptions and API keys; cloud-hosted model platforms and custom providers supported (0.13.6, 2025-09-30: "Bedrock, Vertex, or any Anthropic compatible URL"). [S6][S107]
- Configuration (as of 2026-11-23 docs): per-repo setup/run/archive scripts in `.conductor/settings.toml` (formerly `conductor.json`); per-repo injected system prompts. [S11][S8]
- Superseded: since 0.95.0 (2026-11-16), "Conductor now stores settings in the app instead of .conductor/settings.toml files"; existing settings are imported automatically. [S103]
- Integrations: GitHub (incl. GitHub Enterprise login, 0.22.4, 2025-11-18 [S108]), Linear, GitHub Issues, Graphite stacks, Vercel deployments. [S3]
- 2026-07-23 (0.77.0): multiplayer cloud alpha + Conductor API alpha for Pro users. [S14]
- 2026-07-30 (0.78.0): "Introducing Conductor Cloud": isolated microVMs that keep working when the laptop closes; public API; users built "mobile apps, UI clients, and internal tools, like Slackbots" on it. [S15]
- 2026-09-09 (0.85.0): Routines (agents on a schedule or via GitHub Action; cloud only), private workspaces. [S16]
- 2026-10 (0.90.0/0.92.0): iOS app, then remote control of local Mac workspaces. [S3]
- 2026-11-16 (0.95.0): agents can create/manage other workspaces and chats (agent-as-orchestrator). [S103]
- 2026-11-18/20 (0.96/0.98): cost and token Usage page. [S3]

**Cloud sandboxes**
- Each cloud workspace = isolated microVM; 8 vCPU, 16 GB RAM, 32 GB ephemeral NVMe; runs on Vercel Sandbox; "built in close collaboration with Vercel." [S17][S18]
- Org-level "Cloud Computer" (shared repos, env vars, secrets, install script, versioned builds) — new workspaces start from the active build; up to 50 GitHub repos; GitHub only ("GitLab, Bitbucket ... Not yet"). [S18][S17]
- Cloud stores chat transcripts on Conductor servers (local mode does not). [S17]
- "Can I use my own cloud machines instead of Conductor's? Not yet, but we are building a self-hosted cloud offering ... as part of an Enterprise plan." [S17][S19]

**API**
- REST under `https://api.conductor.build/v0`, OpenAPI spec, bearer API key, "in beta"; requires Pro. Endpoints: projects, workspaces (create/rename/status/archive/unarchive/sleep), sessions (messages, status, cancel, attachments), read-only `POST /v0/sql` over transcripts, routines with webhook URLs; plus an MCP server. Manages cloud workspaces only. [S20]

**Team features**
- Multiplayer: org-shared workspaces and chats, presence, follow, co-prompting, reassign, share links, shared org API keys, team prompts, per-member token heatmap. [S21][S16][S3]

**Pricing (archived 2026-09-29)**
- Free $0 (local workspaces, BYO keys); Pro $50/mo (Cloud + "a bunch of cloud workspace hours", multiplayer up to 5 Pro users, API, mobile); Teams $60/mo/user (admin portal, central billing; invite-only); Enterprise custom (DPA, SAML SSO, SCIM, SLA). Claims SOC 2 Type II. [S19]
- As of 2026-11-29, the Cloud FAQ answers "Do I have to pay an additional fee for cloud workspaces?" with "Not right now, but we plan to introduce usage-based pricing for cloud compute in the future." [S17]

**Meta, shutdown, reversal**
- 2026-11-04 (0.93.0 + announcement): "Conductor is joining Meta." Original timeline: Nov 4 no new sign-ups; Nov 13 Cloud read-only with refunds; Nov 20 Cloud shuts down and data deletion begins; local app fixes "until early 2027"; "We'll have something new for you to use early next year." [S22][S23]
- As of 2026-11-29, YC lists Conductor's status as "Acquired" [S1].
- As of 2026-11-29, Conductor's homepage still links "Conductor is joining Meta" [S6].
- 2026-11-12: co-founder on X: "Announcement: CONDUCTOR IS BACK. We've decided to continue development of Conductor! Reports of our death have been greatly exaggerated (by us). Regularly scheduled updates will resume next week!" [S25] Asked whether the acquisition had fallen through ("Did acquisition fall through?"), the co-founder replied: "nope, we're doing it here at Meta!!" [S26] The founder's X bio reads "Conducting @meta". [S25]
- 2026-11-13 (0.94.2): "Conductor isn't shutting down. It's back, and we're building again"; the Cloud shutdown banner was removed. [S27][S3]
- The live announcement page now carries "Plans have changed! We'll still be developing Conductor." and the timeline is gone. [S28]
- As of 2026-11-23: six further releases since 2026-11-16 (0.95.0–0.99.0), including cloud-org features; i.e. development resumed within days, as the 2026-11-12 post promised. [S3][S25]
- **Correction to the project's prior knowledge:** primary sources supersede the brief's "Cloud shut 2026-11-20 ... winds down early 2027": the shutdown was reversed on 2026-11-12/13. It is UNVERIFIED whether Cloud was ever read-only and whether sign-ups have reopened (the homepage links to sign-up again [S6]).

**Post-draft changes (as of 2026-11-25)**
- 2026-11-24 (0.100.0): an artifact can be published to anyone with the link, and comments on an artifact "go to the agent through the chat box". [S104]
- 2026-11-25 (0.101.0): multi-repo workspaces, to "work on several repositories at once from within one workspace"; local agents can add folders, clone repositories and create projects "after checking with you first". [S105]
- Settings moved into the app in 0.95.0 (2026-11-16), not in 0.101.0. [S103]

### 2. Where Conductor users are migrating, and what they miss

Sources are the HN threads on the announcement [S24] and the reversal [S29]. Numbers are comment ids (`https://news.ycombinator.com/item?id=<id>`); all statements are self-reported.

**Destinations named by users (not founders)**
- T3 Code: a team that bought Conductor Cloud the day before is "doing a refund + moving the org to t3.codes" (50370063); others report switching (50370254, 50371355, 50388360); "best one ... that isn't glued to a specific model provider" (50370357).
- Paseo: "Fully open-source ... I run an instance of Paseo in a Hetzner box" (50371439); switched "because of its full featured mobile app, local client server architecture, and open sourcedness. Conductor began to feel stale, pricey ... moving toward enterprise" (50376205).
- Orca: migrated "when I needed better multi-machine control, and remote control" (50369888); switched because Conductor "didn't support mobile app working with local instances and didn't have a good cli/mcp" (50372452); one user went back to Herdr over UI bugs (50371064).
- Herdr (50369863, 50371299, 50478312); Tern by Stencil (50369888, 50370438, 50370456); bb / getbb.app (50370903, 50370960); boxes.dev (50371148); Paradev, formerly Superset (50372547, 50372531).
- No tool at all: "plain Claude Code: one git worktree per session ... one coordinator session that assigns the work" (50373638); "I just use the official cli + desktop apps now. tmux + a bit of custom scripting" (50371914).
- Vendor desktops seen as substitutes: "Conductor is really no different from Claude Code Desktop now, aside from multiple harness and models" (50374171); "Doesn't Claude desktop do all of this and more?" (50371521).

**Founder-posted alternatives** (self-promotion, weak adoption evidence): Orca ("Conductor imports", "bring your own cloud"; 50372338), Paradev ("imports your Conductor worktrees"; 50371655), boxes.dev (50372313), Superconductor (50373171), hive.codes, podium.do, opencomputer.dev, aweb.ai, Juggler, Command Center, talyn.dev (50395930), and an observability vendor's "Studio" (50372045).
- Observers: "The number of comments ... saying 'founder of xyz here' ... is illustrative" (50377383); "clearly no moat in this" (50374681).

**Migration tooling shipped within a day**
- Paradev published "Migrate from Conductor": adopts Conductor worktrees in place, maps `conductor.json`/`.conductor/settings.toml` to `.paradev/config.json`, maps env vars, maps Cloud/iOS/API to its own equivalents. [S30]
- 2026-11-07 Show HN: "Conductor sold to Meta. Rebuilding the app (3 days, $170) (MIT)" [S31].
- As of 2026-11-29, the repository linked from the Show HN still returns HTTP 404, as on 2026-11-23 [S31].
- 2026-11-04: another team reports it "forked + reverse engineered the whole project" in an afternoon (50374304 [S24]).

**What users say they value or miss**
- Conductor Cloud specifically: "cloud webhooks + workspace/session API + isolated VMs ... Does anyone have suggestions for products that can match Conductor Cloud, not just Conductor Local?" (50370446).
- Worktree ergonomics: "took 90% of the friction out of working with and using worktrees" (50370861); "the correct way [isolated branches and PRs] becomes just as fast" (50372271).
- Polish: "beautiful clean UI, great UX" (50370579).
- After moving to T3 Code: misses easy worktree cleanup on archive and tabs per workspace; wants better code navigation (50477897).
- Requested or missing: open-sourcing the app (50369888, 50369909, 50374718); multi-machine / own hardware (50369888, 50371142, 50371299); multi-repo work (50377216; shipped in 0.101.0 on 2026-11-25 [S105]).
- Trust damage after the reversal: "already broke our trust once" (50477646); "Too late, why would anyone want to go back?" (50477299).

**Coverage gaps**
- Reddit returned HTTP 403 and public web search was down all session, so Reddit, X threads (beyond the founder posts) and blog posts were NOT collected. No public Conductor issue tracker was found (UNVERIFIED).

### 3. Alternatives (baseline 2026-11-23; later facts carry their own dates)

Unless individually stamped, GitHub API star counts and other repository metadata are as of 2026-11-23; newer checks are individually stamped. GitHub stars are a popularity signal, not usage.

**3a. Agent-vendor-native**
- Claude Code runs sessions in isolated git worktrees (`--worktree`) [S32] and has experimental "agent teams" [S33].
- Claude Code cloud sessions run on vendor VMs [S34] or on customer runners via "self-hosted environments" [S35].
- As of 2026-11-25, cloud cloning and PR creation require GitHub; GitLab/Bitbucket repos go only as a local bundle that cannot push back [S34].
- Claude Desktop: parallel sessions, diff review, PR/CI status, local/cloud/SSH targets; a session can message or archive other sessions [S36].
- As of 2026-11-29, Claude Ship is for organizations on Team and Enterprise plans [S37].
- As of 2026-11-29, Claude Ship's Code Review is generally available [S37].
- As of 2026-11-29, Claude Ship's PR Steward is in public beta [S37].
- As of 2026-11-29, Claude Ship's approval-policy check, "Claude Approvals", is in public beta [S37].
- As of 2026-11-29, Claude Code's docs describe scheduled tasks, including cloud scheduled tasks configured at claude.ai/code/routines [S38].
- As of 2026-11-29, the Claude Code repository's licence file says "All rights reserved", not an open-source licence [S39].
- Codex Cloud gives each task its own cloud workspace, works with GitHub or GitLab, and has published environments and network/secret controls [S40][S41].
- Codex app uses worktrees; mobile controls a connected computer [S42]; enterprise managed config [S43]; part of ChatGPT plans [S44]; CLI Apache-2.0 [S45].
- Cursor Cloud Agents: isolated VMs, "unlimited" parallel agents, multi-repo, four code hosts; started from Slack, Linear, API or iOS [S46].
- Cursor Self-Hosted Machines: the customer's worker runs the tools while Cursor runs the agent loop. Partner hosts include E2B, Daytona, Modal, Vercel and Coder (eleven partner guides as of 2026-11-25) [S47][S48].
- 2026-08-14: Cursor's blog states "Cursor has officially been acquired by SpaceX" [S109].
- 2026-08-28: OpenAI notified SpaceX that it intends "to wind down our contract providing OpenAI models to Cursor, with a proposed shutoff date of November 12, 2026" [S110].
- 2026-08-28: OpenAI stated that its "custom agreement with Cursor gives us a limited time window to cancel it after a change of control" [S110].
- 2026-08-28: OpenAI stated as its reason that it "cannot be confident that SpaceX will use our technology within our terms of service" [S110].
- 2026-11-12: OpenAI updated the page to say it had "temporarily extended" Cursor's access to its models beyond November 12 [S110].
- As of 2026-11-29, the extension remained the latest update on that page [S110].
- As of 2026-11-29, Cursor's homepage offers models from "OpenAI, Anthropic, Gemini, SpaceXAI, and Cursor" [S111].
- As of 2026-11-29, Cursor's pricing page is one plan table covering Cursor, Grok and X features [S48].
- As of 2026-11-29, Cursor quotes Teams at "$30+/user/month" [S48].
- As of 2026-11-29, Cursor lists Enterprise as "Custom" [S48].
- As of 2026-11-29, Gemini CLI documents subagents [S49].
- As of 2026-11-29, Gemini CLI's worktrees are experimental [S50].
- As of 2026-11-29, Gemini CLI is Apache-2.0 licensed [S51].
- As of 2026-11-29, Jules's docs describe it as "an experimental coding agent" that "works autonomously" [S52].
- As of 2026-11-29, Jules runs in a virtual machine [S52].
- Google Antigravity App (as of 2026-11-29): "Your command center to manage multiple local agents in parallel" [S113].
- As of 2026-11-29, Antigravity's CLI can "manage background subagents" [S113].
- As of 2026-11-29, Antigravity offers an IDE "with the agent manager" [S113].
- As of 2026-11-29, Antigravity offers an SDK for prototyping custom agents with "Simple Python scripts" [S113].
- Antigravity's docs say background tasks go to concurrent subagents "working across isolated Git worktrees" (as of 2026-11-29) [S114].
- Antigravity's homepage says "Available at no charge" (as of 2026-11-29) [S113].
- For eligible Gemini Enterprise customers, Antigravity's pricing page lists "Standard/Plus plans starting at $30 USD per seat per month" (as of 2026-11-29) [S115].
- The same page lists "Centralized administrative controls with eligible subscription plans" (as of 2026-11-29) [S115].
- As of 2026-11-29, an open-source licence for Antigravity is not documented on the pages fetched [S113][S114][S115], so it is UNVERIFIED.
- As of 2026-11-29, a self-hosted Antigravity control plane is not documented on the pages fetched [S113][S114][S115], so it is UNVERIFIED.
- As of 2026-11-29, Meta's developer docs describe Muse Code as "Meta's coding agent for the terminal and CI, built for Muse Spark" [S117].
- The same page says "Workflows coordinate parallel and staged agent work when the installed build includes the workflow engine and the rollout is enabled" (as of 2026-11-29) [S117].
- As of 2026-11-29, T3 Code's README lists Muse Code among the agents it works with [S61].
- As of 2026-11-29, Superconductor's pricing page lets users connect a "Muse Code plan" [S81].
- GitHub Agent HQ was announced 2025-10-28 as "mission control" inside Copilot for agents from Anthropic, OpenAI, Google, Cognition and xAI [S53].
- As of 2026-11-25, Claude and Codex are third-party coding agents "in public preview" on Copilot plans, enabled via account settings, org policies or enterprise "AI controls" [S102].
- GitHub scans code these agents generate (e.g. CodeQL), shows their app actions in the audit log, and bills Actions minutes and AI credits [S102].
- The coding agent runs in a GitHub cloud sandbox, on GitHub Actions (self-hosted runners supported) or in a "Remote" custom environment [S54].
- Devin (as of 2026-11-25): Teams $80/mo for up to 100 users, multiplayer sessions, SAML/OIDC SSO; Enterprise adds SCIM, RBAC and a "Dedicated deployment option" [S55].
- Devin's Customer Dedicated Deployment is hosted by Cognition in a single-tenant VPC that connects to the customer's VPC via AWS PrivateLink or IPSec; the "brain" always stays in Cognition's cloud and Cognition manages the Devbox infrastructure [S56].
- As of 2026-11-29, Factory's Free plan lists "Bring your own inference" [S57].
- As of 2026-11-29, Factory's Teams plan lists "Up to 10 seats with centralized billing" [S57].
- As of 2026-11-29, Factory's Business plan lists "Audit logging and activity trails" [S57].
- Factory advertises "On-premise deployment options" among Enterprise features (as of 2026-11-29) [S57].
- As of 2026-11-29, Factory documents "local machine access" and "Factory-managed cloud computers" for its Factory App [S58].
- As of 2026-11-29, Factory's docs offer Workstreams to "hand a large project to a team of agents" [S58].
- Open harnesses that the independent tools wrap: OpenCode (MIT, 228,834★) [S59] and OpenHands (MIT, 94,180★) [S60].

**3b. Independent tools (fields in table 3e)**
- T3 Code: "open-source control plane for coding agents"; "Fork the whole thing"; claims 500,000 developers [S61][S62].
- As of 2026-11-29, Orca documents bots that start work from Slack, Linear or GitHub [S64].
- As of 2026-11-29, Orca offers companion apps for iOS and Android [S64].
- As of 2026-11-29, Orca's plugin registry lists "VM recipes" for individual workspaces, including a cloud machine, a cloud microVM and a local Multipass VM [S65].
- As of 2026-11-29, Orca's enterprise page says "Run the desktop app, an always-on Orca server, or both inside your own network" [S119].
- As of 2026-11-29, the same page says "Every agent change lands in a worktree and a pull request, so it is reviewed the same way as human code" [S119].
- As of 2026-11-29, the same page says "Git history, pull requests, and workspace activity record who ran what, where, and when" [S119].
- Paseo: desktop, mobile and remote-machine daemon; "Teams and triggers" via Paseo Hub; MCP, CLI and TS SDK; 624 community plugins (as of 2026-11-23). The LICENSE file is Apache-2.0, though the API reports NOASSERTION [S66][S67].
- As of 2026-11-29, Paseo's Hub page says "Run it yourself under Apache 2.0 or use the hosted service" [S67].
- As of 2026-11-29, the same page says "Every run executes on your own machines" [S67].
- As of 2026-11-29, Hub runs Claude Code, Codex, OpenCode, Pi and custom providers that it discovers on each connected Paseo daemon [S67].
- As of 2026-11-29, Paseo's Hub docs say "external events, schedules, and webhooks can start agents on those machines" [S67].
- As of 2026-11-29, Hub triggers can be set up in the browser or committed as YAML files to the repository and deployed from the CLI [S67].
- As of 2026-11-29, Hub event triggers "support sender allowlists and resource filters" [S67].
- As of 2026-11-29, Hub "mints scoped GitHub tokens", and GitHub permissions can be set for each step of a trigger [S67].
- As of 2026-11-29, Hub owners, admins and members "share daemons, triggers, run history, and routing outcomes" [S67].
- As of 2026-11-29, Paseo's docs say Hub "records every accepted event, whether or not it started a run" [S67].
- As of 2026-11-29, the Hub public API "lets scripts and CI pipelines manage triggers, webhook secrets, manual runs, and daemon enrollment for one organization" [S67].
- As of 2026-11-29, Paseo's docs say "Hub records key attribution on trigger installations, webhook rotations, manual dispatches, and daemon enrollment tokens" [S67].
- As of 2026-11-29, Paseo's TypeScript SDK, `@getpaseo/client`, "drives a Paseo daemon from your own program" [S67].
- As of 2026-11-29, the SDK docs list "hold a session open and send follow-up prompts" among its uses [S67].
- As of 2026-11-29, the npm registry record for `@getpaseo/hub` shows version 0.5.0 first published on 2026-08-20, the Apache-2.0 licence, and 0.12.0 as the latest version, published on 2026-11-26 [S118].
- As of 2026-11-29, Hub pricing: self-hosted free under Apache 2.0; hosted Free $0 a month with 50 agent runs and 1 seat; Pro $15 per seat a month with unlimited agent runs [S67].
- Herdr: reaches your own machines over SSH or Tailscale; no account needed; 576 "mods" [S68][S69].
- Paradev (formerly Superset): a worktree per task; CLI, TS SDK, MCP; paid cloud workspaces [S70][S71].
- Emdash (YC): "Run ... on your own infrastructure or Emdash cloud"; ACP agents; SSO/roles, spend limits, shared secrets/MCP. The OSS "Emdash Classic" is in maintenance only [S72][S73].
- 2026-04-10: Vibe Kanban's company announced that it was shutting down because the "vast majority are free users and we couldn't find a business model" [S75].
- 2026-04-10: the company said Vibe Kanban would continue as an open-source, community-maintained project [S75].
- As of 2026-11-29, the Docker Compose guide says Vibe Kanban no longer uses the hosted cloud [S116].
- As of 2026-11-29, the Vibe Kanban README carries the heading "Vibe Kanban is sunsetting." above its Overview [S74].
- As of 2026-11-29, the repo's Docker Compose guide says a self-hosted server gives Vibe Kanban "its team features: organisations, projects, issues" [S116].
- As of 2026-11-29, the guide says "a server you run is the only way to use these features" [S116].
- Terragon (cloud, one container per agent) shut down; an "open-source snapshot" was published 2026-01-16 [S76].
- Crystal is "now Nimbalyst" (last push 2026-02-26) [S77]. Claude Squad is tmux plus a worktree per task [S78].
- Long tail: Termic ("Open-source Conductor.build alternative"), bb, Sculptor, Juggler, ouijit, Silo, malini (11–5,936★) [S79].
- boxes.dev (YC): "Full computers, not worktrees". Each agent gets a cloud Linux devbox; work starts from Slack, Linear, a schedule or the API; "Sleeping devboxes are free" [S80].
- boxes.dev pricing (as of 2026-11-25): Trial $0 (20 box-hours), Starter $19, Pro $99, Max $249 per user/month, extra use $0.40/box-hour; Teams is custom, with SSO, SCIM, RBAC, audit logs, spend controls and "Dedicated resources & deployment" [S80].
- boxes.dev (as of 2026-11-29): a block headed "Roll it out responsibly." lists "BYO cloud / VPC" among eight controls, with no plan tier or deployment mechanism stated [S80].
- Superconductor: per-second credits (100 credits per hour for 1 vCPU/2 GB; overage $25 per 10,000 credits); "never charged per seat"; bring your own plans or keys [S81].

**3c. Self-hosted platforms and building blocks**
- As of 2026-11-29, Coder Agents is a self-hosted chat and API for Coder's native coding agent [S82][S83].
- As of 2026-11-29, Coder's migration guide says "Coder Tasks was deprecated in Coder v2.34 and has been removed, including the Tasks API" [S83].
- As of 2026-11-29, Coder Community is the free AGPL-3.0 edition [S84][S85].
- As of 2026-11-29, Coder Premium is priced per user [S84].
- As of 2026-11-29, AI Governance is included in Coder Premium [S82][S84].
- Coder's pricing page names Claude Code, Codex and Cursor as agents it runs, and lists "Customizable branding" in Premium but not Community (as of 2026-11-25) [S84].
- As of 2026-11-29, Coder's pricing FAQ says "AI Premium includes all Premium features and removes the concurrent-agent cap, letting you run unlimited Coder Agents instead of the 5 agent limit on Community and Premium" [S84].
- Coder Agents runs its own agent loop in the self-hosted control plane; it "is not a wrapper around third-party agent tools like Claude Code or Codex" (as of 2026-11-29) [S83].
- Coder Agent Relay "connects a supported cloud-hosted AI agent provider's hosted sessions to self-hosted Coder workspaces" (as of 2026-11-29) [S82].
- With Agent Relay, "The provider's orchestration and AI inference stay cloud-hosted" (as of 2026-11-29) [S82].
- An Agent Relay workspace worker executes the agent's tool calls (as of 2026-11-29) [S82].
- Agent Relay's supported providers are Cursor Cloud Agents and Claude Code (as of 2026-11-29) [S82].
- Agent Relay is in beta (as of 2026-11-29) [S112].
- Agent Relay requires a Coder Premium licence (as of 2026-11-29) [S112].
- To use Claude Code with Agent Relay, customers also need Anthropic Team or Enterprise (as of 2026-11-29) [S112].
- To use Cursor with Agent Relay, customers also need Cursor Enterprise (as of 2026-11-29) [S112].
- Ona: "Enterprise software factory" of governed background agents (Ona, Codex and others) [S86].
- Building blocks: container-use (container + branch per agent) [S87]; agentapi (archived) [S88]; open-swe [S89]; Vercel coding-agent-template [S90]; E2B [S91]; Daytona (repo archived) [S92].

**3d. Workflow engines that market "agent orchestration"**
- Netflix/conductor was archived in Dec 2023 [S93]. conductor-oss/conductor calls itself an "event driven agentic workflow engine" (Apache-2.0, 32,495★) [S94].
- Orkes: "Agentic Workflow Platform" with durable, deterministic execution, RBAC and audit [S95]. Temporal: "orchestrator for AI applications" built on Durable Execution (MIT) [S96][S97].
- HN commenters confused Conductor with Netflix Conductor/Orkes (50371514, 50375033) [S24].

**3e. Comparison table**

| Product | Isolation model | Agents | Team features | Self-host | Licence | Pricing | Maturity |
|---|---|---|---|---|---|---|---|
| Conductor [S8][S17][S19] | Local worktree, no sandbox; cloud microVM | Claude Code, Codex, Cursor, OpenCode | Multiplayer, org cloud computer, API | No ("being built" for Enterprise) | Proprietary | $0 / $50 / $60 per user / Enterprise | Series A; shutdown reversed |
| Claude Code + Desktop [S32]–[S37] | Worktree; vendor VM; self-hosted runner | Claude only | Code Review, approvals policy, agent teams (exp.) | Execution only | Proprietary | Claude plans (tiers UNVERIFIED) | GA |
| Codex [S40]–[S45] | Worktree (app); per-task cloud workspace | Codex only | Enterprise managed config | CLI only | CLI Apache-2.0 | ChatGPT plans | GA |
| Cursor Cloud Agents [S46]–[S48][S109][S110] | Cloud VM; self-hosted worker | Cursor agent, multi-model | Team/Enterprise | Worker only; loop stays in vendor cloud | Proprietary | Teams $30+/user/month; Enterprise custom (as of 2026-11-29) | Shipping; Cursor announced its acquisition by SpaceX on 2026-08-14; OpenAI publicly reported a temporary model-access extension past 2026-11-12 (as of 2026-11-29) |
| Google Antigravity [S113]–[S115] (as of 2026-11-29) | Git worktrees for background subagents | Antigravity agent; Gemini and Claude models | Admin controls on eligible Gemini Enterprise plans | UNVERIFIED (the App manages "local agents") | UNVERIFIED | "Available at no charge"; Gemini Enterprise Standard/Plus from $30 per seat per month; API consumption-based | Shipping: public download and Google Cloud access on eligible plans; the pricing page badges its For Individuals plan "Generally Available"; GA status of the other plans UNVERIFIED (as of 2026-11-29) |
| GitHub Agent HQ [S53][S54][S102] | Cloud sandbox; Actions runner (incl. self-hosted); Remote custom env | Copilot + Claude, Codex (public preview); Google, Cognition, xAI announced | Org/enterprise AI-controls policies, audit log, code scanning | Execution only (runner/remote); control plane is GitHub | Proprietary | Copilot plans; Actions minutes + AI credits | Shipping; third-party agents in public preview (as of 2026-11-25) |
| Devin [S55][S56] | Vendor VM; vendor-hosted single-tenant dedicated deployment | Devin | ≤100 users, multiplayer, SSO; SCIM/RBAC | No | Proprietary | Teams $80/mo | GA |
| Factory [S57][S58] | Local or vendor cloud computer | Droids, BYO inference | ≤10 seats Team; audit, sub-orgs | Claimed: "On-premise deployment options" (Enterprise, pricing page, as of 2026-11-29) | Proprietary | Tiered | GA |
| T3 Code [S61] | Local worktrees (user report 50477897 [S29]) | Claude Code, Codex, Cursor, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx and any ACP agent (README, as of 2026-11-29) | None found | Yes | MIT | Free, BYO subscription | 83,890★ (GitHub API, 2026-11-29), since 2026-02 |
| Orca [S63]–[S65] | Worktree per agent; optional VM recipes per workspace (as of 2026-11-29) | 10+ agent CLIs | Slack/Linear/GitHub bots, mobile | Yes | MIT | UNVERIFIED | 135k★, since 2026-03, YC |
| Paseo [S66][S67][S118] | Daemon on own machines | Claude Code, Codex, Copilot, OpenCode, Pi, Antigravity, Muse Code (README, as of 2026-11-29) | Paseo Hub teams + triggers | Yes: daemon and Hub (as of 2026-11-29) | Apache-2.0 | Hub: self-hosted free; hosted Free $0 or Pro $15/seat/month (as of 2026-11-29) | 25k★, since 2025-10 |
| Herdr [S68][S69] | Own machines via SSH/Tailscale | Agent CLIs | None found | Yes | Apache-2.0 | Free | 53k★, since 2026-03 |
| Paradev [S70][S71] | Worktree per task; cloud workspace | Multiple CLIs | Team cloud 150 h/seat; Enterprise SAML/SCIM/audit/SOC 2 | Local yes (code runs "On your machine"); no self-hosted cloud documented (as of 2026-11-29) | MIT | $0 / $20 / $60 / $200 per user / Enterprise | 17k★, since 2025-10 |
| Emdash [S72][S73] | Local; own infra or vendor cloud | ACP agents | SSO, roles, spend limits, shared secrets | Claimed | Apache-2.0 (Classic) | UNVERIFIED | 6k★, YC |
| Vibe Kanban [S74][S75][S116] | Local worktrees | Multiple | Hosted team features removed; organisations, projects and issues via a self-hosted server (as of 2026-11-29) | Yes: local app, plus a documented self-hosted team server (as of 2026-11-29) | Apache-2.0 | Free | Company shut down; README says "sunsetting" (as of 2026-11-29) |
| Claude Squad [S78] | tmux + worktree | Claude Code, Codex, OpenCode, Amp | None | Yes | AGPL-3.0 | Free | 9k★ |
| Terragon [S76] | Cloud container per agent | Claude Code, Codex, Amp, Gemini | n/a | Snapshot only | Apache-2.0 | n/a | Shut down 2026-01 |
| boxes.dev [S80] | Cloud Linux VM per agent | Claude Code, Codex | Slack/Linear/API/schedule triggers; Teams: SSO, SCIM, RBAC, audit, spend controls | Claimed, as of 2026-11-29: "BYO cloud / VPC" (rollout list) and "Dedicated resources & deployment" (Teams card); tier and scope (execution only or whole product) UNVERIFIED | Proprietary | $0 / $19 / $99 / $249 per user / Teams custom | YC |
| Superconductor [S81] | Metered cloud computer | Claude, ChatGPT, Grok and Muse Code plans; 8 listed API-key providers (as of 2026-11-29) | 4 / 40 / unlimited members included | No | Proprietary | Credits, no per-seat fee | UNVERIFIED |
| Coder [S82]–[S85] | Self-hosted workspace | Native Coder Agents; Claude Code, Codex, Cursor and other CLIs in workspaces; Claude Code and Cursor Cloud Agents also via Agent Relay (Premium, beta) [S112] (as of 2026-11-29) | AI governance, customizable branding (Premium) | Yes | AGPL-3.0 Community | Community free / Premium per user / AI Premium custom (as of 2026-11-29) | 17k★ |
| Ona [S86] | Governed background agents | Ona, Codex, others | Enterprise governance | UNVERIFIED | Proprietary | UNVERIFIED | UNVERIFIED |
| Orkes / Temporal [S95][S96] | n/a (workflow tasks) | Any via code | RBAC, audit | Yes | Apache / MIT | Cloud + OSS | Mature; different category |

### 4. Who is building their own conductor

**Agent-vendor surfaces (see 3a)**
- Vendor-native surfaces profiled in §3a (as of 2026-11-29): Anthropic [S35][S36], OpenAI [S40][S42], Cursor [S46][S47], Google [S50][S52][S113], Cognition [S55], Factory [S58].
- Meta's Muse Code docs say its Workflows coordinate parallel and staged agent work when the installed build includes the workflow engine and the rollout is enabled (as of 2026-11-29) [S117].
- GitHub's Agent HQ is the one cross-vendor native surface: it hosts Claude and Codex in public preview (as of 2026-11-25) under GitHub organization and enterprise governance [S53][S102].
- The Conductor team joined Meta and says it is building Conductor "here at Meta" [S22][S26].

**Dev-tool and platform companies**
- Coder documents self-hosted Coder Agents, including its own agent loop (as of 2026-11-29) [S82][S83].
- AI Governance comes with paid Coder Premium (as of 2026-11-29) [S82][S84].
- Ona sells governed background agents to enterprises. Its "Background Agents Summit" lists talks from Stripe, Uber, Harvey, Cloudflare and Genentech [S86].
- Linear makes agents workspace users, and third-party agents can be distributed to other Linear orgs [S101].

**Companies that built in-house**
- 2026-02-09: Stripe describes its "Minions" as homegrown unattended one-shot coding agents [S98].
- 2026-02-09: Stripe says a typical Minion run starts in Slack and ends in a PR [S98].
- 2026-02-09: Stripe cites its large Ruby/Sorbet codebase and homegrown libraries as reasons for building in-house [S98].
- Stripe reports that "Over a thousand pull requests merged each week at Stripe are completely minion-produced" (post dated 2026-02-09; as of 2026-11-29) [S98].
- Ramp: "Why We Built Our Own Background Agent" (Inspect). Now offered to outside teams via early access (page meta description only; body not retrieved) [S99].
- 2025-11-06: Spotify describes "Honk", its background coding agent integrated with Fleet Management [S100].
- Spotify reports that its agents "have generated more than 1,500 pull requests that teams across Spotify have merged into our production codebase" (post dated 2025-11-06; as of 2026-11-29) [S100].
- HN founder claims (weak evidence): talyn.dev "used internally at posthog" (50395930); a large observability vendor's internal "Studio" (50372045) [S24].
- Conductor's API was used to build "mobile apps, UI clients, and internal tools, like Slackbots" [S15].

**Vertical startups exposing orchestration to their own customers (B2B2B)**
- No primary evidence found of an agent-product or vertical startup embedding a third-party conductor for its own end users.
- Closest signals are building blocks, not purchases: Vercel's coding-agent template [S90], open-swe [S89], Linear's agent platform [S101], sandbox partners that host Cursor workers [S47], and Coder's Premium "Customizable branding" [S84].
- Supply side, not buyer evidence (as of 2026-11-29): T3 Code's site says "Ship your own build. Self-host it or distribute it as your own." [S62]
- The same page labels T3 Code "MIT licensed" (as of 2026-11-29) [S62].
- Supply side (as of 2026-11-29): Paseo's site says "Use MCP, the CLI, or the TypeScript SDK to automate Paseo" [S67].
- Supply side (as of 2026-11-29): "The Conductor API lets you manage cloud workspaces programmatically" [S20].
- Supply side (as of 2026-11-29): Conductor's API docs list a "Conductor MCP server" [S20].

### 5. Customer segments (the three VISION.md audiences)

Numbering follows VISION.md v0.1 and R3 v4 (1 = platform/DevEx, 2 = engineering teams, 3 = B2B2B); v1 of this doc used the reverse order.

**Audience 1: platform/DevEx teams at larger companies**
- For: Stripe, Ramp and Spotify built their own [S98][S99][S100]. Vendors are adding customer-side execution (Claude self-hosted environments [S35], Cursor Self-Hosted Machines [S47]); Factory advertises "On-premise deployment options" among Enterprise features (as of 2026-11-29) [S57]. Conductor had planned a self-hosted cloud for Enterprise [S17]. Coder and Ona already sell governed agent platforms [S84][S86].
- Against: the in-house builders cite codebase-specific needs [S98]; incumbents (Coder, Ona, GitHub Agent HQ) already sell to this buyer [S84][S86][S53]. Agent HQ is the strongest of these: cross-vendor, governed through enterprise AI controls, and able to execute on self-hosted runners (as of 2026-11-25) [S54][S102]. Vendor self-hosted modes keep the agent loop in the vendor cloud [S47], so a neutral control plane may need vendor cooperation.
- Onboard-and-customize would mean: deploy into the customer's VPC or Kubernetes; plug into GitHub Enterprise/GitLab, CI, IdP and secrets; policy-as-code gates and audit export; several vendors' agents side by side; fleet-wide batch changes (the Spotify Fleet Management pattern [S100]).

**Audience 2: engineering teams of 10–500**
- For: team plans existed or exist at $50–80 (Conductor Teams $60/user [S19], Paradev Team $60/user [S71], Devin Teams $80/mo [S55]). One team had bought Conductor Cloud for an org (50370063) [S24]. The most-cited loss was team or cloud features: Cloud, API, multi-machine (50370446, 50369888) [S24].
- Against: strong free OSS options (T3 Code, Orca, Herdr, Paseo, 25k–135k★); vendor desktops seen as substitutes (50374171) [S24]; Vibe Kanban's owner "couldn't find a business model" [S75]; Terragon shut down [S76]; "clearly no moat" (50374681) [S24]; and the "stranded Conductor users" wedge closed when Conductor reversed course [S27].
- Onboard-and-customize would mean: import existing worktrees and Conductor settings, as Paradev did [S30]. Paradev's mapping targets the legacy `.conductor/settings.toml`/`conductor.json` files, which Conductor replaced with app-stored settings in 0.95.0 [S103]. Also: shared setup scripts, env and secrets; team prompts; SSO; review gates; first parallel PR within the hour VISION promises.

**Audience 3: startups building agent products (B2B2B)**
- For: a user asked for a product matching "cloud webhooks + workspace/session API + isolated VMs" (50370446) [S24]; Conductor API users built UI clients [S15]; sandbox infrastructure is a market of its own (E2B, Daytona, Modal, Vercel host Cursor workers) [S47].
- Against: no buyer found; sandbox vendors (E2B, Vercel Sandbox) and agent SDKs already serve builders [S91][S90]; Daytona's main repo is archived [S92] (meaning UNVERIFIED).
- R3 v4 splits this audience into 3a/3b; the embedder sub-segment (3b) is evidenced indirectly by [S47][S101][S84] and remains LOW.
- Onboard-and-customize would mean: a headless API/SDK first; a tenant per end customer with isolated secrets and quotas; white-label UI; per-tenant metering; pluggable sandbox providers.

## Analysis

- **The basic local conductor workflow is commoditised.** Confidence HIGH, because multiple open-source substitutes document running several vendors' agents with a worktree or branch for each task: T3 Code (MIT), Paseo (Apache-2.0), Paradev (MIT), Vibe Kanban (Apache-2.0) and Claude Squad (AGPL-3.0) [S61][S66][S70][S74][S78]. §2 also lists a dozen founder-posted alternatives in the announcement thread [S24]; Vibe Kanban's company said it "couldn't find a business model" when it shut down [S75], and Terragon published a shutdown snapshot [S76].
- **Vendor surfaces overlap.** Confidence HIGH, because the vendors' own docs show the same core features: Claude, Codex and Cursor document parallel work in isolated workspaces [S36][S42][S46] and cloud execution [S34][S40][S46]; Claude, Codex and Factory document review surfaces [S36][S40][S58]; Devin documents concurrent sessions [S55]. One HN commenter called Conductor "no different from Claude Code Desktop" (50374171 [S24]). The ownership and model-access events (Conductor joining Meta, SpaceX acquiring Cursor, OpenAI's notice to Cursor) are dated in Facts (§1, §3a) and are not counted as evidence of overlap.
- **VISION's premise needs two corrections.** Confidence HIGH, because these are primary sources. (1) Conductor did not shut down; it reversed course 2026-11-12/13 [S25][S27]. (2) Not every vendor surface is vendor-locked: GitHub Agent HQ is cross-vendor [S53][S102], and Claude and Cursor offer customer-side execution [S35][S47].
- **"Companies have to build from scratch" is only partly true.** Confidence MED, because Coder, Ona and OSS tools exist [S84][S86][S63], yet Stripe, Ramp and Spotify still built their own [S98][S99][S100]. Off-the-shelf fit at scale looks poor (inference).
- **Coverage and remaining gaps** (as of 2026-11-29; each gap tested against every row of table 3e; MED, inferred from the features documented in §3):
  - open, self-hosted, cross-vendor dispatch is covered in part. Paseo Hub (Apache-2.0) starts several vendors' agents on customer-run daemons from events, schedules and webhooks and shares run history with a team [S66][S67]; Orca documents an open-source server that can run inside the customer's network [S119]. Coder Community self-hosts only Coder's native agent and its API [S83][S84], and Agent Relay, which brings Claude Code and Cursor sessions into Coder workspaces, is a Premium beta that leaves orchestration and inference with the provider [S82][S112]. The remaining gap is this dispatch combined with gaps 2 and 3 in one open edition. Closest: Paseo Hub. Not documented on the pages fetched for it: the gap 2 and gap 3 items below (MED);
  - declarative per-repo change gates and audit in an open, self-hosted edition. Overlap: Paseo Hub has repository-committed trigger YAML, sender allowlists, scoped GitHub tokens and run history; under "Keys and audit trails", its API docs describe key attribution for trigger installations, webhook rotations, manual dispatches and daemon enrollment tokens [S67]. Its GitHub-trigger docs give an example trigger that starts an agent when a draft pull request is marked ready for review, grants it "pull_requests: write" and tells it to "Review the pull request and submit your findings with gh." [S120]. Orca says every agent change lands in a worktree and a pull request, and that Git history, pull requests and workspace activity record who ran what [S119]. Orca surfaces GitHub checks and required reviews for GitHub-enforced auto-merge, documents coordinator-owned decision gates for tasks, and can export diff attribution metadata [S63]. Coder puts AI governance in Premium; its plan table does not list audit logging for Community [S84]. Not found on the Paseo Hub page, the 25 English Hub docs pages and 9 English SDK docs pages its sitemap lists, or the Hub OpenAPI document: a merge requirement tied to the PR example, a required candidate-change gate, or an exportable audit log. Not found on the 63 docs pages Orca's sitemap lists or on its home, bots, enterprise, changelog, download and plugin-index pages: Orca-native, declarative per-repo enforcement of a candidate-change gate, or an exportable system audit log; its 610 plugin pages were not searched, and the plugin index lists community plugins with audit-trail feeds and gate or approval panels that were not evaluated [S65]. Host-enforced checks, task gates and diff exports are partial overlap, not equivalents (as of 2026-11-29; MED) [S63][S67][S119][S120];
  - a headless API comparable to Conductor's in an open, self-hosted, cross-vendor product. [S20] documents endpoints for workspaces, session messages and read-only SQL search over transcripts, for Conductor's own cloud workspaces. Closest: Paseo, whose Hub API manages triggers, webhook secrets, manual runs and daemon enrollment, and whose TypeScript SDK drives one daemon's agents and sessions [S67]; Paradev, whose MIT app has a CLI, SDK and MCP server that create workspaces and start agents, with no self-hosted cloud documented [S70][S71]; Orca, whose JSON-capable CLI drives worktrees and supervised workers against a running Orca runtime, including a documented headless runtime [S63]; Coder Agents, whose REST API serves Coder's native agent [S82][S84]. Not documented on the pages fetched: Hub endpoints for workspaces, session messages or transcript search (Paseo), or a self-hosted server behind the SDK (Paradev) (MED).
- **Workflow engines are a different category.** Confidence HIGH, because Orkes and Temporal orchestrate durable task graphs [S95][S96]. They have no per-agent checkout, diff review or merge surface, so they are a possible substrate (matches the VISION non-goal).
- **"Conductor" is a contested name.** Confidence HIGH: Netflix/Orkes Conductor [S93][S94], Superconductor [S81] and HN confusion [S24].

## Recommendations

**Options: which audience baton should design for first**

- **O1: Audience 1 (platform/DevEx, self-host + SSO + audit + per-repo policy) first.**
  - Pros: the strongest build-own evidence [S98]–[S100]; vendors are adding customer-side execution [S35][S47]; Conductor itself planned this [S17]; it matches "self-host first".
  - Cons: [ADVISORY] Coder, Ona and GitHub Agent HQ incumbents, with Agent HQ the strongest (cross-vendor, enterprise AI controls, self-hosted runners) [S54][S102]; [ADVISORY] vendor loops stay vendor-hosted [S47]; [ADVISORY] long enterprise cycles.
- **O2a: Audience 2, positioned as the home for "Conductor refugees".**
  - Pros: a named migration moment; import tooling exists as precedent [S30].
  - Cons: [BLOCKING] the premise is false, because Conductor reversed its shutdown and is shipping again [S27][S3]; [ADVISORY] early movers report having already moved to T3 Code, Paseo, Orca [S24].
  - Residual pitch: users wary of Conductor's new owner (one comment's reasons for not returning include "still under the meta umbrella", 50477646 [S29]) stay reachable under O2b, which targets the same audience without the refugee premise, so eliminating O2a removes no viable option.
- **O2b: Audience 2, positioned on team governance (shared, auditable, policy-gated fleets).**
  - Pros: demonstrated willingness to pay about $50–80 per seat [S19][S71][S55]; OSS install as the funnel.
  - Cons: [ADVISORY] crowded with free tools and vendor bundles; [ADVISORY] documented monetisation failures [S75][S76].
- **O3: Audience 3 (B2B2B agent-product startups) first.**
  - Pros: API-first fits VISION; no conductor sold as an embeddable product was found, though MIT/Apache conductors can already be forked and redistributed and Conductor exposes an API and MCP server (supply-side signals in §4, as of 2026-11-29).
  - Cons: [ADVISORY] no demand evidence found (§4, §5); [ADVISORY] needs multi-tenant, white-label and metering work before any value; [ADVISORY] sandbox vendors are adjacent and could move up the stack.
- **O4: All three audiences at once.**
  - Pros: maximal market.
  - Cons: [ADVISORY] unfocused, and O3's multi-tenancy needs conflict with O1's single-org hardening for an early team.
- **O5: Do not build; adopt or contribute to an existing OSS conductor** (Orca, Paseo, Herdr, Coder Community).
  - Pros: zero build cost.
  - Cons: [ADVISORY] the closest, Paseo Hub (Apache-2.0), documents self-hosted dispatch to several vendors' agents with trigger YAML and run history [S67], but on the pages fetched neither it nor Orca documents a gate that blocks or approves the candidate change before merge or an exportable audit log, and Coder's plan table does not list audit logging for Community [S67][S119][S84] (absence of evidence, so ADVISORY not BLOCKING).

**Verdict (from BLOCKING items alone):** only O2a is eliminated. O1, O2b, O3, O4 and O5 carry no BLOCKING con and remain viable. The preference below rests on ADVISORY items only.

**Advisory preference (overrulable):** make O1's needs the design centre (self-hosted control plane, cross-vendor adapters, policy-as-config, audit). Ship it as a single-binary OSS install so that O2b teams are the adoption funnel. Treat O3 as a hypothesis to test with interviews before building multi-tenant or white-label features.

**Per-audience verdicts**
- Audience 1 platform/DevEx: **real** — MED, because there is strong build-own and vendor-investment evidence, but the builders built rather than bought.
- Audience 2 engineering teams: **real but contested** — MED, because people pay per seat, but free OSS and vendor bundles cap the price and the refugee wedge is gone.
- Audience 3 B2B2B startups: **not evidenced** — LOW, because no primary evidence of a buyer was found and search tooling was degraded, so absence is weak.

## Open questions

- Did Conductor Cloud actually go read-only, or delete any data, before the reversal? Have sign-ups and paid tiers reopened, and on what terms under Meta?
- What are real usage numbers (downloads, MAU) for T3 Code, Orca, Herdr and Paseo? Stars are not usage.
- Will Anthropic, OpenAI and Cursor let third-party control planes drive their self-hosted runners, and on what subscription or ToS terms? On the adjacent question of SDK use, Conductor reports that Anthropic's subscription changes for Claude Agent SDK use in third-party tools applied to it, and that on 2026-06-15 Anthropic delayed them indefinitely [S13].
- Separately, what access guarantees or fallback arrangements can adapters get for models? After Cursor's acquisition by SpaceX, OpenAI gave notice to wind down its contract providing models to Cursor, then extended Cursor's access temporarily (as of 2026-11-29) [S110].
- Is there any B2B2B buyer? This needs interviews, because no public evidence was found.
- What are the prices for Coder Premium AI governance, Ona, Orca and Emdash? These were not retrieved.
- Reddit and X sentiment beyond the founder posts was not collected (tooling).

## Handoffs to other docs

- **VISION.md (maintainer):** the v1 items (thesis corrected for the reversal [S27]; "vendor-locked" and "build from scratch" softened [S53][S84][S86]) appear adopted in VISION v0.1. New in v2: the onboarding promise to import existing config should not assume Conductor's file-based settings, which moved into the app in 0.95.0 [S103]; Agent HQ now hosts Claude and Codex in public preview [S102].
- **VISION.md (maintainer), Phase 0 (new in v4):** the bullet "The local conductor is commoditised: 20+ OSS tools, a three-day rebuild, two monetisation failures (R1 §2, §3b, Analysis)." cites reasons R1 v4 does not state: §3b names 19 products, two of them proprietary, not 20+ open-source tools; the three-day rebuild is a Show HN claim whose linked repository returns HTTP 404 [S31]; and of the two shutdowns only Vibe Kanban's states a business-model reason on the pages fetched [S75][S76]. R1 Analysis now reads "The basic local conductor workflow is commoditised" and cites documented substitutes and the shutdowns (as of 2026-11-29).
- **VISION.md (maintainer), new in v3, revised in v4:** the thesis sentence that begins "The gap is narrower than" lists "a self-hosted, cross-vendor control plane open in its core" as the first gap, with "(R1 Analysis; R3 §C; both MED)". v4 does not support that clause as a standalone gap: Paseo Hub (Apache-2.0) documents self-hosted dispatch to several vendors' agents on customer-run daemons [S66][S67], and Orca documents an open-source server inside the customer's network [S119]. Keep MED for the three clauses combined in one open edition, with the gate and API wording of R1 Analysis gaps 2 and 3 (as of 2026-11-29).
- **BRIEF.md (maintainer):** no open item; the current BRIEF.md has a re-verified "What we already know" block and no personal names.
- **R2 technical landscape:**
  - isolation models (worktree vs container vs microVM vs full devbox) [S8][S87][S17][S80];
  - customer-side execution patterns where the loop stays in the vendor cloud (Claude runners [S35], Cursor workers [S47]);
  - Coder Agent Relay as a customer-side execution pattern (as of 2026-11-29): the stateless relay claims Claude Code or Cursor sessions and requests an ephemeral Coder workspace, whose worker executes tool calls; orchestration and inference stay with the provider (beta, Premium) [S82][S112];
  - model-access failover in adapters: OpenAI gave notice to wind down Cursor's access to its models after a change of control, then extended it temporarily (as of 2026-11-29) [S110];
  - ACP adoption (Emdash) [S73];
  - Conductor's API and SQL-over-transcripts design [S20];
  - workflow engines as a substrate [S95][S96].
- **R3 business case:**
  - monetisation failures [S75][S76];
  - price anchors: $50–80 per seat [S19][S71][S55] and credit-based, no-seat pricing [S81];
  - licence mix: MIT/Apache dominate, AGPL at Coder and Claude Squad [S85][S78];
  - the "Conductor" name collision [S93][S81];
  - Conductor, now developed at Meta per [S22][S26] (deal terms UNVERIFIED), as a competitor with damaged trust [S24].
  - ownership and vendor-access risk (as of 2026-11-29): Conductor announced it was joining Meta [S22]; Cursor announced that SpaceX had acquired it [S109]; OpenAI gave notice to wind down Cursor's model access, citing its contract's change-of-control window [S110].
  - R3 §C quotes the older gap as "a self-hosted control plane that is cross-vendor and open in its core; declarative per-repo gates and audit available in the open edition", plus a headless API. v4 restates it (as of 2026-11-29): Paseo Hub documents the first clause for runs started by events, schedules and webhooks [S66][S67], and Orca documents an open-source server inside the customer's network [S119]; the MED gap is the three combined in one open edition. R3's statements that "open gates and audit on a self-hosted server are what the open-source conductors and Coder Community do not ship" and "Our gates and audit are in the free edition; Coder's are paid" stay consistent with gap 2, with Paseo Hub's allowlists, scoped tokens and run history and Orca's pull-request audit claim as partial overlap [S67][S119].
  - In R3 §C's "Open-source conductors" bullet, replace "Orca's machine plugins run agents on your own cloud" with "Orca documents an open-source server that can run inside the customer's network and lists optional per-workspace VM recipes, including cloud and local VM examples (R1 table 3e; [S65][S119])". R3's Sources cite R1 "S61–S73" for these facts; add [S119] (https://orca.dev/enterprise) to that line.
- **docs/design/PRD-000-platform.md (owner):** the sentence "The narrower unmet job is a customer-hosted, cross-vendor team control plane with auditable, per-repo policy and change gates in its open edition." and the next one, which calls it "a MED-confidence gap inferred from competing feature coverage", cite R1 §Analysis. They match v4's combined gap, which stays MED, provided the differentiator is the auditable per-repo policy and change gates, not self-hosted cross-vendor dispatch alone: Paseo Hub documents that dispatch with shared triggers and run history [S66][S67] (as of 2026-11-29).
- **docs/design/HLD-000-platform-overview.md (owner):** the sentence "The gap is a customer-hosted, cross-vendor control plane with gates and audit in its open edition (R1 Analysis; MED)" matches v4's combined gap, which stays MED. The summary before it ("OSS conductors ship servers and remote clients") should add that Paseo Hub (Apache-2.0) documents self-hosted, cross-vendor dispatch with shared run history [S66][S67] (as of 2026-11-29); its Option 3 already considers a Paseo-class daemon. Its Inputs line, which names R1's v2 status, stays accurate while v4 is a draft.
- **docs/plans/ (owner):** searched 2026-11-29 for the statements v4 changes (the gap wording, "commoditised", "20+", Coder Tasks, Paseo Hub). PLAN-000 and its review cite R1 only through the HLD Inputs line, which names R1 v2 and stays accurate while v4 is a draft. PLAN-000's AI-2 row quotes the HLD's spike of "a Paseo-class daemon and the Coder API"; v4 records that Coder Tasks and its API were removed [S83] and that Coder Agents' REST API serves Coder's native agent [S82][S84], so the spike may need to say which Coder API it tests. No other sentence in docs/plans/ relies on an R1 statement v4 changes.

## Sources

- [S1] YC company profile — https://www.ycombinator.com/companies/conductor
- [S2] Show HN launch thread, 2025-07-17 — https://news.ycombinator.com/item?id=44594584
- [S3] https://www.conductor.build/changelog , https://www.conductor.build/changelog/rss.xml
- [S4] https://www.conductor.build/blog/series-a
- [S5] https://www.conductor.build/blog/cmd-joins-conductor
- [S6] https://www.conductor.build
- [S7] https://docs.conductor.build
- [S8] https://www.conductor.build/docs/faq
- [S9] https://docs.conductor.build/workflow
- [S10] https://www.conductor.build/changelog/0.18.0-codex
- [S11] https://www.conductor.build/changelog/0.63.0-cursor-support-dispatcher
- [S12] https://www.conductor.build/changelog/0.69.0-opencode
- [S13] https://www.conductor.build/blog/claude-subscription-update
- [S14] https://www.conductor.build/changelog/0.77.0-early-access-multiplayer-api-background-tasks-performance
- [S15] https://www.conductor.build/changelog/0.78.0-introducing-conductor-cloud
- [S16] https://www.conductor.build/changelog/0.85.0-sections-routines-and-a-new-model-picker
- [S17] https://www.conductor.build/docs/cloud/faq
- [S18] https://www.conductor.build/docs/cloud/cloud-computer
- [S19] Conductor pricing page, archived 2026-09-29 — http://web.archive.org/web/20260929175413/https://www.conductor.build/pricing
- [S20] https://docs.conductor.build/api (as of 2026-11-29 redirects with HTTP 308 to https://www.conductor.build/docs/api)
- [S21] https://www.conductor.build/docs/cloud/collaboration
- [S22] https://www.conductor.build/changelog/0.93.0-conductor-is-joining-meta
- [S23] Original announcement, archived 2026-11-06 — http://web.archive.org/web/20261106225120/https://www.conductor.build/announcement
- [S24] HN thread "Conductor is joining Meta", 2026-11-04 — https://news.ycombinator.com/item?id=50369503
- [S25] Co-founder post "CONDUCTOR IS BACK", 2026-11-12 (read via api.fxtwitter.com mirror of the same post id) — https://x.com/i/status/2120973052024598620 (id-only form of the post URL)
- [S26] Co-founder reply "nope, we're doing it here at Meta!!", 2026-11-12, to post id 2120974877700083950 ("Did acquisition fall through?"); both read via api.fxtwitter.com — https://x.com/i/status/2120975128158945374 (id-only form)
- [S27] https://www.conductor.build/changelog/0.94.2-conductor-is-back
- [S28] https://www.conductor.build/announcement
- [S29] HN thread "Announcement: Conductor Is Back", 2026-11-12 — https://news.ycombinator.com/item?id=50473888
- [S30] https://docs.paradev.com/migrate-from-conductor
- [S31] Show HN rebuild, 2026-11-07 — https://news.ycombinator.com/item?id=50407925
- [S32] https://code.claude.com/docs/en/worktrees
- [S33] https://code.claude.com/docs/en/agent-teams
- [S34] https://code.claude.com/docs/en/claude-code-on-the-web
- [S35] https://code.claude.com/docs/en/self-hosted-environments
- [S36] https://code.claude.com/docs/en/desktop
- [S37] https://code.claude.com/docs/en/claude-ship
- [S38] https://code.claude.com/docs/en/common-workflows
- [S39] https://github.com/anthropics/claude-code
- [S40] https://developers.openai.com/codex/cloud (as of 2026-11-29 redirects with HTTP 308 to https://learn.chatgpt.com/docs/cloud)
- [S41] https://developers.openai.com/codex/cloud/environments
- [S42] https://developers.openai.com/codex/app/worktrees (as of 2026-11-29 redirects with HTTP 308 to https://learn.chatgpt.com/docs/environments/git-worktrees)
- [S43] https://developers.openai.com/codex/enterprise
- [S44] https://developers.openai.com/codex/pricing
- [S45] https://github.com/openai/codex
- [S46] https://cursor.com/docs/cloud-agent
- [S47] https://cursor.com/docs/cloud-agent/self-hosted
- [S48] https://cursor.com/pricing
- [S49] https://geminicli.com/docs/core/subagents
- [S50] https://geminicli.com/docs/cli/git-worktrees
- [S51] https://github.com/google-gemini/gemini-cli
- [S52] https://jules.google/docs
- [S53] https://github.blog/news-insights/company-news/welcome-home-agents/
- [S54] https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent
- [S55] https://devin.ai/pricing
- [S56] https://docs.devin.ai/enterprise/vpc/overview (as of 2026-11-29 redirects with HTTP 308 to https://docs.devin.ai/enterprise/deployment/overview)
- [S57] https://factory.ai/pricing (as of 2026-11-29 redirects with HTTP 308 to https://factory.com/pricing)
- [S58] https://docs.factory.ai/web/getting-started/overview (as of 2026-11-29 redirects with HTTP 308 to https://docs.factory.com/web/getting-started/overview, which redirects with HTTP 308 to https://docs.factory.com/factory-app/overview)
- [S59] https://github.com/anomalyco/opencode
- [S60] https://github.com/OpenHands/OpenHands
- [S61] https://github.com/pingdotgg/t3code
- [S62] https://t3.codes
- [S63] https://github.com/stablyai/orca ; Orca docs and sitemap: https://orca.dev/sitemap.xml , https://orca.dev/docs/review/github , https://orca.dev/docs/review/attribution , https://orca.dev/docs/cli/orchestration , https://orca.dev/docs/cli/reference , https://orca.dev/docs/bots/security
- [S64] https://www.onorca.dev (as of 2026-11-29 redirects with HTTP 307 to https://orca.dev/?__orca_moved=1&)
- [S65] https://www.onorca.dev/plugins?kind=machines (as of 2026-11-29 redirects with HTTP 307 to https://orca.dev/plugins?__orca_moved=1&kind=machines) ; Multipass example: https://orca.dev/plugins/stablyai/orca-plugins/orca-multipass-recipes ; local VM runtime: https://canonical.com/multipass/docs/latest/
- [S66] https://github.com/getpaseo/paseo
- [S67] https://paseo.sh ; Paseo Hub and SDK pages (as of 2026-11-29): https://paseo.sh/hub , https://paseo.sh/docs/hub , https://paseo.sh/docs/hub/concepts , https://paseo.sh/docs/hub/activity , https://paseo.sh/docs/hub/api , https://paseo.sh/docs/sdk ; English page-set discovery: https://paseo.sh/sitemap.xml ; Hub OpenAPI: https://hub.paseo.sh/api/openapi.json
- [S68] https://github.com/herdrdev/herdr
- [S69] https://herdr.dev
- [S70] https://github.com/ParadevAI/Paradev
- [S71] https://paradev.com/pricing
- [S72] https://github.com/generalaction/emdash
- [S73] https://emdash.sh (as of 2026-11-29 redirects with HTTP 301 to https://emdash.com/)
- [S74] https://github.com/BloopAI/vibe-kanban
- [S75] Vibe Kanban shutdown post, archived — http://web.archive.org/web/20261027005909/https://www.vibekanban.com/blog/shutdown
- [S76] https://github.com/terragon-labs/terragon-oss
- [S77] https://github.com/stravu/crystal
- [S78] https://github.com/smtg-ai/claude-squad
- [S79] Long tail — https://github.com/simion/termic , https://github.com/get-bb/bb , https://github.com/imbue-ai/sculptor , https://github.com/juggler-ai/juggler , https://github.com/ouijit/ouijit , https://github.com/silo-code/silo , https://github.com/bestboystudio/malini (as of 2026-11-29; the earlier URL https://github.com/bestboyhq/malini redirects there with HTTP 301)
- [S80] https://boxes.dev
- [S81] https://superconductor.com/pricing
- [S82] https://coder.com/docs/ai-coder
- [S83] https://coder.com/docs/ai-coder/agents (the former /docs/ai-coder/tasks URL redirects here with HTTP 308 as of 2026-11-29); Coder Tasks removal and API migration: https://coder.com/docs/ai-coder/agents/tasks-to-chats-migration/
- [S84] https://coder.com/pricing
- [S85] https://github.com/coder/coder
- [S86] https://ona.com
- [S87] https://github.com/dagger/container-use
- [S88] https://github.com/coder/agentapi
- [S89] https://github.com/langchain-ai/open-swe
- [S90] https://github.com/vercel-labs/coding-agent-template
- [S91] https://github.com/e2b-dev/E2B
- [S92] https://github.com/daytonaio/daytona
- [S93] https://github.com/Netflix/conductor
- [S94] https://github.com/conductor-oss/conductor
- [S95] https://orkes.io
- [S96] https://temporal.io/solutions/ai
- [S97] https://github.com/temporalio/temporal
- [S98] https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents
- [S99] https://builders.ramp.com/post/why-we-built-our-background-agent
- [S100] https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1
- [S101] https://linear.app/developers/agents
- [S102] https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-third-party-coding-agents
- [S103] https://www.conductor.build/changelog/0.95.0-agents-that-manage-your-local-workspaces
- [S104] https://www.conductor.build/changelog/0.100.0-artifact-publishing-and-commenting
- [S105] https://www.conductor.build/changelog/0.101.0-multi-repo-workspaces
- [S106] https://www.conductor.build/changelog/0.0.16-terminal-improvements
- [S107] https://www.conductor.build/changelog/0.13.6-run-on-bedrock-vertex-or-custom-provider
- [S108] https://www.conductor.build/changelog/0.22.4-expand-terminal-env-vars-and-github-enterprise
- [S109] Cursor blog "Cursor is now a part of SpaceX", 2026-08-14 (datePublished in page metadata) — https://cursor.com/blog/joining-spacex
- [S110] OpenAI "Our decision on Cursor following its acquisition by SpaceX", 2026-08-28, update dated 2026-11-12 — https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/
- [S111] https://cursor.com
- [S112] https://coder.com/docs/ai-coder/agent-relay
- [S113] https://antigravity.google
- [S114] https://antigravity.google/docs/overview
- [S115] https://antigravity.google/pricing
- [S116] Vibe Kanban self-hosting guide "Deploy with Docker Compose" in the project repo — https://github.com/BloopAI/vibe-kanban/blob/main/docs/self-hosting/deploy-docker.mdx
- [S117] Meta Model API docs, "Muse Code" — https://dev.meta.ai/docs/muse-code
- [S118] npm registry record for @getpaseo/hub — https://registry.npmjs.org/@getpaseo/hub
- [S119] Orca enterprise page — https://orca.dev/enterprise
- [S120] Paseo Hub docs, "GitHub triggers" — https://paseo.sh/docs/hub/triggers/github

## Review log

Review: R1-market-landscape.review.md (REVISE; 3 BLOCKING, 9 ADVISORY). Rows describe v2 changes. Changed or added sources were fetched 2026-11-25.

| # | Tag | Change (or why not) | Section touched |
|---|---|---|---|
| 1 | BLOCKING | Added [S102]. The URL given in the review returned HTTP 404; the live page was found through the docs.github.com search API. Agent HQ bullet split into four: announcement [S53]; Claude/Codex public preview and enablement, then scanning/audit/billing [S102]; execution environments [S54]. Table row rewritten. §4 now reads "hosts Claude and Codex in public preview (as of 2026-11-25)". The Analysis cite gained [S102]. §5 Audience 1 and O1 cons now call Agent HQ the strongest incumbent [S54][S102]. | §3a; 3e; §4; §5 A1; Analysis; O1 |
| 2 | BLOCKING | Devin bullet rewritten per [S55] (Dedicated deployment option) and [S56] (Cognition-hosted single-tenant VPC via PrivateLink/IPSec; brain in Cognition's cloud; Cognition manages the Devbox). Table row: vendor-hosted dedicated deployment, Self-host "No". Devin/[S56] removed from §5 Audience 1 For/Against, the O1 pros/cons and the R2 handoff. | §3a; 3e; §5 A1; O1; Handoffs R2 |
| 3 | BLOCKING | Renumbered to VISION v0.1 / R3 v4 order (1 = platform/DevEx, 2 = teams, 3 = B2B2B). Added a mapping line atop §5 and reordered its subsections. O1/O3 contents swapped; O4 wording, the advisory preference and the per-audience verdicts were relabelled. The verdict line is unchanged. | §5; Recommendations |
| 4 | ADVISORY | Re-fetched [S25], the question post and [S26]. [S25] is now quoted in full. The question is paraphrased as "whether the acquisition had fallen through", with the original words quoted. The S26 source line names the question post by id. | §1 Meta; Sources S26 |
| 5 | ADVISORY | §1 stamped "as of 2026-11-23", and the release-count bullet stamped. New "Post-draft changes (as of 2026-11-25)" list: 0.100.0 [S104] and 0.101.0 multi-repo [S105]. Config line marked superseded; multi-repo marked shipped; Audience 2 onboarding notes the legacy files; VISION handoff added. Correction to the review: the settings move shipped in 0.95.0 (2026-11-16) [S103], and the fetched 0.101.0 page has no settings note. | §1; §2; §5 A2; Handoffs |
| 6 | ADVISORY | boxes.dev pricing and Teams features filled from [S80]; removed from the pricing open question. Self-host is not "Partial": the page now says "Dedicated resources & deployment", not "BYO cloud / VPC", so the cell is UNVERIFIED and quotes the page. Corrected in v3: see finding 4 below. | §3b; 3e; Open questions |
| 7 | ADVISORY | Coder agents cell is now "Coder Agents + Claude Code, Codex, Cursor". "Customizable branding" (Premium yes, Community no, per the page's HTML plan table) was added to the row, to §3c and to §4 B2B2B signals. | §3c; 3e; §4 |
| 8 | ADVISORY | [S34]: "GitHub required" replaced by the page's wording (cloning and PRs need GitHub; GitLab/Bitbucket only as a local bundle without push-back). [S47]: the page lists eleven partner guides (incl. Coder), not ten, and the text now says so, stamped 2026-11-25. | §3a |
| 9 | ADVISORY | Added the reviewer's 3a/3b sentence to §5 Audience 3. | §5 A3 |
| 10 | ADVISORY | BRIEF handoff now "no open item". VISION v1 items are marked as appearing adopted in v0.1. The R3 item now reads "now developed at Meta per [S22][S26] (deal terms UNVERIFIED)". | Handoffs |
| 11 | ADVISORY | Per-release URLs were found in the full RSS and fetched: 0.0.16 [S106], 0.13.6 [S107], 0.22.4 [S108]. The 0.95.0 bullet now cites [S103]. Other [S3] bullets are unchanged. | §1 |
| 12 | ADVISORY | §3 header now reads "Stars, licences and dates as of 2026-11-23"; Paseo plugins stamped. Figures were not updated to the 2026-11-25 numbers. | §3; §3b |

### v3 (review round 3)

Review: R1-market-landscape.review.md, round 3 (APPROVE; 12 ADVISORY). Rows describe v3 changes. Changed or added sources were fetched 2026-11-29.

| Finding | Tag | Change (or why not) | Section touched |
|---|---|---|---|
| 4 | ADVISORY | Applied. Review-log row 6 was wrong: it said [S80] "now says 'Dedicated resources & deployment', not 'BYO cloud / VPC'", but the page carries both. As of the 2026-11-29 fetch, "Dedicated resources & deployment" is a line in the Teams plan card, and "BYO cloud / VPC" is one of eight items ("SSO / SAML / OIDC" to "Network allowlists") in a separate block headed "Roll it out responsibly."; round 2's reviewer reported both phrases on its 2026-11-25 fetch. Row 6 is left as written, with a pointer. §3b gained a bullet for the rollout list; the 3e Self-host cell now quotes both phrases as vendor claims, with tier and scope UNVERIFIED. Pricing on [S80] is unchanged since 2026-11-25. No source added. | §3b; 3e; Review log row 6 |
| 1 | ADVISORY | Applied, with source-backed wording. Fetched: the Cursor post (datePublished 2026-08-14, "Cursor has officially been acquired by SpaceX"), new [S109]; OpenAI's statement (page date 2026-08-28; wind-down notice with "a proposed shutoff date of November 12, 2026"; change-of-control window and ToS reason, both attributed to OpenAI; 2026-11-12 update "temporarily extended"), new [S110]; Cursor's homepage model list, new [S111]; [S48], which is now one plan table for Cursor, Grok and X. §3a gained eight bullets (ownership, notice, stated basis, stated reason, extension, model list, plan page, Teams and Enterprise entries). 3e Cursor row: maturity cell as the reviewer proposed, stamped; pricing cell stamped with the live Teams and Enterprise entries because [S48] changed; [S109][S110] added to the row. Analysis "vendors are converging" gained an ownership clause; the L264 open question cites [S110] as a second case; R2 and R3 handoffs added. The SpaceX post on X named in the finding was not fetched and is not cited. Not edited: §4 and the O1 cons, which the fix list does not name. No BLOCKING item changes. | §3a; 3e; Analysis; Open questions; Handoffs R2, R3; Sources |
| 3 | ADVISORY | Applied in part. [S82] carries the quoted Agent Relay text; the linked Agent Relay page, new [S112], adds that it "is in beta and requires a Premium license", that orchestration and inference stay with the provider, and the provider plans it needs. §3c gained seven bullets: Coder Agents' five-agent cap below AI Premium [S84], its own non-wrapper loop [S83], and five on Agent Relay [S82][S112]. Gap 1 restated as "a self-hosted control plane, open in its core, that orchestrates several vendors' coding agents with each agent loop running customer-side", and lowered from MED to LOW with a one-clause reason; the header now reads "MED unless stated". Gaps 2 and 3 are unchanged: the fetched pages confirm gap 2 (audit logging and AI Gateway are not checked for Community in [S84]'s plan table), and the reviewer's "sharper differentiator" note was not added because the lead's instruction keeps gaps 2 and 3 as they are. R2 handoff added. [S83] now redirects (308) to a "Coder Agents" page; its Sources entry is stamped, and the existing §3c "and Tasks" wording is left for the reviewer. Not edited: §5 Audience 1 and O5, whose ADVISORY con still holds. No BLOCKING item and no surviving option changes. Corrected in v4: see finding 1 below. | §3c; Analysis gaps; Handoffs R2; Sources |
| 2 | ADVISORY | Applied. The homepage, new [S113], carries every phrase the finding quotes ("Your command center to manage multiple local agents in parallel", "manage background subagents", "with the agent manager", the SDK, "Available at no charge"). Two further pages were fetched to fill the row on their own evidence: the docs overview, new [S114] (subagents "working across isolated Git worktrees"), and pricing, new [S115] (Gemini Enterprise Standard/Plus from $30 per seat per month; centralized admin controls; Gemini and Claude models). §3a gained seven bullets, one of them marking licence and self-hosting UNVERIFIED. New 3e row after Cursor: licence, self-host and maturity UNVERIFIED. §4 vendor list now cites [S113] for Google. | §3a; 3e; §4; Sources |
| 5 | ADVISORY | Applied, with a primary source the reviewer did not cite. The README [S74] (read as README.md at HEAD on 2026-11-29) carries the heading "Vibe Kanban is sunsetting." and links a self-hosting guide; the guide URL on vibekanban.com failed the TLS handshake on 2026-11-29, so the same guide was read from the repo, new [S116], which says a self-hosted server gives Vibe Kanban "its team features: organisations, projects, issues" and that "a server you run is the only way to use these features". [S75] still says remote services would be removed after 30 days, leaving "a fully local architecture". §3b: "local-only" replaced by "hosted remote services were removed", plus bullets for the banner and the guide. 3e row: Team features, Self-host and Maturity cells rewritten and stamped; [S116] added. The reviewer's "current status UNVERIFIED" is replaced by the guide's own wording; whether the server runs as documented was not tested. | §3b; 3e; Sources |
| 6 | ADVISORY | Applied: [S31] is out of the reason clause. Fetched 2026-11-29: the Show HN post [S31] (2 points, 2 comments per the HN API) still links a GitHub repository that returns HTTP 404, on the page and on the GitHub API, and the owner account lists no public repositories. HIGH stays, carried by the remaining reasons: 20+ OSS tools (§3b), a dozen founders pitching in one HN thread (§2), and two shutdowns [S75][S76]. §2 keeps the post, with the 404 now stamped on both check dates. No source added. | Analysis; §2 |
| 8 | ADVISORY | Applied as one bullet under O2a. Fetched 2026-11-29 via the HN API: comment 50477646 in the reversal thread [S29] gives "still under the meta umbrella" among its reasons, and 50477299 asks "why would anyone want to go back?". The new bullet says this residual pitch to users wary of Conductor's new owner stays reachable under O2b, which targets the same audience without the refugee premise, so the elimination removes no viable option. The O2a cons, including its one BLOCKING con, and the verdict are unchanged. No source added. | Recommendations O2a |
| 10 | ADVISORY | Applied in the three places named, in each page's own framing; quotes checked against the 2026-11-29 fetches. Stripe [S98], post dated 2026-02-09: "Over a thousand pull requests merged each week at Stripe are completely minion-produced"; the figure moved into its own bullet prefixed "Stripe reports". Spotify [S100], post dated 2025-11-06: agents "have generated more than 1,500 pull requests that teams across Spotify have merged into our production codebase"; the figure moved into its own bullet prefixed "Spotify reports". Factory table row: the Self-host cell now reads Claimed: "On-premise deployment options" (Enterprise, pricing page), the page's wording. [S57] redirects (308) to factory.com/pricing; its Sources entry is stamped and it keeps its number. Not edited: §3a's Factory bullet and §5 Audience 1, which also state Factory on-prem without "claims"; the finding does not name them. No source added. | §4; 3e; Sources |
| 7 | ADVISORY | Applied, with wording that differs from the reviewer's. Fetched 2026-11-29: T3 Code's site [S62] carries "Fork the whole thing" and "Ship your own build. Self-host it or distribute it as your own."; a separate badge reads "MIT licensed"; Paseo's site [S67] says "Use MCP, the CLI, or the TypeScript SDK to automate Paseo" and "Paseo is Apache 2.0"; Conductor's API page [S20] says "The Conductor API lets you manage cloud workspaces programmatically" and lists a "Conductor MCP server"; Coder's pricing [S84] still lists "Customizable branding". O3 pro reworded: "little direct competition in an embeddable conductor" becomes "no conductor sold as an embeddable product was found, though MIT/Apache conductors can already be forked and redistributed and Conductor exposes an API and MCP server". I did not use "white-labelled", because only T3 Code's page states redistribution as your own. §4 B2B2B gained three supply-side bullets (T3 Code, Paseo, Conductor); Coder's branding was already there. O3's cons and labels, the Audience 3 LOW verdict and the verdict sentence are unchanged. [S20] now redirects (308) to www.conductor.build/docs/api; its Sources entry is stamped and it keeps its number. Handoffs: VISION.md, docs/design/ and docs/plans/ were searched for "embeddable", "white-label" and "B2B2B"; they rely on R1's LOW verdict for Audience 3, which is unchanged, and not on the O3 pro, so no handoff was added. No source added. Corrected in v4: see finding 2 below. | Recommendations O3; §4; Sources |
| 9 | ADVISORY | a) Not applied. [S18], fetched 2026-11-29, says "Each cloud workspace runs in an isolated microVM", so the existing cite carries the word; [S15] also says "isolated microVMs", but no source was added because none is missing. (§1 Cloud sandboxes)<br>b) Not applied. [S20], fetched 2026-11-29, tells the reader to get an API key and "note that they'll need a Conductor Pro account", so it supports "requires Pro"; [S14] ("Available to all Pro users", 2026-07-23 alpha) was not added. (§1 API)<br>c) Applied. [S37]: "Code Review is generally available. PR Steward and Claude Approvals are in public beta."; the §3a Claude Ship bullet now carries the split, stamped. (§3a)<br>d) Applied by rewording. [S52] does not say "cloud VM"; it says "Jules runs in a virtual machine where it clones your code, installs dependencies, and modifies files". "in a cloud VM" became "that runs in a virtual machine", stamped. (§3a)<br>e) Applied. T3 Code Maturity cell: 75k★ became 83,890★ from the GitHub API, read 2026-11-29 (Pacific), with the date in the cell. No other star count was refreshed. (3e)<br>f) Applied. [S79]: github.com/bestboyhq/malini redirects (301) to github.com/bestboystudio/malini; the Sources entry now gives the new URL, stamped, and notes the redirect. Same number. (Sources)<br>g) Applied. [S71] FAQ: "On your machine. Repos, worktrees, terminal output, and agent sessions stay local by default; cloud sync covers account and organization metadata only." The page lists cloud workspaces as plan hours and documents no self-hosted cloud. Paradev Self-host cell is now "Local yes (code runs "On your machine"); no self-hosted cloud documented", stamped. (3e)<br>h) Applied, one bullet. [S17] Cloud FAQ: "Do I have to pay an additional fee for cloud workspaces?" answered "Not right now, but we plan to introduce usage-based pricing for cloud compute in the future." (§1 Pricing)<br>i) Applied, one bullet. [S6] title "Conductor - Run a team of coding agents in the cloud"; [S1] title still "Run a team of coding agents on your Mac". No inference about repositioning was added. (§1 Identity)<br>j) Applied. T3 Code's provider doc links Muse Code to https://dev.meta.ai/docs/muse-code, new [S117], which says "Muse Code is Meta's coding agent for the terminal and CI, built for Muse Spark" and that "Workflows coordinate parallel and staged agent work" on builds where the rollout is enabled. §3a gained four bullets: identity and workflows [S117], T3 Code support [S61], Superconductor's "Muse Code plan" [S81]. No fetched page connects Muse Code to Conductor, and none is stated. No Open question was needed. (§3a; Sources) | §1; §3a; 3e; Sources |
| 11 | ADVISORY | No change required, per the reviewer's own conclusion. The Termic URL in [S79] stays a necessary third-party citation. v3 adds no personal names: the new [S79] malini URL has an organisation as owner, and [S117] is a company docs page. | None |
| 12 | ADVISORY | Not this file. docs/research/README.md is the lead's, and the lead fixed it in the commit that added round 3. | None |

### v4 (re-check of v3)

Review: R1-market-landscape.review.md, section "Re-check of v3" (REVISE; 8 blocking, 5 advisory). Rows describe v4 changes. Changed or added sources were fetched 2026-11-29.

| Finding | Tag | Change (or why not) | Section touched |
|---|---|---|---|
| 1 | BLOCKING | Applied, with my wording. The premise holds: v1 to v3 listed Paseo Hub in §3b and in table 3e ("Paseo Hub teams + triggers") but did not test the gap against it; the npm record, new [S118], shows `@getpaseo/hub` 0.5.0 first published on 2026-08-20. Fetched 2026-11-29: paseo.sh, its Hub page, 15 Hub docs pages and the SDK page [S67]; Orca's enterprise page, new [S119], plus its home page, README and bots docs; emdash.com (emdash.sh redirects there with HTTP 301) and the Emdash Classic README; [S20], [S82]–[S84], [S112]. Gap 1: v3's LOW is withdrawn. The reviewer's line is reworded: "dispatch" and "agents on customer-run daemons" replace "orchestration with customer-side agent loops", because the pages say agents are started on, and run on, the customer's machines. The Coder facts of the v3 sentence are kept, with Relay's Premium beta and provider-side orchestration added [S112]. Gaps 2 and 3 are restated, not left unchanged, as this job required. Gap 2 gives the overlap first, then three items not documented. Each item was searched for across the Hub page, the 15 Hub docs pages and the SDK page: merge, "status check", "branch protection", export and retention have 0 hits; audit appears only in the API page's key-attribution section; the "gate", "required" and "approv" hits concern the Discord gateway, auth scopes, run outputs, trigger senders, daemon login and provider approval prompts. Gap 3 sets the Hub API and SDK against [S20]'s endpoints. All three gaps were tested against the 22 rows of table 3e, Conductor to Orkes / Temporal. Single-vendor rows (Claude, Codex, Cursor, Antigravity, Devin, Factory) and proprietary control planes (Conductor, Agent HQ, boxes.dev, Superconductor, Ona) miss the open, self-hosted, cross-vendor condition. Herdr, Claude Squad and Terragon list no team features. T3 Code (one server shared by every client [S61]) and Vibe Kanban (a self-hosted team server [S116]) partly overlap gap 1 but document no gates or audit. Paradev puts SAML, SCIM and audit in Enterprise and documents no self-hosted cloud [S71]. Coder Community runs only its native agent. Orkes / Temporal are a different category. Candidates opened: Orca, the closest on gap 2 (open source, an always-on server inside the customer's network, pull-request audit claims); Emdash, chosen because its page claims SSO, roles and team conventions on the customer's own infrastructure. Not documented on the pages fetched for Orca: a gate on the candidate change, an exportable audit log, an HTTP API (export, retention, gate: 0 hits; its bots' approval mode is the agent's permission mode). For Emdash: an open-edition self-hosted server (2.0 is "Get early access"; Classic is a local desktop app), the licence or tier for SSO and roles, an audit log, an HTTP API, prices. Facts: §3b gained 3 Orca bullets [S119] and 15 Paseo bullets [S67][S118], in place of the reviewer's two. 3e Paseo row: agents from the README [S66], not the reviewer's list; "35+ providers" dropped, because paseo.sh no longer carries it; Self-host and Pricing as the reviewer wrote, stamped. The [S67] line lists the six Hub and SDK pages cited. Price question as written. The O5 con is reworded from the gap tests and stays ADVISORY. The VISION thesis, PRD-000, HLD-000 and R3 handoffs are rewritten in my wording; PRD-000 and HLD-000 already state the combined gap, so they stay MED. The reviewer's replacement of v3 row 3 was not used; that row gains a pointer only. | §3b; 3e; Analysis; O5; Open questions; Handoffs; Sources |
| 8 | BLOCKING | Applied, with one added bullet and my wording in the table. Fetched 2026-11-29: the old [S83] URL redirects (308) to https://coder.com/docs/ai-coder/agents/, which says Coder Agents "runs entirely self-hosted"; the linked migration guide says "Coder Tasks was deprecated in Coder v2.34 and has been removed, including the Tasks API". §3c: the first Coder bullet became the reviewer's four, plus a fifth that quotes the removal [S83]. [S84] supports "Free" and "open-source" for Community, and [S85] the AGPL-3.0 licence (GitHub API). §4: the Coder bullet became the reviewer's two. 3e Coder row: Agents names Claude Code, Codex and Cursor, as [S84] does ("Run Claude Code, Codex, Cursor, and other AI coding agents inside ephemeral workspaces"), instead of the reviewer's "third-party CLIs", and adds Agent Relay (Premium, beta) [S112]; Pricing as the reviewer wrote ([S84]: Premium "Annually per user", AI Premium "Custom"). [S83] line as the reviewer wrote; same number. This agrees with finding 1: gap 1 says Coder Community self-hosts only its native agent. | §3c; §4; 3e; Sources |
| 5 | BLOCKING | Applied as written. [S112], fetched 2026-11-29: the relay claims the pending session and asks the control plane to build the workspace, and "A provider worker inside the workspace connects to the session and runs the agent's tool calls". The handoff no longer says the relay runs tool calls. | Handoffs R2 |
| 4 | BLOCKING | Applied, with my wording. The open question is split in two. The first keeps v3's fact that the policy applied to Conductor: [S13], dated June 15, 2026, says Conductor drives Claude Code through the Claude Agent SDK, "so that policy applied to us", and that on June 15 Anthropic announced "those changes are delayed indefinitely". The second asks about model-access guarantees for adapters and cites [S110] alone: the wind-down notice after the change of control, and the temporary extension in its 2026-11-12 update. | Open questions |
| 3 | BLOCKING | Applied, with my wording. The lead is now "Vendor surfaces overlap."; HIGH stays, with each feature tied to the vendor pages that document it, fetched 2026-11-29: parallel isolated work [S36] ("parallel sessions with Git isolation"), [S42], [S46] ("run in isolated VMs"); cloud execution [S34] ("isolated, Anthropic-managed VM"), [S40] ("Each task has its own workspace"), [S46]; review surfaces [S36], [S40], [S58] ("reviewable sessions"); Devin's concurrent-session limits [S55]. "Users call" became "One HN commenter called" (comment 50374171). The reviewer's three dated bullets were not added, because Facts already carry them: §1 (2026-11-04, joining Meta [S22]) and §3a (2026-08-14 [S109]; 2026-08-28 [S110]). The Analysis bullet now points to them and does not count them as evidence. The Cursor Maturity cell and the R3 ownership handoff are applied as written: [S109] is Cursor's own announcement, and the cell no longer says "GA". VISION.md, docs/design/, docs/plans/, R2 and R3 were searched for "converg", "consolidat" and "feature set"; none relies on the sentence, so no handoff was added. | Analysis; 3e; Handoffs R3 |
| 6 | BLOCKING | Applied, with my wording. §3b (L142–157 in v3) names 19 products, two of them proprietary (boxes.dev, Superconductor) and one a shutdown snapshot (Terragon), so "20+ OSS tools" is dropped. The reason now names five open-source substitutes whose pages, fetched 2026-11-29, document several vendors' agents with a worktree or branch for each task: T3 Code (MIT) [S61], Paseo (Apache-2.0) [S66], Paradev (MIT) [S70], Vibe Kanban (Apache-2.0) [S74] and Claude Squad (AGPL-3.0) [S78]. "A dozen" is counted from §2 L80: 12 founder-posted alternatives. [S31] is not cited. [S75] is quoted for its own reason; [S76] is cited only for the snapshot. The VISION Phase 0 handoff was added after reading VISION L19, which gives "20+ OSS tools, a three-day rebuild, two monetisation failures". | Analysis; Handoffs VISION |
| 2 | BLOCKING | Applied as written. [S62], fetched 2026-11-29: the redistribution sentence is one `<span>`, whose first words sit in an inline `<strong>`, and "MIT licensed" is a separate `<span>`. §4 now has two bullets. The reviewer's replacement of v3 row 7 was not used; that row gains a pointer only. | §4; Review log v3 row 7 |
| 7 | BLOCKING | Applied, mostly as written: each changed bullet holds one fact and a date. My wording where a replacement used words its page lacks. Fetched 2026-11-29: [S1], [S6], [S20], comment 50374304 in [S24] (HN API), [S31], [S37], [S38], [S39] with its raw licence file, [S48]–[S52], [S74], [S75], [S82], [S98], [S100], [S110], [S112]–[S115], [S116] (its GitHub page returned HTTP 429, so the raw file was read) and Antigravity's enterprise docs. As written: the §1 title split; the Show HN title and 404 bullets; the four OpenAI bullets; the two Cursor bullets; the three Gemini CLI bullets; the Antigravity CLI and IDE bullets; the Vibe Kanban three and two; the three Agent Relay pairs; Stripe's three; Spotify's one; the two Conductor API bullets. My wording: the HN comment bullet is dated 2026-11-04, the comment's own date (it says "This afternoon"), not "As of 2026-11-29". [S37] says "Claude Ship is for organizations on Team and Enterprise plans." and does not say "eligible Team and Enterprise customers", so the plan scope is its own bullet and the three feature bullets carry no qualifier; "Claude Approvals" is called an approval-policy check, as [S37] describes it ("checks pull requests against an approval policy that you write"), not a "repository-policy feature". The scheduled-tasks bullet keeps v3's routines fact as the cloud scheduled tasks configured at claude.ai/code/routines [S38]. The licence bullet quotes "All rights reserved" and keeps v3's "not an open-source licence" [S39]. [S52] calls Jules "an experimental coding agent" that "works autonomously" and does not say "asynchronous", so v3's "async" is dropped. The SDK bullet quotes "Simple Python scripts" in place of "a Python SDK" [S113]. The two Antigravity UNVERIFIED bullets use "not documented on the pages fetched", with the three pages cited. [S74] moved off the first Vibe Kanban bullet, because [S75] and [S116] carry its three facts; [S74] stays cited in the README bullet and table 3e. | §1; §2; §3a; §3b; §3c; §4 |
| 9 | ADVISORY | Applied, with my wording. Fetched 2026-11-29: [S57] (factory.ai/pricing redirects to factory.com/pricing with HTTP 308) and [S58] (two HTTP 308 redirects to the Factory App overview, which still carries the facts cited to it). The §3a Factory bullet became six, each quoting its price card or page: Free, "Bring your own inference"; Teams, "Up to 10 seats with centralized billing"; Business, "Audit logging and activity trails"; "On-premise deployment options" among Enterprise features, as written; "local machine access" and "Factory-managed cloud computers"; Workstreams, to "hand a large project to a team of agents". The plan names are the page's ("Teams", "Business"), and the reviewer's "delegate a project to multiple agents" gives way to the page's words. §5 Audience 1 For: only the Factory clause changed, to the reviewer's wording; the Claude and Cursor product names, which [S35] and [S47] support, were kept. Table 3e already calls Factory's on-premise options a claim from the pricing page, so it is unchanged. | §3a; §5 |
| 10 | ADVISORY | Applied, with my wording. Fetched 2026-11-29: [S113] (a Download link and "Now Available!"), [S115] ("Available now:" above "Access via API with consumption-based pricing", and eligible Gemini Enterprise plans) and https://antigravity.google/docs/enterprise/. [S115] also badges its For Individuals plan "Generally Available", which the reviewer did not mention, so the cell records that badge and keeps GA status UNVERIFIED for the other plans only, in place of "formal GA status UNVERIFIED". The self-host and licence cells stay UNVERIFIED: the enterprise docs describe local agents and org-scoped Google Cloud models, not a customer-operated control plane. | 3e |
| 11 | ADVISORY | Applied as written, after the §1 bullet "2026-11-04 (0.93.0 + announcement)". Fetched 2026-11-29: [S1] shows "Acquired" in its visible badge and as the status in its page payload; [S6] still links "Conductor is joining Meta", and its footer reads "Conductor from Meta". The link corroborates the existing announcement [S22][S23], not another deal event; no deal terms are inferred. | §1 |
| 12 | ADVISORY | Applied, with my wording in two places. §4: the header and the vendor bullet as written. The Muse bullet uses [S117]'s own words, fetched 2026-11-29 ("Workflows coordinate parallel and staged agent work when the installed build includes the workflow engine and the rollout is enabled"), in place of "on builds where the engine is present". Table 3e: the T3 Code Agents cell lists the README's agents in its order, ending with "any ACP agent" (raw README, fetched 2026-11-29), in place of "and others"; [S61] stays in the row's first cell. The Superconductor Agents cell as written: [S81] connects Claude, ChatGPT, Grok (SuperGrok on its sign-up line) and Muse Code plans and lists 8 API-key providers. No table 3e row was added for Muse Code, and T3's star count is unchanged. Neither cell implies an integration with Conductor. | §4; 3e |
| 13 | ADVISORY | Applied as written. The §3 header now reads "baseline 2026-11-23; later facts carry their own dates", and the sentence under it says GitHub star counts and other repository metadata are as of 2026-11-23 unless individually stamped. The bullets stamped 2026-11-25 keep their stamps. The Paseo star and plugin counts keep the 2026-11-23 baseline, as the lead asked. | §3 |
| 1 (page set) | LEAD | The lead's two points on job C; this row also carries the redirects and the docs/plans bullet. Page set: https://paseo.sh/sitemap.xml, fetched 2026-11-29 (112,346 B decoded, 290 URLs), lists 25 English pages under /docs/hub, 11 of them nested one level down; the row for finding 1 counts 15 and stays as written. This job fetched in full all 25, the Hub page, the SDK overview and its 8 subpages (35 pages), and the Hub's OpenAPI document (https://hub.paseo.sh/api/openapi.json, 36,927 B, 13 operations). Searches on the 35 pages: merge 2 hits, both SDK config merging; "status check", "branch protection", export, retention, transcript and "session message" 0; audit appears in the API page's "Keys and audit trails" heading and its table-of-contents link; "gate" as a word 1, an SDK option to gate shell commands; "approv" 17 on 7 pages, all CLI login, MCP preapproval or provider approval prompts. The OpenAPI document has no merge, audit, retention, transcript or session operation, and "export" occurs only in a schema name. The Paseo-only checks support the bounded negative in gaps 2 and 3; the Orca overlap is evaluated separately in Analysis. Point B: https://paseo.sh/docs/hub/triggers/github, new [S120] (61,807 B), has under "Review pull requests" an example trigger on github.pull_request_ready_for_review that grants "pull_requests: write" and tells the agent "Review the pull request and submit your findings with gh."; nothing on the page says the review blocks a merge. Gap 2's Overlap now names it. Its Not-documented part was re-tested and now reads "that such a review, or any other step, blocks or approves the candidate change before merge", with the Paseo page set counted. The original O5 con did not credit Orca's host-enforced checks, task gates or diff export; see the revised gap 2 and O5 con. Redirects, each fetched 2026-11-29 and noted on its Sources line with the old URL kept: [S40] 308, [S42] 308, [S56] 308, [S58] two 308s, [S64] 307, [S65] 307, [S73] 301. The moved pages still carry the facts cited to [S40], [S42], [S56], [S58], [S64] and [S73]. Finding for [S65]: the quoted words "machine plugins" (§3b Orca bullet; table 3e Orca Isolation cell) are not on the moved page, the home page or the README; the page groups 10 plugins as "VM recipes" (Instabox: "Run each Orca workspace on its own Instabox cloud machine"). Not edited here; wording is proposed to the lead. docs/plans/ (PLAN-000, its review and README) was searched for the statements v4 changes, and the bullet is reworded to what the search found. | Analysis gap 2; Sources; Handoffs docs/plans |

### v5 (confirmation of v4)

Review: R1-market-landscape.review.md, section "Confirmation of v4" (REVISE; 9 blocking, 5 advisory). Rows describe v5 changes. Changed or added sources were fetched 2026-11-29.

| Finding | Tag | Change (or why not) | Section touched |
|---|---|---|---|
| 1 | BLOCKING | Applied, partly with my wording. Fetched 2026-11-29 with curl: https://orca.dev/sitemap.xml (120,052 B decoded; 679 URLs: 63 docs pages including the index, 610 plugin pages, and the home, changelog, download, enterprise, bots and plugin-index pages), all 63 docs pages and those six other pages; https://paseo.sh/sitemap.xml (112,346 B; 290 URLs, among them 25 English /docs/hub and 9 English /docs/sdk pages, each also in zh-CN), the Hub page and those 34 English pages; https://hub.paseo.sh/api/openapi.json (36,927 B; 13 paths, none for workspaces, session messages or transcripts; /api/v1/projects lists an organization's projects); [S84] and [S119] again. Gap 2: the Paseo key-attribution, Orca [S63] and Coder sentences are applied as written, each checked on its page (auto-merge waits for "checks, required reviews"; a decision gate blocks a task in the orchestration feature, which is marked Experimental; the attribution page says to "export the diff metadata from the diff toolbar"; [S84]'s plan table shows a dash, not a check, for audit logging under Community). My wording where the replacement drops supported facts: the [S120] and [S119] sentences keep v4's text (an example trigger that tells the agent to review the pull request, its quotes re-checked in one code element; "every" agent change, and "record who ran what" rather than "attribution", which also names a separate Orca feature). The two negatives take the "not found on" form with the page sets counted; the Orca one adds that the plugin index's community plugins with audit-trail feeds and gate or approval panels were not evaluated [S65]. Searches, whole phrase and case-insensitive, with navigation shared by most pages excluded: on the 35 Paseo pages "audit log", "audit trail", export, "required checks", "branch protection" and "status check" 0, audit 2 (the heading and its contents link), merge 1 and gate 1 (both SDK options); in the OpenAPI audit, merge and gate 0, export only in a schema name; on the 63 Orca docs pages "audit log", "audit trail", exportable, "required checks", "branch protection" and "merge gate" 0, "required reviews" 1 (auto-merge), audit 6 (example text and reviewing shared links), gates 6 (all decision gates); on the home, bots, enterprise, changelog and download pages "audit trail" 1, the [S119] sentence; on the plugin index "audit trail" 2, both community plugins. Gap 3: inserted as written; the CLI reference says the CLI "talks to a running Orca runtime", documents --json output and runs orca serve for "headless environments". Sources: appended to [S63] and [S67] as the finding says, with no new number; [S63]'s suffix begins " ; " rather than ";", so no semicolon follows the GitHub URL. Corrections in v4 row "1 (page set)", limited to the words the finding names: removed "audit 2, both in the API page's keys and attribution section", wrote "audit appears in the API page's "Keys and audit trails" heading and its table-of-contents link"; removed "Gaps 2 and 3 hold.", wrote "The Paseo-only checks support the bounded negative in gaps 2 and 3; the Orca overlap is evaluated separately in Analysis."; removed "The O5 con is unchanged: neither Paseo Hub nor Orca documents a gate that blocks or approves the change before merge, which is still true.", wrote "The original O5 con did not credit Orca's host-enforced checks, task gates or diff export; see the revised gap 2 and O5 con." O5 itself is revised under finding 4, not in this row. | Analysis gaps 2 and 3; Sources [S63], [S67]; Revision log v4 row 1 (page set) |
| 2 | BLOCKING | Applied as written. Re-fetched [S62] (https://t3.codes, 90,756 B decoded): "Ship your own build. Self-host it or distribute it as your own." is one span, whose first sentence sits in a strong element inside it; "MIT licensed" is its own span in a separate meta group after the list (and again in the footer), so the v3 row's fused quote is in no single element. Correction in v3 row 7, limited to the words the finding names: removed "and "Ship your own build. Self-host it or distribute it as your own. MIT licensed"", wrote "and "Ship your own build. Self-host it or distribute it as your own."; a separate badge reads "MIT licensed"". The rest of that row, including its pointer "Corrected in v4: see finding 2 below.", is unchanged. | Revision log v3 row 7 |
| 6 | BLOCKING | Applied as written, plus one sentence the finding asks for. Fetched 2026-11-29: [S64] (307 to https://orca.dev/, 722,086 B decoded) says bots take jobs "from Slack, Linear, or GitHub" and offers "the mobile companion for iOS or Android"; [S65] (307 to https://orca.dev/plugins, 3,943,797 B) has "machine plugins" 0 times and the item label "VM recipes" 8 times in its visible text (9 in the HTML; 19 case-insensitive, with "VM Recipes" titles and page data), and its per-workspace entries include "Run each Orca workspace on its own Instabox cloud machine", two cloud microVMs and the Multipass recipe; the Multipass page (120,383 B) says "A reviewed starter lifecycle for disposable Multipass workspaces." and Canonical's docs (54,750 B) describe "cloud-style virtual machines" on Linux, macOS and Windows. The §3b Orca bullet is now three dated bullets, table 3e's Orca Isolation cell reads "Worktree per agent; optional VM recipes per workspace (as of 2026-11-29)", and [S65] gains the two addresses. New R3 handoff: R3 §C's "Open-source conductors" bullet contains "Orca's machine plugins run agents on your own cloud" once, as quoted; the replacement's server clause rests on [S119] ("Run the desktop app, an always-on Orca server, or both inside your own network"). R3's Sources cite R1 as "S61–S73", which leaves out [S119], so the handoff also asks R3 to add it, as the finding requires when the receiving document does not use R1's numbering. | §3b Orca; table 3e; Sources [S65]; Handoffs R3 |
