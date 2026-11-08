# Church Livestream Metadata

A small content library for adding variety to the church's automatically generated YouTube and Facebook livestream titles and descriptions.

## Goal

Improve the wording and variety of livestream metadata **without redesigning or changing the existing streaming automation**.

The existing OBS, YouTube, and Facebook setup should continue working exactly as it does today. This repository adds approved copy and a handoff for Claude to integrate it into the current title/description generation step.

## What's here

- `metadata-library.json` — title styles, description openers and closers, seasonal overlays, footer tokens, and accuracy rules.

## Claude Code handoff

Please inspect this repository and the existing church livestream automation project, then implement the metadata library in the narrowest possible way.

### Scope — important

- Change **only** how the existing title and description strings are selected and assembled.
- Do not change OBS configuration, stream scheduling, broadcast creation, YouTube/Facebook publishing, authentication, API scopes, deployment, or any other part of the working automation.
- Do not introduce a new service, database, spreadsheet, manual form, or AI dependency.
- Reuse the project's existing language, runtime, configuration, persistence, and publishing code.
- If the existing automation lives in another repository, make the smallest compatible integration there; this repository remains the content source / handoff.

### Implementation

1. Read `metadata-library.json` and validate its structure at startup or load time. Fail safely to the current title/description templates if the file is missing or invalid.
2. At the exact point where the current automation creates its title and description, select a title style and description opener/closer from this library. Keep the current date source and formatting conventions.
3. Rotate styles with a deterministic selection based on the service date (or existing broadcast ID), so a retry for the same broadcast produces the same metadata rather than a different title.
4. Use the existing persistence mechanism, if one exists, to remember recent title template IDs and description IDs. Avoid repeating a title style/template from the last 8 broadcasts and an opener/closer combination from the last 4 where practical. If no persistence exists, use a deterministic date-based rotation rather than adding a new database.
5. Apply seasonal overlays only when the service date truly matches the rule. Calculate movable dates (Easter, Ash Wednesday, Pentecost, Advent) correctly for the service year. Do not apply generic holiday language merely because a date is in the same month.
6. Fill only tokens whose values are already known from existing trusted configuration/data. Remove unresolved tokens and their empty lines cleanly.
7. Preserve the church's existing permanent links and factual information. Add the configured church name, location, website, and giving link only when those values already exist; do not invent placeholders in published output.
8. Enforce YouTube's 100-character title limit. Keep descriptions clean and reasonably concise.
9. Keep platform publishing behavior unchanged. If YouTube and Facebook currently receive the same title/description, preserve that behavior unless the existing code already has platform-specific formatting.
10. Add a preview/test path using the project's existing conventions if one is easy to add, but do not add a new UI or require manual input in normal operation.

### Accuracy and style rules

- Never invent sermon titles, speakers, Scripture references, service types, event details, church details, or links.
- Do not claim a service is communion, youth, guest-speaker, Easter, or Christmas unless that is known from an existing trusted source or the calendar rule explicitly applies.
- Keep the tone warm, welcoming, clear, and church-appropriate.
- Avoid repetitive filler, excessive punctuation, emojis, and hashtags by default.
- Use the current date/service date, not the machine's arbitrary local date, when a scheduled broadcast already has a service date.
- Keep the current fixed templates as a safe fallback.

### Acceptance checks

- Existing stream creation and publishing behavior is unchanged.
- A given broadcast produces the same title and description on retry.
- Different service dates produce sensible variation over time.
- Seasonal wording appears only on the correct dates.
- Unknown tokens never appear in published metadata.
- Titles never exceed 100 characters.
- Existing church links and factual details are preserved.
- Tests cover rotation, repeat avoidance, seasonal boundaries, missing configuration, fallback behavior, and title length.

## Configuration notes

The JSON library uses optional tokens such as `{{churchName}}`, `{{website}}`, `{{givingUrl}}`, and `{{location}}`. These should resolve only from configuration already present in the current system. Unset values should simply be omitted.

## Suggested first step for Claude

Before editing, map the existing code path that builds the title/description and identify where its current values come from. Then implement the smallest possible replacement at that point. Do not refactor the rest of the streaming workflow.
