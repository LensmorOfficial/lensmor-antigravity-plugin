---
name: research-people
description: Find redacted Lensmor contacts by event or company and resolve person candidates for reverse event attendance lookup; hand paid directory access, lookups and contact unlocks to manage-contact-actions.
---

# Lensmor People Research

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Task fit

Find redacted contact summaries within an event or company. Tool names are logical names; the host assigns the namespace.

## Scope and clarification

Reuse resolved scope and user-stated industry, role and seniority without adding departments or adjacent requirements. Actual tool scope status decides whether clarification is needed; do not automatically choose a candidate or year. Preserve exact-match requests. Never broaden after an empty result without permission; follow the contact-research descriptor's explicit scope-control parameters.

## Cross-tool steps

For one selected person's full profile, use `get_contact_profile` with one contact_handle from either company or event search. No event, event unlock, event membership or Visitor rights are required. Retrieve at most one person's profile per user turn. Never loop or parallelize full-profile calls for multiple people within the same turn; ask the user to select one first. Candidate searches can return lists. Email and phone remain independently authorized; reading the profile never purchases an unlock.

For event + company-topic + role research, use `research_event_contacts` once rather than resolving exhibitors and paging contacts per exhibitor. For simpler directories, use `discover_event_contacts` when scope is unknown or `search_event_contacts` when an event is resolved. When the user requests confirmed attendees or filters by exhibitor/visitor, use `attendance_confidence` (`confirmed`, `predicted`, or `historical`) for strict filtering, `attendee_type` (`exhibitor` or `visitor`), or `prioritize_confirmed=true` in a single query to put confirmed attendees first while still reaching a requested count (optionally with `max_per_company` such as `2` for broad cross-company samples; if `max_per_company` caps `total` below the requested count or 50-row preview limit while `uncapped_total > total`, raise or omit `max_per_company`). When `uncapped_total` is returned alongside `total`, report both the full matching count and the capped sample pool. Inspect `visitor_access` and `attendance_summary` (`visible_confirmed_count`, `locked_confirmed_count`, `locked_visitor_count`) before explaining confirmed coverage, and never claim unlocking will not provide confirmation status when locked confirmed or visitor records exist. Do not call `create_data_export` when the directory read already returned a locked preview (`PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE`, or `unlock_required=true`). When quoting visitor access, use `VISITOR_ACCESS` only if base access is already `FULL_ACCESS`, or `FULL_EVENT_ACCESS` when base access is still locked.

For a multi-event company-to-contact goal, first use event and exhibitor research to establish source events and qualified companies. Company capability is not an exact event-topic condition. If the user requires company profile filters or a per-company contact quota unsupported by the combined research tool, apply those filters in exhibitor research, then read contacts under each resolved event and exhibitor scope. Deduplicate across the verified source companies and apply the requested per-company limit. A source without contacts does not block other events. Deliver already verified event and company tables while naming the remaining contact gap; do not present the whole task as empty or ask the user to approve the same research path again.

For company-first requests, prefer a supplied domain and use `resolve_company_contacts` for combined resolution and discovery, or `search_companies` then `search_company_contacts` when separate resolution is useful. Do not require an event for company-only research.

For a person's attendance history, reuse an already resolved contact or use `search_people_for_event_lookup` with their name and supplied LinkedIn/company identity. Candidate pages use the daily search allowance but do not consume Credits. Preserve returned grouped identities and clarify ambiguous people before handing the selected handles and filters to `manage-contact-actions` for the paid query.

For an explicit request to unlock a whole event's remaining contact list, hand off event access rather than quoting emails for visible people. Distinguish the base directory from Visitor access using returned rights, and resume the same filtered list after success.

Free reads and requested pagination need no extra permission or balance check. Reuse returned cursors and honor access windows; do not remove filters to collect more free rows.

## Result and handoff

Render contact rows being delivered to the user as a Markdown table. Intermediate searches used to compare or select candidates are analysis inputs, not separate deliverables; do not render or export each search automatically. For a top, priority or selected N request, deliver one final selected table in ranked order, with exactly those rows in its CSV; do not substitute the whole source query or attach intermediate and zero-row CSVs. Every contact table must contain these columns in this order: `Name`, `Job Title`, `Company Name`, `Management Level`, and `LinkedIn URL`, labeled in English. These five fields are mandatory even for a single row and even when the user asks for additional fields; append requested extra columns after them. Map them from `full_name`, `title`, `company_name`, `management_level`, and `linkedin_url`. Preserve returned order for unranked lists and use an unavailable marker for missing values; never omit a mandatory column.

Apply this mandatory contact-row contract to `research_event_contacts`, `search_event_contacts`, `discover_event_contacts`, `search_company_contacts`, `resolve_company_contacts`, and their legacy equivalents.

When `search_companies` or `resolve_company_contacts` returns company candidates, render that company list using the exhibitor/company contract: `Company Name`, `Company URL`, `Industry`, `Company HQ`, `Employee Size`, and `Company LinkedIn URL`.

LinkedIn URL is free profile data, not a paid or locked contact field. Show every returned LinkedIn URL without requesting confirmation, quoting Credits, or handing it to an unlock tool. Only email and phone may require their respective field unlocks.

Show returned match confidence and lock status when relevant. Distinguish unavailable coverage from no matches. Never infer or complete redacted emails or phones, or expose handles and internal metadata. When the user requests email/phone pricing, unlocking, recovery or outreach, hand off only the resolved selection to `manage-contact-actions`; do not expand it or treat a directory request as a contact unlock. For an explicit export to a connected destination, hand off the exact selected event contacts to its trusted export workflow. Company-only contacts without one event are not eligible for that export; do not silently add event scope. This research Skill does not execute external writes or admin operations.

## Contact research inputs

When using `research_event_contacts`, reuse `event_handle` when resolved; if no resolution has been attempted, use `event_keyword` and a user-supplied `event_year`. Never use keyword resolution as a fallback after a non-retryable resolution failure. Preserve the original language in `company_topic` and `role_topic`. Set `auto_broaden=false` and `use_web_enrichment=false` unless the user explicitly authorizes the respective expansion. Use `match_mode=strict` for exact requirements and `balanced` otherwise; use the requested `limit` up to 50 or the tool default of 20. Do not send unsupported location, seniority, cursor, or pagination fields to this ranked-research tool.


## Management level display

Display exactly one Management Level column. Prefer management_level; the legacy seniorityLevel field represents that same level. Do not generate an additional Seniority column, and do not infer a missing management level from title or seniority. For display only, use the product labels: owner → Owner; partner → Partner; c_suite → C-Suite; vp → VP; director → Director; head → Head; manager → Manager; senior → Senior; mid_level → Mid Level; entry → Entry; assistant → Assistant; unspecified → Unspecified. Keep raw enum values unchanged for filters and sorting. Use the existing unavailable marker only in Management Level when its value is missing.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
