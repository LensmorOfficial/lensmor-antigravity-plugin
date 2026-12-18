---
name: target-contact-event-footprint
description: Find and analyze the trade shows associated with one named target contact, including timeline, geography, topic patterns, and evidence limitations. Use when users ask which conferences a decision maker or person attended or where they may be encountered. Do not use for company exhibitor history, event attendee-list discovery, speaker or sponsor claims, or paid lookup without identity resolution and trusted approval.
---

# Target Contact Event Footprint

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Build a person-to-event footprint from Lensmor's paid contact-event lookup. Returned records support only the person-event association represented by this product. They do not prove that the person spoke, sponsored, exhibited, bought a product, accepted a meeting, or will attend a future edition.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Resolve one person

Obtain a person's name and, when available, LinkedIn URL and current company. Preserve requested date, event-type, keyword, location, or region filters.

Call `search_people_for_event_lookup` once using the person's name in `keyword`, plus the supplied LinkedIn URL and company. Candidate pages consume the product's candidate-search allowance, so do not paginate without a user need.

- One defensible candidate: continue with its personnel handle.
- Multiple candidates: show name, company, title, and LinkedIn distinctions and ask the user to choose. Do not select the first result.
- No candidate: request a LinkedIn URL, company, location, or corrected name. Do not quote.

Never expose the personnel handle.

A timeout, service error, malformed response, or missing result is not “person not found.” Retry the same identity query once only when `retryable: true`. Otherwise, or if the retry fails, state that candidate resolution is temporarily unavailable and stop before quoting; do not broaden to another person automatically.

## Quote before accessing results

Call `quote_contact_event_lookup` with the selected handle inside the required `personnel_handles` array and only the user's filters.

- A quote charges nothing.
- If the quote has zero matching results or zero chargeable results, report that naturally and stop without confirmation.
- If the user asked only for price, present the returned price and scope and stop.
- If the user asked for actual results and the quote is nonempty, call `create_event_lookup_confirmation` once to present trusted approval. Login, subscription, balance, prior unrelated authorization, or the original research request is not approval to charge.

Do not call the balance Tool. Do not quote before identity is unique. Changing the person or filters creates a new query and requires a new quote.

Likewise, a quote or result timeout is not a zero-result quote and does not authorize a replacement purchase. Preserve the current scope or result handle and report the execution state accurately.

## Continue after trusted approval

After the trusted Lensmor confirmation page or supported native prompt records approval, follow the existing result handle. A chat reply, login, or model inference cannot approve the charge. Use `get_event_lookup_result` for pending execution, recovery, and requested pages. Reuse the same result handle; pagination after the approved lookup creates no new charge.

Do not create a replacement quote for a pending or uncertain result. Respect declined, expired, invalidated, failed, and refund states, and explain the next safe action without claiming success.

## Analyze the footprint

Use only returned event rows to summarize:

- chronological event timeline;
- countries, cities, and regions represented;
- recurring event series or themes when supported by names and metadata;
- recency and gaps within the requested date window.

Historical associations do not prove future attendance. Event-name similarity alone does not prove a recurring series. Missing rows may reflect product availability or filters rather than absence from every event.

## Output

Open with the selected identity and exact lookup scope. Return an event table with event, dates, location, URL when returned, and a concise pattern note. Then state the strongest supported pattern, the main evidence limitation, and a practical research next step.

Never expose handles, internal state codes, confirmation internals, or trace data. State the charged amount only from the approved result; do not infer it from a stale quote.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
