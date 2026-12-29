---
name: donyati-deliverables
description: List and generate Donyati deliverables for a client (RFP/proposal decks, executive summaries, client briefings), or render content written in chat as a branded deck, HTML presentation, animated story, Word document, Excel workbook, PDF report or diagram, returned as links.
---

# /donyati-deliverables — Generate a Deliverable

See what the connector can produce for a client and generate it, or brand content you
wrote with `render_document`.

## Which tool

- **The content comes from what Donyati holds about the client** (briefing, executive
  summary, RFP deck, requirements): `generate_deliverable`, below.
- **You wrote the content, or want Claude to write it in this chat**: `render_document`.
  No AI runs on the server; the Donyati engines lay out what you supply. Never build an
  unbranded deck or page by hand when this can brand it.

## Usage

```
/donyati-deliverables [client] [slug]
```

## How it works

1. (If a client is named) resolve it with `list_organizations`, and `list_projects` for the project.
2. Call `list_deliverables` to see the options.
3. Call `generate_deliverable` with the chosen slug, organizationId, and (when needed) projectId.
4. You get back a link — a web deck (`/presentations/{id}`) or a download URL.

## What you can generate today

| Slug | Output |
|---|---|
| `rfp` | RFP / proposal deck (PowerPoint download) — requires a project. Standard layout by default; pass `deck_style: designed` for designed slides |
| `executive-summary` | Executive summary web deck |
| `client-briefing` | Client briefing web deck |
| `assessment-summary` | Assessment synthesis web deck |
| `custom-summary` | Free-form deck from a prompt |
| `requirements` | Requirements document (Word) — requires a project |
| `data-source-inventory` | Data source inventory (Word) — requires a project |
| `response-repository` | Org-wide Q&A index from prior proposals (Word) |
| `swimlane` | Assessment Kit: process swimlane — Interactive HTML (viewer / download / share link) |
| `roadmap` | Assessment Kit: technology roadmap — Interactive HTML (viewer / download / share link) |
| `architecture-diagram` | Assessment Kit: architecture diagram — Interactive HTML (viewer / download / share link) |

The last three are the **Assessment Kit**. They are listed only for a person who holds the Assessment Kit permission, on a client that has the kit switched on; everyone else is not shown them and is not sent the tools that publish or share.

Web decks open in the interactive presentation viewer (`/presentations/{id}`); Word documents download via a sign-in-protected link. The Assessment Kit slugs need an authored `spec` — call `list_deliverables` with the slug for the authoring guide, or use `/donyati-interactive` for the full authoring flow.

## Rendering your own content (`render_document`)

| `format` | Use for | Returns |
|---|---|---|
| `pptx` | A deck. Designed slides by default; `deck_style: standard` for the classic layout | Download link (about 60 minutes) |
| `docx` | Report, memo, assessment, proposal. Optional `audience`: client, internal, confidential | Download link |
| `xlsx` | Estimate, tracker, matrix, any table to edit | Download link |
| `pdf` | A multi-page report to read rather than edit: cover, sections, tables, figures, charts, page numbers. Takes no images | Download link |
| `html` | The same designed deck as an HTML presentation, in one self-contained file. Takes exactly the `pptx` content, so one spec gives both. Use it for an "HTML presentation" or "HTML deck" | Download link |
| `story` | An animated, presenter-led story in one HTML file: a camera that travels a road, a building or a map, stock animations, designed layout scenes and presenter notes per click. Use it for an animated, walk-through, cinematic or presenter-led presentation; pair it with a `pptx` twin | Download link |
| `diagram` | One diagram as a PNG picture, from Mermaid text, D2 text or a designed archetype. `/donyati-diagram` walks through it | Download link |

1. Call `list_deliverables` with `slug` set to the format for its authoring guide and a
   worked example. Follow it: it describes the engine on the server.
2. Call `render_document` with `format`, `title` and `content`. For `html` the content is
   the deck spec, the same one `pptx` takes; never a page of your own HTML.
3. `organizationId` (and `projectId`) is optional for every format: it stores the file with
   that client. Without it the file goes to your own storage.
4. If the reply names a slide, block or field, fix it and call again. Each call makes a new
   file.

Every format is a file behind a download link (about 60 minutes). Nothing `render_document`
makes is hosted, published or shared. To share an HTML presentation or story, send the file
(Teams or OneDrive; some mail systems block .html attachments, so send the PowerPoint by
email). Hosted pages with share links are the Assessment Kit (`/donyati-interactive`), which
needs its own permission.

Content may not name files, URLs or image prompts; use the icons the guide lists. For a
slide the layout archetypes cannot draw (a pattern diagram, a comparison board), write a
`custom` slide in HTML and CSS: call `list_deliverables` with slug `pptx-custom` for its
rules. No script runs and nothing loads from outside, so draw connectors as inline SVG. Every format needs Deliverables (View) only.

### Stories

Write a story as a talk, not as slides: set `"style": "cinematic"`, pick the `world` that fits
the argument (a journey for a sequence, a building for layers, a map for places, none for a
deck of layouts), name the stages, and give each scene per-click notes, a speaker and its
minutes. For a product profile, problem and answer pairs, columns, a portfolio grid, personas,
a landing map, goals, a diagram or a glossary, use a layout scene: call `list_deliverables`
with slug `story-layouts` for the fields. Open and close the deck on a `cover` layout scene,
which shows the Donyati logo. When the talk is a capability overview, a CFO pitch, a project
kickoff, a status review or a product walk-through, start from its story format: call
`list_deliverables` with slug `story-formats`, then slug `story-format-<name>` for the starter
spec, and replace every placeholder word and figure. A Donyati product's logo goes on a profile or a
portfolio item as `"logo": "product:<slug>"`; the Donyati logo is already on every scene. The
user's own pictures (an architecture picture, a screenshot, a client or partner logo) go in a
diagram scene's `image` or a `logo` as `"picture:<name>"`: `list_pictures` gives the names, and
a picture that is not listed is one the user uploads on the Pictures page of Expert Agents
first, because a chat cannot send a file. Do
not write the page yourself: the engine fixes the logo, fonts and colours.

## Grounding a summary deck in an industry

The four summary slugs (`executive-summary`, `client-briefing`, `assessment-summary`,
`custom-summary`) take an optional `industry`, which pulls in that industry expert's curated
knowledge — terminology, standard metrics, the structure a reader in that industry expects:

`insurance` · `manufacturing` · `financial-services` · `healthcare` · `energy-utilities` ·
`retail` · `consumer-products-goods` · `life-sciences` · `high-tech` ·
`transportation-logistics` · `wholesale-distribution` · `communication-media-entertainment` ·
`engineering-construction` · `higher-ed` · `public-sector` · `professional-services`

Omit it to use the client's own industry when the platform has one recorded; pass `none` to
turn it off. The industry corpus is background only — it never overrides the client's source
content, and nothing in it is stated as a fact about the client.

## Examples

```
/donyati-deliverables Acme
/donyati-deliverables Meridian rfp
/donyati-deliverables Northwind client-briefing   (grounded in manufacturing)
```

```
/donyati-deliverables   then: "turn these notes into a designed deck"   (render_document, pptx)
/donyati-deliverables   then: "make an animated walk-through of our close services for a CFO"   (render_document, story)
```

For the full RFP flow use `/donyati-rfp-response`.
