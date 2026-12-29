---
name: donyati-summarize
description: Summarize documents with Donyati platform domain expertise — proposals, SOWs, assessments, reports, meeting notes
---

# /donyati-summarize — Document Summarization

Use the `summarize` MCP tool from the `expert-agents` server to summarize documents with platform-specific domain expertise.

## Usage

```
/donyati-summarize <paste or reference document content>
```

## Options

- **content_type**: `proposal`, `sow`, `assessment`, `report`, `general`
- **platform**: Platform slug for domain context (e.g., `oracle-epm`, `anaplan`, `snowflake`)
- **output**: `executive_summary`, `key_points`, `action_items`, `full`

## Examples

```
/donyati-summarize [paste SOW content] — content_type: sow, output: executive_summary
/donyati-summarize [meeting notes] — output: action_items
/donyati-summarize [assessment report] — platform: oracle-epm, output: full
```

## Output

- **Summary** — Main summary in the requested format
- **Key Points** — 5-10 bullet points
- **Platform Insights** — Technology-specific observations and recommendations

## Summarizing a document already stored for a client

If the document is already in Expert Agents (uploaded on the web, or ingested earlier), do not
paste it. Call `list_client_documents` with the `organizationId` (and `projectId`), take the
document's `contentId`, and call `summarize` with `contentId` and `organizationId` instead of
`content`. The server reads the stored text, after checking you can reach that client and
project. Pass exactly one of `content` or `contentId`.

## Summarizing for a specific client

To have the summary written with the engagement in mind:

1. Call `list_organizations` (or run `/donyati-clients`) and take the `organizationId`.
2. Optionally call `list_projects` for that org and take the `projectId`.
3. Pass `organizationId` (and `projectId`) to `summarize`.

The summarizer sees the client's **confirmed** knowledge only — a summary is routinely pasted
in front of the client. Never guess an id; the tool refuses an organization you are not
granted.

```
/donyati-summarize [paste status report] — client: Acme Manufacturing, project: FCC Phase 2
```
