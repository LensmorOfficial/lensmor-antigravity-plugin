---
name: competitor-exhibitor-footprint
description: Find and analyze the trade shows where a competitor or company appeared as an exhibitor, including timeline, geographic and topic distribution, repeated events, and evidence limitations. Use for competitor exhibiting history or event-footprint questions; not for sponsor, speaker, attendee, event-selection, or contact-unlock research.
---

# Competitor Exhibitor Footprint

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Build an evidence-backed map of a company's exhibitor relationships with trade shows. Use the logical Lensmor tool names below; the host assigns their runtime namespace.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Scope and identity

Identify the company and any requested date, country, region, or event filters. Preserve the exact scope. Use an existing company handle when available; otherwise call `search_companies` once.

When several companies could match, show the useful candidate names, websites, headquarters, and other returned distinguishing facts, then ask the user to choose. Do not select the first result, quote a lookup, or charge before the identity is resolved. When no company matches, ask for a website, LinkedIn URL, headquarters, or corrected name rather than guessing.

This Skill proves only exhibitor relationships. A company's appearance as an exhibitor is not evidence that it sponsored, spoke at, attended, organized, or partnered with the event. If the user requests unsupported relationship types, clearly separate the exhibitor portion and state that Lensmor cannot currently verify the others.

## Lookup and authorization

Reverse company-to-event lookup may be paid. Login, a paid subscription, or available Credits is not approval to charge.

1. After the company is uniquely selected, call `quote_exhibitor_event_lookup` with the selected handle inside the required `company_handles` array, even for one company, and pass only the user's filters. Never use a singular `company_handle` field.
2. If the quote says no events match, report zero results and zero charge; do not create a confirmation.
3. If the user asked only for a price, stop after presenting the server quote.
4. If the user asked for actual results and the quote is nonempty, call `create_event_lookup_confirmation` once and present the trusted confirmation prompt. Never approve it on the user's behalf.
5. After trusted approval, use the returned result handle with `get_event_lookup_result`. Continue requested pages with the same handle and filters; pagination after the one approved query creates no new charge.
6. If execution is still processing, poll the same handle after the returned retry interval. Do not create a replacement quote while the approved operation is pending.

Do not call the balance tool merely to decide whether the lookup may run. Changing the selected company or filters creates a new query and requires a new quote and approval.

## Analysis

Analyze only returned event rows:

- build a chronological timeline for the requested period;
- group events by returned country or region and by supported topic/category evidence;
- identify repeated events from repeated company-event relationships, preserving editions separately;
- distinguish frequent/core events from one-off experiments using observed frequency, recency, and continuity;
- derive competitive implications cautiously and label inference separately from direct evidence;
- note unavailable or removed events and any result-cap or coverage limitation returned by Lensmor.

Do not infer strategic importance solely from one appearance, invent booth activity, or supplement usable results with unrequested web research.

## Output

After the approved lookup succeeds, provide:

1. a concise summary of the company, period, filters, number of returned events, and whether more pages remain;
2. a Markdown timeline table with event, edition/dates, location, returned relationship evidence, and interpretation;
3. geographic and topic distribution;
4. repeated or core events and observed pattern changes;
5. competitive implications and practical events to monitor;
6. evidence limitations, including that only exhibitor relationships were verified.

For ambiguity, no match, quote, cancellation, or incomplete execution, still give a complete natural response explaining what was found and the safe next step. Do not include internal Tool names, handles, status codes, Skill rules, or validation language in the user-facing answer.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
