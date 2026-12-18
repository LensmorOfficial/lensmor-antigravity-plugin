---
name: research-events
description: Find and inspect Lensmor trade shows by name, topic, location, date, or attendee Insights (level, industry, function, company size, analyzed sample). Use for event discovery and event details, not exhibitor, contact, unlock, or outreach work.
---

# Lensmor Event Research

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Task fit

Find events or inspect one event. Use the logical tool names below; the host assigns their runtime namespace.

## Scope and clarification

Preserve the user's event, topic, location and time constraints. Resolve a name against actual returned candidates; a familiar name or a year in the request is not proof of uniqueness. Continue a unique match within scope without another confirmation. Ask only when candidates remain ambiguous or the scope must change.

Separate the user's goal from the first tool query. In event-based company or contact prospecting, a target company's product or capability is a downstream company filter, not automatically a requirement that the event itself is dedicated to that exact phrase. Discover the relevant event ecosystem, then hand the real events to exhibitor research with the original company criteria. For example, find German agricultural-technology events before screening their exhibitors for precision-irrigation capability. A broad source-event candidate is not a verified company match. Keep an explicitly requested dedicated event topic, event country and dates unchanged.

A user-selected search strategy or clarification answer authorizes that path. Continue it with the existing brief instead of asking the same question again. A new independent request, such as tomorrow's events, replaces the earlier research brief; do not carry an irrigation topic or a previous year into it. Resolve relative dates from the current request and the user's time zone.

## Cross-tool steps

For attendee metrics, use the Audience Insights path below first. Otherwise use `resolve_event` for a named or misspelled event and `search_events_v2` for discovery. Follow each tool's input descriptions for topic interpretation and filters. Send an explicit stored event category through `categories`; do not substitute a topic guess. Do not fan out equivalent translations or relax the user's final conditions to fill a count. Correcting an inferred retrieval phrase, choosing source events for company research, or following a user-selected strategy is normal research within the brief. For pagination, reuse the same filters and returned cursor. Use `get_event` when detail is requested or needed for the next task, not as a compulsory extra step.

Read coverage and the zero-result reason before describing availability: an existing event with an unavailable exhibitor index is not evidence of no matching exhibitors.

## Result and handoff

Show event names, dates, locations and relevant coverage in the user's requested format. Briefly state a returned correction or translation that changes the search interpretation. Keep handles, cursors and internal metadata out of the answer. For downstream exhibitor or people research, hand off the resolved scope. For an explicit request to unlock that event's directories, hand off the existing event handle to `manage-contact-actions`; ordinary discovery does not require a purchase.

When one or more events are delivered, include a Markdown results table with `Event Name`, `Start Date`, `End Date`, `City`, `Country`, and `Data Coverage`, labeled in English. Add requested metrics, topic evidence or other fields after these columns. Copy names, dates and locations from the actual returned records; never reconstruct future editions or dates from memory. Missing fields use the unavailable marker. Render the actual rows immediately after the introduction: a promise such as 'the first 20 events' is not a result table. State the displayed row count separately from the full query count and keep the table, result card and any explicitly requested CSV aligned.

Successful event discovery remains a useful result when a later company or contact read is unavailable. Deliver the observed event table and describe the specific next-layer gap: event not found, directory not collected, accessible preview limited, company capability unverified, or contact field unavailable. Do not replace an existing event with 'no events found' because its directory is empty. Continue other eligible source events in the same requested scope; a failure in one event does not make the whole research task unavailable.

## Audience Insights queries

For cross-event attendee proportions, sample counts, audience ranking or quantitative fit, use `search_events_by_insights` after the user has supplied a bounded date range. If dates are missing, ask for the date range before calling. Never silently default to the next three months. This path requires an actual attendee-metric request; it is never a fallback for unavailable topic discovery. Both paths share the same topic index. Do not drop the topic, switch to `keyword`, remove filters or query Insights to work around an index outage. Combine every requested event condition and metric in one call; do not enumerate ordinary event results and compute or rank a partial page locally. For one event, resolve its handle and use `get_event_insights`; single-event Insights do not require a date range. If a search already returned the required metrics, answer from that response.

Cross-event limits default to 93 inclusive days and 100 candidate events before attendee-metric filtering. The tool error details `maxRangeDays` and `maxCandidateEvents` are authoritative for the current environment. `EVENT_INSIGHTS_SCOPE_REQUIRED` is a clarification request, not a service outage or a zero-match result: for `date_range_required`, ask for dates; for `date_range_too_wide`, ask for a shorter date range; for `too_many_candidate_events`, ask the user to narrow the dates or further limit the country, city, or event topic. Preserve every original metric condition and wait for the user's scope choice before calling again. Never add scope constraints yourself or truncate to the first 100 events and present them as the complete search. `candidateCountLowerBound` is only a lower bound on candidate events, not a count of events meeting the metric thresholds.

- Director+ = Owner, Partner, C-suite, VP, Director; never Head. C-suite is independent and never substituted by Director+ or an executive function.
- Financial Services uses attendee industry; Sales uses attendee function. Event topic is an independent condition. Company size uses attendees' linked-company size, not the exhibitor distribution.
- “Mainly 51–200” means `attendee_company_size / category:51-200 / gt:50`; state the >50% rule.
- Preserve >= versus > exactly. Use relative months/days with the user's time zone when provided; otherwise state the returned UTC interval. Do not invent dates or locations; missing cross-event dates require clarification, while single-event reads need no date filter.
- Ratios must show the returned sample/denominator; explain unknown coverage, definition and update time. Treat unavailable/no_sample as unavailable, not zero. Use returned dataVersion when comparing page data.
- Insights tools use page/pageSize. Preserve original filters/metrics and resolved date bounds when paging, and omit timeRange; do not resend derived metrics or mix the ordinary search cursor protocol.
- Empty means empty. Explain zeroResultReason and coverage; do not broaden, replace metrics, or recommend qualitatively “executive-focused” events without new user scope.
- Aggregate reads are free, including for zero-credit users. Do not call contacts, previews, balance, unlock, quote or paid confirmation to answer these questions. Never return contact lists automatically. Explain audience fit only against user-provided criteria.

## When all requested data is unavailable

For a scope clarification response, ask one concise question for the missing or narrower scope while retaining all metric conditions. Do not use the service-recovery wording below or claim that waiting will resolve a scope limit.

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
