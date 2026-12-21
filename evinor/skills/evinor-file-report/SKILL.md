---
name: evinor-file-report
description: File a first-hand structured event report to Evinor — for example, an outage, breach, or other incident the user's own organization experienced or is reporting on behalf of an entity. Use only when the user explicitly asks to submit or file a report to Evinor. Requires the Evinor MCP server from this plugin.
---

# Filing a report to Evinor

A report is **published under the API key owner's name**. Treat filing one like sending an
email on the user's behalf: never file without an explicit request and a final confirmation.

## Tools

- `list_event_types` — the event types a report can be filed against, with each role's code
  and expected type.
- `list_reporting_grants` — the `grant_id` values the account may file under (for reporting
  on behalf of an entity).
- `get_entity_by_identifier` — the entity holding a SEC CIK, UK company number or LEI.
- `get_entities_by_domain` — the entities whose website is on a domain. `domain` takes a full
  URL or a bare host; it is reduced to the registrable domain (`https://www.acme.com/about` →
  `acme.com`). Returns up to 10 candidates, because several organizations can share a domain.
- `search_entities` — entities whose name contains a string (unranked substring match).
- `submit_report` — files the report.
- `list_reports`, `get_report` — the reports the account has already filed. Free; need
  `REPORTS_READ`.

The three entity tools are free and need the `REPORTS_READ` scope on the API key.

## Steps

1. Call `list_event_types` and pick the type that matches what the user described. If none
   fits, say so instead of forcing a close match.
2. Fill each role from what the user told you, in the role's expected type (amounts as numbers
   with a unit, dates as ISO 8601). Ask for missing required values; never invent them.
   A `NAMED_ENTITY` role takes an entity `id`. Resolve it this way:
   - If the user gave a SEC CIK, UK company number or LEI, call `get_entity_by_identifier`
     first. A ticker is not an identifier scheme: use name search for it.
   - If the user gave the organization's website or domain, call `get_entities_by_domain` with
     it. An IP address, `localhost`, or the host of a shared platform or of a profile, news or
     data site (such as `github.com`) is rejected as invalid; an empty `data` list means no
     entity has a website on that domain. In either case fall back to name search.
   - Otherwise call `search_entities` with the most specific name and a high `limit` (for
     example `100`). Results are not ranked, so page with `starting_after` set to `next_cursor`
     until `has_more` is `false`, at most 3 pages; past that, ask for a more specific name.
   - Use a result only if exactly one plausibly matches by `name` and `type` (and, for a domain
     lookup, `website`), and show its
     `name` and `type` in the step 5 confirmation. Otherwise show the candidates and let the
     user choose. Never pick an entity for the user.
3. If the user is reporting on behalf of an organization, call `list_reporting_grants` and use
   the matching `grant_id`. If there is none, tell the user rather than filing without it.
4. Call `list_reports` and check the account has not already filed the same report. Every
   `submit_report` call files a new report, including a retry after an error or timeout, so check
   here before filing again rather than retrying blindly.
5. Show the user the complete report — event type, every role value, and the grant if any — and
   ask for confirmation.
6. Only after a clear yes, call `submit_report`, then give the user the returned report id.
