---
name: event-audience-coverage-analyzer
description: Analyze one trade show's Lensmor contact coverage, visible audience structure, and usable ICP or role yield before prospecting or purchasing access. Use when users ask how many target buyers are available, what roles or companies appear in an event audience, or whether the current free scope is enough to evaluate. Do not use to recommend events, build a contact list, or claim confirmed attendance.
---

# Event Audience Coverage Analyzer

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Assess what Lensmor can currently substantiate about one event's contact pool. Keep event metadata, directory coverage, filtered query yield, and model interpretation separate.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Define the question

Obtain one event edition and determine whether the user wants:

- a general coverage snapshot;
- an ICP-and-role yield check; or
- an assessment against a target such as “enough evidence for a 100-person campaign.”

For an ICP yield check, obtain both a company or industry topic and a role topic. Ask one compact question if either is missing and the omission would change the query. Preserve exact-match language, seniority, exclusions, and requested count. Do not turn a broad event-audience question into an event recommendation.

## Resolve and inspect the event

Reuse a resolved event handle or call `resolve_event` once. Continue only after one edition resolves successfully. On ambiguity, no match or a non-retryable failure, stop this event branch; do not try contact research by keyword. Call `get_event` for event metadata, stated attendee/exhibitor counts, data freshness, top categories, and coverage status. A reported attendee count is event metadata, not proof that every attendee is searchable as a contact.

## Choose the evidence path

For a general snapshot, call `search_event_contacts` without invented role filters. Page only as far as needed to describe the requested visible sample or to reach a user-requested bounded count. Summarize only returned role, seniority, department, company, and LinkedIn fields.

For ICP-and-role yield, call `research_event_contacts` once with:

- the user's company or industry wording in `company_topic`;
- the user's role wording in `role_topic`;
- `auto_broaden=false` unless the user explicitly permits widening;
- `match_mode=strict` for exact-match language, otherwise `balanced`;
- a maximum `limit` of 50.

Use one complete company-topic branch and one complete role-topic branch per call. Do not place a bare logical connector such as `or` or `and` into a semantic topic and then count connector matches. If the user explicitly requests several distinct role or company branches, use no more than three clearly allocated research calls, preserve each branch intact, and deduplicate the returned contacts. Ask the user to narrow the scope rather than expanding into an uncontrolled cross-product.

Do not enable web enrichment by default. Treat exact/high/medium/low as query-match groups, not attendance, source, identity, or contact-data confidence. A generic token is insufficient evidence for a compound company or role concept. Ignore evidence that matches only a logical connector. Count a contact as qualified only when returned evidence supports one complete allowed company branch and one complete role branch.

A timeout, service error, malformed response, or missing result is unknown coverage, not zero audience. Only when `retryable: true`, keep the same event and query for one retry. Otherwise, or if it still fails, report the unavailable branch separately and do not fill it with an invented estimate or a broader query.

## Coverage mathematics

Use returned access and coverage fields exactly:

- `actual_total`: current matching population reported for the query;
- `visible_total`: matching rows currently visible;
- `remaining_locked_count`: rows outside current visible access;
- `contacts` coverage state: whether the contact layer is available, indexed, locked, unavailable, or unknown.

Only calculate population percentages or claim complete composition when the Tool proves full access or query-complete coverage for the same filters. For truncated previews, describe patterns as “within the visible sample” and treat counts as lower bounds. Do not compare the event's attendee metadata count with a filtered contact-query total as if they were the same denominator.

A contact-query total, even with full access and no further pages, cannot establish the number of matching companies across an exhibitor directory. Report "the returned contacts represent N companies"; never "only N of M exhibitors match" unless a separate complete company query establishes that population under identical criteria. Event exhibitor metadata and directory-index counts are not denominators for contact-query yield. Do not diagnose missing matches as poor indexing, sparse sector coverage, or the other exhibitors belonging to broader categories; the cause is unknown without separate evidence. Do not promise that another query or purchase cannot reveal additional contacts merely because this ranked query finished.

Review actual titles independently of backend match labels. For a Sales Manager request, a VP Sales result is an adjacent sales leader with seniority requiring review, not a strict manager match. Separate the backend result count, strict title matches and adjacent roles; do not call a backend `exact` label proof of qualification or buying authority.

The Tool's `actual_total` describes its query result before the Skill's evidence-quality review. When weak semantic or connector-only matches are present, label this as the backend query total and report the smaller evidence-qualified count separately. Never call the raw total the number of qualified buyers.

If the user gives a campaign target, classify the evidence as:

- **currently sufficient** only when visible qualified rows meet the target;
- **potentially sufficient but access-limited** when reported matches meet it but visible rows do not;
- **not demonstrated** when returned evidence is below target or coverage is unknown.

This is a data-readiness judgment, not an ROI or conversion forecast.

## Access behavior

The analysis is read-only. Do not query balance, quote access, or unlock by default. Reuse existing full access automatically. When preview is truncated, state what can and cannot be concluded and offer the exact-event visitor-access path only if the user wants a complete analysis. Paid continuation follows the normal quote and trusted-confirmation sequence; do not infer authorization from a paid account.

## Output

Return:

1. resolved event and analysis question;
2. an event/contact coverage snapshot;
3. ICP-and-role query yield when requested, separated by supported match strength;
4. visible role, seniority, and company patterns with their denominator;
5. the data-readiness assessment and biggest evidence gaps;
6. one concise access statement.

Do not list every contact unless the user asks for the underlying list; route that request to the attendee-list workflow. Never describe query matches as confirmed registrants, physical attendees, speakers, sponsors, or buyers.

## Contact research inputs

When using `research_event_contacts`, reuse `event_handle` when resolved; if no resolution has been attempted, use `event_keyword` and a user-supplied `event_year`. Never use keyword resolution as a fallback after a non-retryable resolution failure. Preserve the original language in `company_topic` and `role_topic`. Set `auto_broaden=false` and `use_web_enrichment=false` unless the user explicitly authorizes the respective expansion. Use `match_mode=strict` for exact requirements and `balanced` otherwise; use the requested `limit` up to 50 or the tool default of 20. Do not send unsupported location, seniority, cursor, or pagination fields to this ranked-research tool.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
