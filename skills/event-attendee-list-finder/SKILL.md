---
name: event-attendee-list-finder
description: Find, filter, page through, or export people associated with one trade show in Lensmor by name, department, title, or seniority. Use for attendee lists, visitor lists, conference contact lists, or requests for more people from the same event. Do not use for meeting-value ranking, one-account buying committees, outreach writing, or claims that a returned contact physically attended.
---

# Event Attendee List Finder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Produce a usable Lensmor event-contact list for one identified event edition. A returned event-contact row proves only that Lensmor returned the person in that event scope. It does not by itself prove physical attendance, registration, speaking, sponsorship, booth presence, or meeting availability.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish scope

Obtain one event edition and any explicit person-name, department, title, seniority, attendee-type, attendance-confirmation, count, ordering, or output-format constraints. Preserve every filter and exclusion. Use `keyword` only for a real person name or one concise title term, `department` for a role family, `level` for an explicit seniority requirement, `attendee_type` for `exhibitor` or `visitor`, `attendance_confidence` (`confirmed`, `predicted`, or `historical`) when the user requires a strict attendance status, and `prioritize_confirmed=true` when the user wants to include as many confirmed attendees as possible while still reaching a target count (call once with `prioritize_confirmed=true`; do not run separate pre-probes for confirmed-only or visitor-only first). When sampling broadly across an event without a single-company filter (for example, 50–100 names with company names), set `max_per_company` (such as `2`) to keep company coverage diverse unless the user asks for all contacts at one company; if `max_per_company` caps `total` below the user's requested count (or below the 50-row preview limit) while `uncapped_total > total`, raise or omit `max_per_company` so you do not stop short of available rows or misstate the event scale. Do not combine several role families into one strict phrase.

If the user instead asks who is most worth meeting and supplies an ICP and meeting objective, use the meeting-list workflow rather than adding ranking here. If the user asks only for contact details at one named company, use company-contact research.

## Resolve the event

Reuse a resolved event handle from the conversation. Otherwise call `resolve_event` once with the user's event wording and year.

- Continue only for one resolved edition.
- For ambiguity, list the useful candidate editions and ask the minimum question needed to choose one. Do not query people yet.
- For no match, ask for the official event name, year, location, dates, or Lensmor link. Do not silently choose a different event or year.
- Set `recency_hint` only when the user explicitly says latest, next, or this year.

Never expose event handles.

## List and paginate

Call `search_event_contacts` with the resolved event handle and only the requested filters.

- Omit `limit` unless the user requested a count. The maximum page size is 50.
- Continue only with the exact returned `next_cursor` and unchanged filters.
- Stop at the requested count, when `has_more=false`, when no cursor remains, or when the accessible preview window ends.
- Deduplicate by contact handle, then LinkedIn URL, then normalized full name plus company.
- Do not switch tools, remove filters, or rerun synonyms to manufacture more free rows.

For a simple request where the event is not yet resolved, `discover_event_contacts` may combine event resolution and contact listing. Treat `SCOPE_AMBIGUOUS` and `NO_MATCHING_RESULTS` with the same stopping rules; never auto-pick an event candidate.

A timeout, service error, malformed response, or missing result is not a zero-result answer. Retry once with the same event, filters, and cursor only when `retryable: true`. Otherwise, or if the retry fails, tell the user that Lensmor could not complete the query. Narrow or relax filters only with the user's agreement.

## Access and paid continuation

Read the returned `access` object rather than checking balance or quoting merely to detect rights.

- `FULL_ACCESS`: continue through the requested accessible pages without repurchasing.
- `PREVIEW_COMPLETE_FOR_QUERY`: state that the free range fully covered this filtered query.
- `PREVIEW_RESULTS_TRUNCATED` or `PREVIEW_PAGE_INACCESSIBLE`: return the visible rows and explain that more matching contacts require access to this exact event.
- Missing access metadata: describe only the rows and pagination state actually returned.
- Check `visitor_access` and `attendance_summary` when returned: if `visitor_access=locked` and the user asked for confirmed attendees or visitors, report the exact `attendance_summary.locked_confirmed_count` and `attendance_summary.locked_visitor_count` behind Visitor access unlock, and distinguish the accessible exhibitor-side total from the locked visitor count. When `uncapped_total` is returned alongside `total` (because `max_per_company` was applied), report both clearly (the full matching count before company capping and the capped sample pool) so the user sees the true event scale. Never claim that unlocking will not provide confirmation status when `visitor_access=locked` or `locked_confirmed_count > 0`. Only say no confirmed attendees are recorded when `visitor_access` is `unlocked` or `unavailable` and both visible and locked confirmed counts are zero.

Do not quote or unlock merely because the user requested a large count. If the user explicitly asks to unlock the exact event's visitor directory or explicitly authorizes preparing that purchase, call `quote_event_access` with `access_kind=VISITOR_ACCESS` when base event access is already `FULL_ACCESS`, or `access_kind=FULL_EVENT_ACCESS` when base event access is still preview-only/locked (because Visitor access requires base Event access); present the quote and use `create_event_access_confirmation` for trusted approval. After approval, follow `get_event_access_result` as needed and resume the original contact query with unchanged filters. Never approve, retry an uncertain charge, or buy a different scope for the user.

## Output

Open with the resolved event, applied filters, and number displayed (including how many returned contacts are confirmed attendees when attendance status was requested). Return a table using available fields:

| Name | Job Title | Company Name | Management Level | LinkedIn URL | Contact-field state |
|---|---|---|---|---|---|

Keep the first five person columns in this order, in English, even when values are unavailable. Whenever the user asks for confirmed attendees or attendance status, append `Attendee Type` and `Attendance Status` columns (mapped from `attendee_type` and `attendance_confidence`) to both the table and any generated CSV. Never expose raw internal field names like `attendee_type`, `attendance_confidence`, or `visitor_access` in user-facing prose.

Show email only when the Tool returned it as authorized. Never infer locked email or phone data. End with one concise coverage statement distinguishing full access, query-complete preview, truncated preview, or unknown coverage. For zero results, explain the returned reason and ask before relaxing any filter. Do not include Tool names, handles, cursors, internal statuses, or validation language in the user-facing answer.

For a requested downloadable CSV or spreadsheet, do not call `create_data_export` when the directory read already returned `PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE`, or `unlock_required=true` (full-directory export refuses locked previews); instead explain that the visible rows can be downloaded directly from the table CSV action and full-directory export is available after unlocking event access. Otherwise use the host's file-generation capability only when available and include only returned authorized rows. For an explicit export to a connected CRM, Sheets or webhook destination, preserve the selected event contacts and hand off to `manage-contact-actions` for its trusted destination confirmation workflow. A download request does not authorize an external write or a contact unlock.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.


## Management level display

Display exactly one Management Level column. Prefer management_level; the legacy seniorityLevel field represents that same level. Do not generate an additional Seniority column, and do not infer a missing management level from title or seniority. For display only, use the product labels: owner → Owner; partner → Partner; c_suite → C-Suite; vp → VP; director → Director; head → Head; manager → Manager; senior → Senior; mid_level → Mid Level; entry → Entry; assistant → Assistant; unspecified → Unspecified. Keep raw enum values unchanged for filters and sorting. Use the existing unavailable marker only in Management Level when its value is missing.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
