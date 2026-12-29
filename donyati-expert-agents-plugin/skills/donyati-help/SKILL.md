---
name: donyati-help
description: Show every Donyati Expert Agents command available in this plugin, grouped by team
---

# /donyati-help — Plugin Command Reference

This plugin connects Claude to Donyati's Expert Agents platform (`expert-agents.donyati.com`) so you can ask experts, work with client knowledge, and review documents — from Claude Code **or** the Claude Desktop connector.

**New here?** Run `/donyati-start` for a guided walkthrough that routes you to the right command.

## Talk to experts (everyone)

| Command | What it does |
|---|---|
| `/donyati-ask <question>` | Ask any platform expert (auto-routes by keywords) |
| `/donyati-compare <topic>` | Multi-agent platform comparison with neutral synthesis |
| `/donyati-scope <platforms>` | Discovery and scoping questions for an engagement, grounded by each platform's expert |
| `/donyati-knowledge <query>` | Search the verified platform knowledge base |
| `/donyati-accelerators <query>` | Search delivery accelerators: reusable scripts, templates, workbooks, toolkits |
| `/donyati-client-agent <client> — <question>` | Ask a client's own published assistant as one of their users would (documents-only, persona-framed) |
| `/donyati-platforms` | List all platforms we cover |
| `/donyati-agents` | Full agent roster — platforms, industries, Donyati specialty agents |

> **Tip:** add `— industry: insurance` (or any slug from `/donyati-agents`) to `/donyati-ask` for an industry-framed answer — 16 verticals supported.

## Client & project knowledge (Sales / Presales / Delivery)

| Command | What it does |
|---|---|
| `/donyati-clients [filter]` | List client organizations |
| `/donyati-projects <client>` | List a client's projects/engagements |
| `/donyati-new-client <name>` | Create a new client organization |
| `/donyati-new-project <client> <name>` | Create a new project under a client |
| `/donyati-client-search <client> <query>` | Search a client/project's confirmed knowledge, and your own pending drafts |
| `/donyati-add-knowledge <client> <notes>` | Record new facts into a client/project. They are saved as drafts and become searchable once a reviewer confirms them |
| `/donyati-upload <client>` | Add a client document (RFP, transcript, notes) to a client/project |
| `/donyati-briefing <client> [project]` | Pull a client briefing before a meeting |

## Deliverables (Sales / Presales / Delivery)

| Command | What it does |
|---|---|
| `/donyati-deliverables [client]` | Generate a deliverable from client knowledge (RFP deck, summary decks, requirements, data source inventory, response repository), or render content you wrote as a Donyati-branded PowerPoint, HTML presentation, Word document, Excel workbook or story |
| `/donyati-diagram [what to show]` | Draw one Donyati-branded diagram as a picture: flow, architecture, layers, roadmap, comparison |
| `/donyati-rfp-response <client>` | Generate an RFP / proposal response deck (PowerPoint) |
| `/donyati-interactive <client>` | Assessment Kit: interactive process swimlane, roadmap, architecture diagram, domain estate. Needs the Assessment Kit permission |
| `/donyati-proposals <client>` | Answer an RFP or questionnaire question by question, with sources, then export to Word |
| `/donyati-pitch <client or product>` | Which Donyati products fit a client, or which clients to pitch a product to, with a pitch draft |

## Documents

| Command | What it does |
|---|---|
| `/donyati-summarize <content>` | Domain-aware document summarization |
| `/donyati-review <content>` | Critical expert review — findings, gaps, risks, recommendations |
| `/donyati-sow-review <content>` | Havagi CIO-style SOW/RFP audit before it goes to the client |

## Assessments & POCs (Delivery / Sales)

| Command | What it does |
|---|---|
| `/donyati-assessment <client>` | Draft a client assessment from what has been ingested |
| `/donyati-review-assessment` | Expert critique of an assessment template before it is published |
| `/donyati-demo-assessment <client>` | Score a vendor demo, with a transcript citation behind every score |
| `/donyati-poc` | List, start, and move proofs-of-concept through their stages |

## Contribute

| Command | What it does |
|---|---|
| `/donyati-contribute [type]` | Submit an accelerator, internal doc or case study for review, resubmit one sent back, or check your submissions |
| `/donyati-case-study` | Draft a case study locally (Claude Code only); submit it with `/donyati-contribute` |

## Admin

| Command | What it does |
|---|---|
| `/donyati-posture` | Cloud compliance posture — admins only |

## Setup & help

| Command | What it does |
|---|---|
| `/donyati-start` | Guided entry point that routes you to the right command |
| `/donyati-setup` | First-time setup (Claude Code) — verify your API key works |
| `/donyati-help` | This screen |

## Which commands you see

Through the Claude Desktop, claude.ai or ChatGPT connector you are sent the tools and commands
for your role: everyone gets experts, client knowledge and deliverables; sales adds
recommendations, RFP answers and POCs; delivery adds assessments, demo scoring and engagement
tools. If a command above is missing for you, your role does not include it — ask an admin.
Claude Code with a `dea_*` key gets everything the key's scopes allow.

## Two ways to use it

- **Claude Code (CLI):** install the plugin; you get these slash commands plus the MCP tools. Run `/donyati-setup` once with your `DONYATI_API_KEY`.
- **Claude Desktop:** add the custom connector (`https://expert-agents.donyati.com/api/mcp`) and sign in. The same commands appear as slash commands from the connector — no API key needed.
- **ChatGPT:** install the Donyati Expert Agents plugin from your workspace (or add the same URL as a custom MCP server) and sign in. ChatGPT does not show slash commands, so ask in plain English: "ask the Donyati Oracle expert…", "search Acme's Donyati knowledge for…".

## Need help?

- Web app: https://expert-agents.donyati.com
- Admin / request a key (Claude Code): https://expert-agents.donyati.com/admin/api-keys
- Usage stats (admins): https://expert-agents.donyati.com/admin/api-usage
