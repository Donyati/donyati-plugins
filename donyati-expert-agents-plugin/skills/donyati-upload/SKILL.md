---
name: donyati-upload
description: Add a client document (RFP, proposal, transcript, notes) to a client or project knowledge base. Mines structured insights and indexes them for search.
---

# /donyati-upload — Add a Client Document

Drop a client's document into their knowledge base. The pipeline extracts structured insights and makes them searchable.

## Usage

```
/donyati-upload <client>   (then paste or attach the document)
```

## How it works

1. Resolves the client with `list_organizations` (and a project with `list_projects` if you name one).
2. Calls the `ingest_client_document` tool with the document's text.
3. Reports how many knowledge items were extracted. They are saved as **drafts**: not
   searchable and not used in answers until someone with Clients (Manage) confirms them. You can
   see your own with `/donyati-client-search` and `includeMyDrafts: true`.

## Long documents: upload the file instead

Pasting makes the chat retype the whole document. For anything long, or when the original
layout matters, call `list_client_documents` for the client: its reply ends with the link to the
web page where you upload the file (Donyati sign-in, Clients Manage permission). Once uploaded,
`list_client_documents` shows its `contentId`, which `/donyati-summarize` and `/donyati-review`
accept in place of the text.

## Attaching a document to an assessment

`ingest_client_document` takes the same four lineage fields as `add_client_knowledge` and the
v1 ingest API — `engagementExternalId`, `assessmentRef`, `assessmentName` and `validAsOf`.
Supply them when the document is an assessment output, so its extracted insights attach to the
right engagement and assessment instead of landing loose at organization level.

## Examples

```
/donyati-upload Acme — project: RFP Response 2026   (attach the RFP PDF)
/donyati-upload Meridian   (paste the kickoff call transcript)
```

## Good to know

- **Text only:** pasted/attached text loses embedded images and complex table layout. For the original file, upload it on the web page `list_client_documents` links to.
- Works well for RFPs, proposals, meeting transcripts, emails, and notes.
