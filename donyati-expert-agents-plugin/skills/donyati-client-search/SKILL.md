---
name: donyati-client-search
description: Search a client or project's confirmed knowledge base — facts, decisions, stakeholders, and context captured from meetings and documents. For Sales, Presales, and Customer Success prep.
---

# /donyati-client-search — Search Client Knowledge

Search what Donyati already knows about a client or a specific project.

## Usage

```
/donyati-client-search <client> <what to search for>
```

## How it works

1. Resolve the client with the `list_organizations` tool to get its `organizationId`.
2. (Optional) Resolve a project with `list_projects` to get a `projectId`.
3. Call the `search_client_knowledge` tool with that `organizationId` (and `projectId`) and your query.
4. Summarize the matching items, citing each.

## Your own drafts

Facts you added with `/donyati-add-knowledge` and insights from documents you uploaded are drafts
until someone confirms them, so a normal search does not return them. Pass
`includeMyDrafts: true` to see yours as well. Each comes back marked
**DRAFT, awaiting review**; say so whenever you use one. You only ever see your own drafts,
never a colleague's, and the option needs your personal sign-in rather than an API key.

Every item shows its knowledge id (`id N`). To correct or delete one, call
`update_client_knowledge` with that id.

## Examples

```
/donyati-client-search Northwind close timeline
/donyati-client-search Meridian who are the key stakeholders
/donyati-client-search Northwind — project: FCC Implementation — open risks
```

## DDO projects

If the client's project is run in Discovery to Delivery (DDO), pick it from `/donyati-projects` (it is marked *managed in DDO*) and pass its `projectId`. Approved DDO artifacts and uploaded documents are already in the knowledge base; you do not need to re-upload them. If a search returns nothing for a DDO project you are on in DDO, ask an admin to check your Expert Agents access — DDO membership is mirrored, not shared.

## Output

Confirmed knowledge items (subject, detail, category, confidence, id), plus your own drafts when you asked for them. Use these as briefing material — they reflect Donyati's captured understanding of the client, not public marketing.
