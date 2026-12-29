---
name: donyati-pitch
description: Sales recommendations — which Donyati products fit a client, or which clients to pitch a product to (for example the EPM Support Agent), each with fit, confidence and quoted evidence, plus a one-page pitch draft. Use when someone asks what to sell a client, who to pitch a product to, or wants a pitch document.
---

# /donyati-pitch — Sales Recommendations and Pitch Drafts

Recommendations are AI-ranked leads, not facts. Each one is backed by quotes from the client's
profile; a match that cannot quote something specific about the client is never shown. Review
before contacting anyone.

## Usage

```
/donyati-pitch <client>            what should we sell this client?
/donyati-pitch product=<slug>      who should we pitch this product to?
```

## How it works

**For a client:**
1. `list_organizations` to find the client's `organizationId`.
2. `recommend_products` with that `organizationId`. Show product, fit, confidence and the quoted
   evidence for each.
3. None returned? Either the client has not been scanned (a scan runs from the client's
   Recommended products panel on the web) or its profile is too thin to judge. Say which, and
   suggest adding the client's systems, pain points and priorities.

**For a product (campaign):**
1. `find_clients_for_product` with `productSlug` shows the latest campaign and the clients
   recommended so far.
2. If no campaign has run, or the user wants fresh results, **ask first**, then call it again with
   `run: true`. A campaign scores every eligible client (a few minutes, up to 300 model calls) and
   needs the Sales Recommendations Manage permission.
3. Use `minConfidence` (for example 70) to show only the strongest leads.
4. `cancel_recommendation_run` with the run id (the `#N` in the reply) stops a campaign that was started
   by mistake. Matches already stored stay. Manage permission, a person sign-in, and a run you can see.

**Pitch draft:** `export_pitch` with the recommendation id gives a Word download link. The draft
uses only stored evidence and the product profile, names no other client, and carries a DRAFT
banner and internal notes to remove before sending.

**Reviewing:** `review_opportunity` approves, dismisses (reason required) or reopens a
recommendation. Dismissed matches do not return on later scans.

## Notes

- Only sellable products are ever recommended; internal tools and cost buckets never are.
- You see recommendations only for clients you can see in Expert Agents.
- The web page is **Sales Recommendations** (Knowledge menu, or the sales home), with the same
  data and a campaign workbook export.
