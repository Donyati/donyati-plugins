---
name: donyati-diagram
description: Draw one Donyati-branded diagram as a picture (PNG) through the Expert Agents connector. Flowcharts, sequence and ER diagrams, architecture and integration pictures, layered stacks, pillars, roadmaps, hub and spoke, funnels, capability maps and comparisons. Use when the user asks for a diagram, flowchart, architecture picture or concept graphic on its own.
---

# /donyati-diagram — Draw a Diagram

Turn a description into one Donyati-branded picture with `render_document`, format
`diagram`. No AI runs on the server: you write the diagram, the Donyati engine draws it.
Never hand the user an unbranded diagram when this can draw it.

## Usage

```
/donyati-diagram [what it should show] [client]
```

## How it works

1. Call `list_deliverables` with `slug: "diagram"` for the authoring guide and examples.
   Follow it: it describes the engine on the server.
2. Pick the source by what the picture is (below), and tell the user which you chose.
3. Call `render_document` with `format: "diagram"`, a `title` and `content`.
4. Return the download link exactly as given (it lasts about 60 minutes).

## Which source

`content` holds exactly one of these:

| Source | Use for |
|---|---|
| `spec` (a designed archetype) | An executive concept graphic: `layers`, `pillars`, `journey` (roadmap or chain of steps), `hub_spoke`, `before_after`, `funnel`, `capability_map`, `comparison`. The default for anything a client sees on a slide |
| `d2` (D2 text) | An architecture or integration picture: systems, containers, labelled connections. Layout is automatic |
| `mermaid` (Mermaid text) | A flowchart with branches, a sequence, an ER, state or gantt diagram |

Never draw a straight chain of steps as a Mermaid flowchart for a slide: it comes out as a
thin strip. Use the `journey` archetype.

## Options

- `aspect`: `"16:9"` for a slide, or `"4:3"`, `"1:1"`, `"A4"`, `"A4-landscape"`. A drawing
  that cannot reach the ratio is centred on a canvas of that ratio, never stretched.
- `layout` (`elk` or `dagre`) and `sketch` (`true` for a hand-drawn look): `d2` only.
- `organizationId` (and `projectId`): optional, stores the picture with that client.

## What is refused

A diagram is a picture and loads nothing. The tool refuses URLs, file names, images and
icons, D2 imports, links, Mermaid `click` statements, and HTML tags other than `<br>`,
`<b>`, `<i>`, `<u>`, `<sub>` and `<sup>`. Archetype text is never shrunk to fit: an entry
that is too long is refused by name, so shorten it and call again.

## Related

- A diagram inside a deck or a Word document: a `diagram` slide or block in
  `render_document` format `pptx` or `docx` (`/donyati-deliverables`).
- An interactive process swimlane, roadmap or architecture diagram a client clicks through
  is the Assessment Kit (`/donyati-interactive`), which needs its own permission.

Use Oracle's current product names (FCC, Planning, ARC, EDM, Tax Reporting, NR, EPCM).
