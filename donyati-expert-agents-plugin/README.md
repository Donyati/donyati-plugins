# Donyati Expert Agents — Claude Plugin

**v2.14.0** — Access Donyati's 26+ AI expert agents and client knowledge from **Claude Code**, **Claude Desktop**, **claude.ai web**, or **ChatGPT**.

Built for Sales, Marketing, Presales, and Customer Success teammates who want to consult expert agents, compare platforms, summarize documents, and search Donyati's verified knowledge base directly from Claude — terminal, desktop app, or browser.

> **Four surfaces, one backend.** Claude Code gets the full plugin with `/donyati-*` slash commands (uses a `dea_*` API key). Claude Desktop, claude.ai web and **ChatGPT** use the same MCP server added as a connector — no API key needed; you sign in with your Donyati Microsoft 365 account. See `USAGE_GUIDE.md` §3 (Code), §3B (Claude Desktop / web) and §3C (ChatGPT) for setup.
>
> **ChatGPT caveat, up front:** the tools are identical and so are the access rules, but the `/donyati-*` slash commands do not appear there. They are MCP *prompts*, which Claude surfaces and ChatGPT does not — you ask in plain English instead. Translation table in `USAGE_GUIDE.md` §3C.

---

## Setup — Claude Code (3 commands)

> Using Claude Desktop, claude.ai web, or ChatGPT? Skip to the connector sections below.

### 1. Get an API key from Matt

Keys are admin-issued during early access. Ping Matt (`mjanecek@donyati.com`) and he'll send your `dea_*` key via Slack or Teams.

### 2. Save the key as an environment variable

Open a terminal, paste this (with your real key), then hit enter:

```bash
echo 'export DONYATI_API_KEY="dea_paste_your_key_here"' >> ~/.zshrc && source ~/.zshrc
```

(Linux/WSL: use `~/.bashrc` instead of `~/.zshrc`.)

### 3. Install the plugin inside Claude Code

Open Claude Code, then run these two slash commands:

```
/plugin marketplace add Donyati/donyati-plugins
/plugin install donyati-expert-agents@donyati-plugins
```

Claude Code clones the repo and installs the plugin automatically — no git knowledge required.

### Verify

```
/donyati-setup
```

You should see your key name, owner email, and rate limit. If you do, you're done.

---

## Commands (v2.14.0)

**Talk to experts**

| Command | What it does |
|---|---|
| `/donyati-ask` | Ask any platform expert (auto-routes by keywords) |
| `/donyati-compare` | Multi-agent platform comparison with neutral synthesis |
| `/donyati-knowledge` | Search the verified platform knowledge base |
| `/donyati-accelerators` | Search Donyati's delivery accelerator library — scripts, templates, workbooks, toolkits |
| `/donyati-product-docs` | Find, search, generate or publish a Donyati IP product's documents — one-pagers, guides, release notes, decks |
| `/donyati-platforms` | List all platforms we cover with article counts |
| `/donyati-agents` | Full agent roster — platforms, industries, Donyati specialty agents |
| `/donyati-client-agent` | Ask a client's own published assistant a question as one of their users would — documents-only, persona-framed |
| `/donyati-scope` | Discovery / scoping question set for an engagement, built from each platform's expert agent and the client's own knowledge |

> **Tip:** add `— industry: insurance` (or any slug from `/donyati-agents`) to `/donyati-ask` for an industry-framed answer — 16 verticals supported.

**Client & project knowledge** (Sales / Presales / CS)

| Command | What it does |
|---|---|
| `/donyati-clients` | List client organizations |
| `/donyati-projects` | List a client's projects/engagements |
| `/donyati-new-client` | Create a new client organization |
| `/donyati-new-project` | Create a new project/engagement |
| `/donyati-client-search` | Search a client/project's captured knowledge |
| `/donyati-add-knowledge` | Record new facts into a client/project (saved as drafts for admin review) |
| `/donyati-briefing` | Pull a client briefing before a meeting |
| `/donyati-upload` | Add documents (RFP, transcript, notes) to a client/project |
| `/donyati-case-study` | Write up an engagement — drafts the internal, client-named account and the sanitized version the agents can quote **(Claude Code only — see below)** |
| `/donyati-contribute` | Submit an accelerator, internal doc or case study for review, resubmit one a reviewer sent back, or list your submissions and where each stands |

> **`/donyati-case-study` is a Claude Code skill.** It drafts the two documents locally, which
> needs Claude Code's file access, so it will not show up in Desktop — that is expected rather
> than a broken install. To submit the draft, use `/donyati-contribute` (it calls
> `submit_case_study` and works on every surface), or paste it into
> <https://expert-agents.donyati.com/case-studies/new>.

**Deliverables** (Sales / Presales)

| Command | What it does |
|---|---|
| `/donyati-deliverables` | List and generate deliverables for a client — 11 types: RFP response (PowerPoint), executive summary, client briefing, assessment summary, custom summary (web decks), requirements, data source inventory, response repository (Word docs), plus three interactive HTML deliverables — swimlane, roadmap, architecture diagram |
| `/donyati-diagram` | Draw one Donyati-branded diagram as a PNG picture, from Mermaid, D2 or a designed archetype (layers, pillars, journey, hub and spoke, funnel, capability map, comparison) |
| `/donyati-rfp-response` | Generate an RFP/proposal response deck (PowerPoint) |
| `/donyati-proposals` | Answer an RFP question by question: list proposals, read the question tree, draft grounded answers with sources, accept answers, export to Word |
| `/donyati-interactive` | Assessment Kit: generate an interactive deliverable — swimlane, roadmap, or architecture diagram — with viewer/download/share links. Needs the Assessment Kit permission, and the kit switched on for the client |
| `/donyati-demo-assessment` | Score a vendor demo against the client's requirement areas — evidence tier and a verified transcript citation behind every score |
| `/donyati-review-assessment` | Expert review of an assessment template's dimensions, questions and maturity levels before it's published |
| `/donyati-assessment` | Draft a client assessment from a project's ingested material, and check the state of the ones already drafted (a consultant publishes it) |
| `/donyati-poc` | Track a proof-of-concept or demo centrally — create one, list what exists, move it through its stages |

**Documents & setup**

| Command | What it does |
|---|---|
| `/donyati-summarize` | Domain-aware document summarization |
| `/donyati-review` | Critical expert review — findings, gaps, risks, recommendations |
| `/donyati-sow-review` | Havagi CIO-style SOW/RFP audit before it goes to the client |
| `/donyati-start` | Guided entry point for new users |
| `/donyati-setup` | First-time setup (Claude Code) — verify your API key |
| `/donyati-help` | Plugin command reference |

**Admin**

| Command | What it does |
|---|---|
| `/donyati-posture` | Cloud compliance posture — admin keys only |

Run `/donyati-help` from inside Claude Code or Claude Desktop for the full reference. **These same commands work as slash commands in the Claude Desktop connector** (see below). In **ChatGPT** they are available as tools rather than slash commands — ask in plain English; see `USAGE_GUIDE.md` §3C.

---

## Platforms covered (26+)

Oracle EPM · Oracle ERP · Oracle Integration · Oracle AI · SAP · OneStream · Microsoft D365/Power Platform · Microsoft AI · Workday · Workday AI · Salesforce · Salesforce AI · Snowflake · Snowflake AI · Databricks · Databricks AI · Informatica · Stibo Systems · AWS · Google Cloud · CCH Tagetik · Anaplan · BlackLine · BlackLine AI · Planful · Prophix

Run `/donyati-platforms` for the live list.

---

## Setup — Claude Desktop / claude.ai web

Two steps, no terminal, no API key — your Donyati Microsoft 365 account *is* the authentication. Requires a Pro / Max / Team / Enterprise Claude plan.

1. **Open Settings → Connectors → Add custom connector** (Desktop: ⌘+, → Connectors. Web: profile menu → Settings → Connectors).
2. Fill in:
   - **Name:** `Donyati Expert Agents`
   - **Remote MCP server URL:** `https://expert-agents.donyati.com/api/mcp`
3. Click **Add** / **Connect**. A **Microsoft sign-in popup** opens — sign in with your Donyati account (same one you use for Outlook/Teams/the Expert Agents web app). Approve. The tools and slash commands appear.
4. **Verify:** type `/` in a new chat — you should see the `donyati-*` commands under the connector. Or say *"Use the Donyati whoami tool to confirm my access."*

**Slash commands now work in Desktop too.** The connector exposes the same `/donyati-*` commands as Claude Code — `/donyati-ask`, `/donyati-scope`, `/donyati-compare`, `/donyati-knowledge`, `/donyati-accelerators`, `/donyati-platforms`, `/donyati-agents`, `/donyati-clients`, `/donyati-projects`, `/donyati-client-search`, `/donyati-add-knowledge`, `/donyati-briefing`, `/donyati-upload`, `/donyati-new-client`, `/donyati-new-project`, `/donyati-poc`, `/donyati-deliverables`, `/donyati-diagram`, `/donyati-rfp-response`, `/donyati-proposals`, `/donyati-interactive`, `/donyati-demo-assessment`, `/donyati-assessment`, `/donyati-review-assessment`, `/donyati-review`, `/donyati-sow-review`, `/donyati-summarize`, `/donyati-start`, `/donyati-help` — they fill in a short form and drive the right tool for you. You can still just describe what you want in plain English instead. Full translation table + examples in `USAGE_GUIDE.md` §3B.

---

## Setup — ChatGPT

Same server, same sign-in, no API key. Requires a ChatGPT plan (and, on business plans, a workspace admin) that allows custom connectors.

**Donyati workspace users:** prefer the **Donyati Expert Agents ChatGPT plugin** (`donyati-expert-agents-chatgpt/` in the repo, published to the workspace by an admin). It is this same connector plus Oracle Expert, Platform Advisor, Document Reviewer, Client Knowledge and Deliverables skills, and it replaces the retired custom GPTs. The manual steps below still work.

1. **Settings → Connectors → add a custom connector / MCP server.** On some plans this sits behind a **Developer mode** or **Advanced** toggle; the exact location moves between ChatGPT releases.
2. Fill in:
   - **Name:** `Donyati Expert Agents`
   - **MCP server URL:** `https://expert-agents.donyati.com/api/mcp`
3. Connect. A **Microsoft sign-in** opens — use your Donyati account (same one you use for Outlook/Teams/the Expert Agents web app). Approve it.
4. **Verify:** say *"Use the Donyati whoami tool to confirm my access."* You should get your name, email and scopes back.

**What you get, and the one thing you don't.** Every connector tool works and your access is exactly what it is in the web app — the same client grants, the same refusals. What is missing is the `/donyati-*` slash commands, because those are MCP prompts and ChatGPT does not surface them. Ask in plain English instead: *"Search Northwind's Donyati knowledge for the close timeline."* Name the client and project in the request so the answer is grounded in that engagement rather than answered generically. Full translation table in `USAGE_GUIDE.md` §3C.

If you cannot find a way to add a custom connector, that is a ChatGPT plan or workspace-admin setting rather than anything on the Donyati side. Claude Code works on any plan as a fallback.

---

## Alternative: MCP-only install in Claude Code (no plugin)

If you want the MCP tools in Claude Code without the slash command shortcuts:

```bash
claude mcp add --transport http expert-agents \
  https://expert-agents.donyati.com/api/mcp \
  --header "Authorization: Bearer $DONYATI_API_KEY"
```

You'll get every tool the connector serves — just no `/donyati-*` slash commands:

- **Experts:** `consult`, `compare`, `summarize`, `review_document`, `review_sow`, `generate_scoping_questions`
- **Knowledge:** `search_knowledge`, `search_accelerators`, `search_client_references`
- **Client knowledge:** `search_client_knowledge`, `add_client_knowledge`, `update_client_knowledge`, `list_client_documents`, `ingest_client_document`, `get_client_briefing`
- **Clients & projects:** `list_organizations`, `create_organization`, `list_projects`, `create_engagement`
- **Deliverables:** `list_deliverables`, `generate_deliverable`, `render_document`, `export_deliverable_workbook`
- **Share links (Assessment Kit permission):** `revoke_share_links`, `create_collection_link`, `revoke_collection_link`
- **read.ai:** `connect_readai`, `list_my_readai_meetings`, `ingest_readai_meeting`
- **Roster & setup:** `list_agents`, `list_platforms`, `whoami`

Those are the tools every role is sent. Sales also gets recommendations, RFP answers and POC
tracking; delivery also gets engagement lifecycle, assessments, vendor demo scoring and the
client portal; contributors get the library submission tools; admins and developers get
everything. A `dea_*` key is sent every tool its scopes allow. The live list is whatever
`tools/list` returns for you, so this page does not count them.

A tool that exists only on `dev` reaches plugin and connector users after the next promotion
to `main`.

---

## Updating the plugin

To pull the latest version of the plugin from the marketplace:

```
/plugin marketplace update donyati-plugins
/plugin install donyati-expert-agents@donyati-plugins
```

Then restart Claude Code. A plain `/reload-plugins` does **not** fetch from the marketplace — you must re-run the `install` command to get the latest version.

---

## Roles & permissions

Client access is **deny by default**. Everyone sees Donyati's shared platform knowledge, but a client organization or engagement appears only once an admin has granted it to you. Until then client searches, briefings and project lists come back empty, which is expected rather than a broken connection. Admins and the all-client roles (System Admin, Knowledge Manager, All Clients) see every client. A service key (`dea_*`) sees only the organizations it was issued for, and a key with no organization grant sees no client data. To get a client added, ask an Expert Agents admin.

If you ingest content via the plugin, it will be stamped with your owner email so admins can attribute submissions in the Review Queue.

**Usage is logged.** Every tool call records the tool name, response time, and outcome, attributed to your key's owner email (Claude Code) or your signed-in Microsoft 365 account (Desktop / web). For the expert-agent commands the question you asked is also stored (first 2,000 characters) with your email, model, and token counts — the answer is not. Donyati admins use this for adoption and cost reporting. See USAGE_GUIDE.md §2 "What gets logged".

A per-caller rate limit applies (60 req/min per server instance; connecting and listing tools are exempt). Exceeding it returns an explicit "rate limit exceeded" response with a retry delay rather than a silent failure.

---

## Admin links (Donyati admins only)

- **API keys**: https://expert-agents.donyati.com/admin/api-keys
- **API usage** (per-user, per-key, per-endpoint stats): https://expert-agents.donyati.com/admin/api-usage
- **Web app**: https://expert-agents.donyati.com

---

## Releasing a new plugin version (maintainers)

The marketplace installs from the **public repo `github.com/Donyati/donyati-plugins`** (branch
`main`, subdir `donyati-expert-agents-plugin/`) — NOT from Azure DevOps and NOT from this
internal repo. The standard ship flow pushes Azure only, so a plugin release is not live to
users until the public repo is synced:

1. Bump `plugin.json` version + update `CHANGELOG.md`.
2. Ship to dev/main via the normal Azure flow.
3. **Run `ORG=Donyati tools/sync-plugin-public.sh`** — copies the plugin into `Donyati/donyati-plugins` and pushes. This is the actual publish step.
4. Users pull it with `/plugin marketplace update donyati-plugins` + re-install.

---

## Need help?

- Stuck on setup? → see `USAGE_GUIDE.md` for the full walkthrough with troubleshooting
- Want ready-made prompts? → see `PROMPT_TEMPLATES.md` for copy-paste templates (Desktop + Code)
- Bug or feature request? → ping Matt
