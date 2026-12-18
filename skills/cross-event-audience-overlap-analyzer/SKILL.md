---
name: cross-event-audience-overlap-analyzer
description: Compare two to five trade shows to measure observed overlap and unique reach across like-for-like attendee/contact companies, people, or exhibitor companies. Use for event audience overlap, duplicated conference reach, shared accounts, or incremental audience analysis. Do not use for annual portfolio recommendations, buying-signal scoring, or comparing unlike or incomplete populations as exact percentages.
---

# Cross Event Audience Overlap Analyzer

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Measure redundancy and incremental reach across event pools without turning repeated identities into intent signals.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Define a like-for-like comparison

Require two to five event editions and one object type:

- **event-contact people**;
- **companies represented by event-contact rows**; or
- **exhibitor companies**.

Ask the user to choose when “audience” is ambiguous. These objects cannot be mixed in one overlap rate. Capture any common department, seniority, country, keyword, or date constraints and apply the same constraints to every event.

This Skill answers overlap and unique reach. Requests for event fit, budget allocation, scheduling, or an annual plan belong to portfolio planning. Requests to rank repeated companies as activity signals belong to multi-event buying-signal scoring.

## Resolve every event

Call `resolve_event` once per named edition and preserve the user's year. Continue only after every comparison event is uniquely resolved. If one is ambiguous or missing, identify that event and ask for the minimum correction; do not compare a partial or substituted set unless the user explicitly removes it.

## Build event pools

Use the same Tool and filters for all events:

- people or contact-company pools: `search_event_contacts`;
- exhibitor-company pools: `list_event_exhibitors`.

Page each event only with its exact returned cursor and unchanged filters. Stop at the agreed count, the end of accessible results, or the preview boundary. Record for every event: object type, filters, rows read, total/visible counts when returned, access mode, and whether more rows were unavailable.

Never compare a capability-research Top N with a raw directory, or an unfiltered event with a filtered one, as though they were equal populations.

A timeout, service error, malformed response, or missing result is not an empty event pool. Retry that event once with the same Tool, filters, and cursor only when `retryable: true`. Otherwise, or if the retry fails, exclude the failed comparison from calculated overlap and identify it as unavailable rather than treating it as zero shared identities.

## Normalize identities

For people across events, use a returned stable person identifier only when the server explicitly defines it as cross-event; otherwise prefer LinkedIn URL, then normalized full name plus company. Event-bound contact handles cannot establish cross-event identity because the same person may have a different handle in each event. For exhibitor companies, use website/domain when present, company LinkedIn URL, then normalized name plus headquarters. Event-contact company rows may lack domains; name-only matches must be labeled as possible when aliases or common names create doubt.

Do not merge subsidiaries, regional entities, or common personal names without supporting identifiers.

## Calculate only supported measures

When all event pools are full or query-complete under the same filters, calculate:

- pairwise intersection count;
- union count;
- overlap rate using a clearly stated denominator;
- unique identities per event;
- incremental reach added by each event relative to an explicitly stated baseline/order.

When any pool is truncated or otherwise incomplete, report **observed overlap** only:

- shared identities found in the visible pools;
- visible-only identities per event;
- lower-bound union and intersection counts;
- no exact population overlap percentage.

Unequal access is a limitation, not evidence that the previewed event has a more unique audience.

## Output

Open with the events, object type, filters, and coverage comparability. Return:

1. a coverage table for each event;
2. a pairwise overlap matrix using counts or supported rates;
3. shared and event-unique identities, bounded to a useful display count;
4. observed incremental reach;
5. identity and denominator caveats.

Do not call repeated presence purchase intent, account priority, sponsorship, speaking, or physical attendance. Do not recommend an annual portfolio unless the user separately asks for that workflow.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
