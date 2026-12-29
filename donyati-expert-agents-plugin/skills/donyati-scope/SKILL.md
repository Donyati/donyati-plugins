---
name: donyati-scope
description: Generate the discovery / scoping question set for an engagement — the Scoping Wizard. Each platform's expert agent is consulted first, so the questions are module-specific and grounded in Donyati knowledge and, when a client is named, in what we already know about that client.
---

# /donyati-scope — Scoping Questions

Use the `generate_scoping_questions` MCP tool from the `expert-agents` server.

## Usage

```
/donyati-scope <client> — <platforms> — <engagement type> — <modules>
```

## Examples

```
/donyati-scope Acme Corp — oracle-epm — migration — FCC, Planning from Hyperion 11.1
/donyati-scope — snowflake, informatica — integration — GL and sub-ledger feeds
/donyati-scope Fabrikam — oracle-erp, oracle-integration — implementation
```

## How it works

1. If a client is named, resolve it with `list_organizations` (and `list_projects` for a specific project) and pass `organizationId` / `projectId`. A named client grounds the questions in that client's confirmed knowledge and documents — the same scope rules as `consult`.
2. Ask, in one short question, for anything still missing that sharpens the set: industry, current systems, scale (entities, users, geographies), timeline, who will answer.
3. Call `generate_scoping_questions` with `platforms`, `engagementType`, `industry`, `modules` (as `platform:moduleId` ids where known) and `context`.
4. Each selected platform's expert agent is consulted first; a synthesis pass organises the answers into **Current State**, **Requirements**, **Technical Infrastructure**, **Project Logistics**, **Success Criteria**, and **Cross-Platform Integration** when more than one platform is in scope.
5. Present the result as returned, including the **Grounding** footer — it lists what the experts cited, and an uncited section is something to check before it goes in front of a client.

## Related

- `/donyati-ask` — one question to one expert
- `/donyati-clients` — find the client and its projects
- The web wizard at `/scope` does the same, saves runs under History, and exports them.
