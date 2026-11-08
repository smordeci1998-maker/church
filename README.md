# Church Livestream Metadata

A tagged, modular content library for adding variety to the church's automatically generated YouTube and Facebook livestream titles and descriptions.

## Goal

Improve metadata variety **without redesigning or changing the existing streaming automation**.

The existing OBS, YouTube, and Facebook setup should continue working exactly as it does today. This repository is a content library and a narrow Claude Code handoff for the existing title/description assembly step.

## What's here

- `metadata-library.json` — modular title components, tagged description sections, optional service-specific blocks, seasonal overlays, permanent footer tokens, and Apostolic Pentecostal Oneness doctrine guardrails.

## Claude Code handoff

Inspect this repository and the existing church livestream automation project, then integrate the library in the narrowest possible way.

### Scope — important

- Change **only** how the existing title and description strings are selected and assembled.
- Do not change OBS configuration, stream scheduling, broadcast creation, YouTube/Facebook publishing, authentication, API scopes, deployment, or any other part of the working automation.
- Do not introduce a new service, database, spreadsheet, manual form, or AI dependency.
- Reuse the project's existing language, runtime, configuration, persistence, and publishing code.
- If the existing automation lives in another repository, make the smallest compatible integration there; this repository remains the content source / handoff.

### Content model

- Titles are assembled from tagged components, including a lead-in, service line, optional sermon-title pattern, and optional date treatment.
- Descriptions are assembled from four independently selected sections: opening, invitation, encouragement, and closing. Each section has 20 options, and every option carries `backgroundIdeas` and `serviceTypes` tags.
- Optional service-specific blocks can include the exact sermon title, pastor/speaker name, Scripture reference, and a known service type.
- Every component's tags are selection metadata. They help narrow choices when reliable service context exists; they do not authorize the system to invent facts or doctrine.
- General-purpose copy must remain available when service context is missing.

### Trusted service context

Use only service information already available from a trusted source in the current automation. The library supports these optional fields:

- `serviceType` — a known configured service category.
- `backgroundIdeas` — known topics/tags for this particular service.
- `pastorName` — exact supplied pastor or speaker name.
- `sermonTitle` — exact supplied sermon title.
- `scriptureReference` — exact supplied Scripture reference.

Do not add a manual form or require new data entry. If the existing workflow does not know one of these values, leave it unset and use general copy. Never guess.

### Doctrine — critical

This church is **Apostolic Pentecostal (Oneness)**. All selected and assembled wording must respect the doctrine profile in `metadata-library.json`.

- Affirm one God. Do not introduce Trinitarian wording that describes God as three distinct or co-equal persons.
- Do not describe the Holy Spirit as "the third person of the Trinity", use "God the Son" as a separate divine person, or use similar formulations that conflict with Oneness belief.
- Do not add detailed doctrinal claims, salvation formulas, baptism instructions, or teachings about tongues/holiness unless the church has supplied and approved that exact wording.
- Use neutral, broadly compatible language when a doctrinal detail is not necessary.
- Apply these guardrails to every title, description section, seasonal overlay, optional block, and generated transition. Tags do not override doctrine.
- If the church later supplies its exact statement of faith or approved doctrinal wording, treat that as the authority for more specific content.

### Implementation

1. Load and validate `metadata-library.json`. If missing or invalid, fail safely to the current title/description templates.
2. At the exact point where the current automation creates title and description strings, select and assemble components from the library.
3. When trusted `serviceType` or `backgroundIdeas` are present, prefer matching tagged components and keep general entries eligible as fallback. Do not force a match if none is suitable.
4. Include sermon, pastor/speaker, Scripture, or service-type blocks only when the corresponding trusted value exists. Use supplied names, titles, and references exactly.
5. Rotate deterministically by service date or existing broadcast ID so retries produce identical metadata.
6. Use existing persistence, if present, to avoid recent repeats. Do not add a database just for rotation.
7. Apply seasonal overlays only when the service date truly matches. Calculate movable dates correctly.
8. Fill only tokens whose values are already known. Remove unresolved tokens and empty lines cleanly.
9. Preserve existing church information and links. Do not invent church name, location, website, or giving URL.
10. Enforce YouTube's 100-character title limit. Prefer dropping optional date/service suffixes before truncating meaningful supplied sermon titles.
11. Preserve all current publishing behavior and platform handling.
12. Add tests for tag matching/fallback, optional service fields, doctrine guardrails, rotation, seasonal boundaries, missing configuration, and title length.

### Acceptance checks

- Existing stream creation and publishing behavior is unchanged.
- A given broadcast produces the same title and description on retry.
- Different broadcasts show sensible variety and avoid recent repeats where practical.
- Known service tags narrow selection appropriately; unknown context uses general copy.
- Pastor and sermon title appear only when provided by trusted data.
- No fabricated service details or unresolved tokens appear.
- No Trinitarian or other doctrine-conflicting wording is introduced.
- Seasonal wording appears only on the correct dates.
- Titles never exceed 100 characters.
- Existing church links and factual details are preserved.

## Configuration notes

Optional tokens include `{{churchName}}`, `{{website}}`, `{{givingUrl}}`, `{{location}}`, `{{pastorName}}`, `{{sermonTitle}}`, `{{scriptureReference}}`, and `{{serviceTypeLabel}}`. Resolve them only from trusted data already present. Unset values should be omitted cleanly.

## Suggested first step for Claude

Map the existing code path that builds the title/description and identify what trusted service context is already available. Then implement the smallest possible replacement at that point. Do not refactor the rest of the streaming workflow.
