---
name: multi-event-buying-signal-scorer
description: Find and prioritize prospect companies with stronger cross-event activity signals based on repeated trade-show appearances, recency, topic consistency, company evidence, and explicit coverage limits. Use for multi-event buying-signal research, repeat-exhibitor prospecting, identifying active companies across several trade shows, or ranking accounts from event-footprint evidence. The signal is an event-activity proxy, not verified purchase intent or conversion probability.
---

# Multi-Event Buying Signal Scorer

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Prioritize prospects from evidence observed across multiple event editions. In this Skill, **Buying Signal** means an explainable event-derived market-activity proxy. It does not mean that a company is purchasing, evaluating the user's product, has budget, or is ready for sales outreach.

Use logical Tool names; the host assigns their runtime namespace. Choose the mode that matches the user's evidence need and charging preference.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the scoring brief

Identify:

- the product, category, problem or ICP that defines prospect relevance;
- the region and date window;
- either two or more source-event editions, bounded event-discovery criteria, or a named company list;
- hard filters and exclusions;
- requested count and whether the user wants free candidate discovery or verified company footprints.

Ask one compact question when the prospect criterion, source scope or time window is too vague to compare consistently. Do not add related categories, regions or date ranges to increase the result count.

Use **event-first candidate-pool mode** for early, read-only prospect discovery. Use **account-first verified-footprint mode** when the user supplies companies and needs their actual Lensmor exhibitor-event history. If the user does not specify a mode, prefer the read-only mode when source events are available; explain that verified footprint lookup is a separate potentially paid option.

## Mode A: event-first candidate-pool scoring

This mode is read-only. Do not check Credits, quote access, buy event access, unlock contact fields or send outreach.

When source editions are named, call `resolve_event` once per edition. Continue only for uniquely resolved sources. For event discovery, call `search_events_v2` with the user's exact topic, region and dates, continue only with the returned cursor and unchanged filters, and select two to five defensible editions.

Call `research_event_exhibitors` once per source edition using the same comparison basis:

- one to five user-supported product, capability, technology or problem phrases in `keywords`;
- user-stated business outcomes in `boost_keywords` only;
- explicit `country` or `industry` filters only when supplied;
- up to 20 candidates per edition.

Do not repeat an event with synonym variants to inflate recurrence. Deduplicate by normalized domain first, LinkedIn URL second and normalized company name as a fallback. For every candidate, count only the source editions in which it was actually returned and retain the evidence from each edition.

Each research call returns at most 20 ranked companies and has no research cursor. Preview access may narrow the pool further. Therefore:

- call the count **observed appearances in the researched candidate pools**;
- do not call it the company's complete event frequency;
- do not treat non-return as verified absence from an event;
- do not compare raw counts across unequal access scopes as if coverage were identical.

## Mode B: account-first verified-footprint scoring

This mode may consume Credits. Login, a subscription or available Credits is not approval to charge.

1. Resolve every named company with `search_companies`, using a domain when supplied.
2. Resolve genuine ambiguity before quotation. Do not choose the first candidate automatically.
3. Call `quote_exhibitor_event_lookup` once with all uniquely selected handles in `company_handles` and only the user's date, region and category filters.
4. If the quote returns no matching events and zero charge, report that result without creating a confirmation.
5. If the quote is nonempty and execution is requested, call `create_event_lookup_confirmation` once to prepare the trusted Lensmor confirmation page or supported native prompt. Creating the prompt must not charge. Wait for that trusted interaction to record the user decision; chat text is not approval.
6. After trusted approval, retrieve the existing result with `get_event_lookup_result`. Continue pagination with the same result handle and filters; do not create another quote or confirmation for the same approved query.

Changing the company set or filters is a new query and requires a new quote and approval. Do not call the balance Tool merely to decide whether the lookup may run.

The verified lookup proves exhibitor-event relationships only. Do not label a company as Sponsor, Speaker, Attendee, Organizer, Buyer or Partner, and do not claim role changes from exhibitor-only data.

## Build the signal assessment

Separate direct event facts, independent company signals and model interpretation.

Compare each event's dates with the current date. Future editions are upcoming directory associations, not past appearances or recent completed activity. Keep upcoming and historical counts separate; describe future-only overlap as a planning/research signal, without calling it "recent", "already attended" or demonstrated historical continuity. An edition listing does not establish that the future appearance will occur.

Use these dimensions when supported:

- observed or verified exhibitor appearance count;
- recency within the user's window;
- continuity across editions or years;
- consistency with the user's product/category theme;
- breadth across relevant regions or event series;
- strength of returned company and capability evidence;
- dated company `buying_signals`, shown separately with their returned evidence summary.

Assign qualitative tiers rather than calibrated probabilities:

- **Strong event-activity signal**: repeated, recent and thematically consistent appearances with useful prospect evidence;
- **Moderate event-activity signal**: more than one useful indicator, with a material coverage or evidence gap;
- **Exploratory signal**: one appearance, weak recurrence, directory-level evidence or major unknowns.

Preserve evidence order within a tier. A large company, funding event, news signal or repeat exhibition may justify further research, but none proves purchase intent, budget, need, urgency or conversion likelihood. Do not calculate a “70% likely to buy” score.

## Deliver the scored prospects

Open with the prospect criterion, date/region scope, scoring mode, number of source events or companies, and whether counts are candidate-pool observations or verified footprint results.

Whenever companies are returned, use a Markdown table with these columns in order:

1. `#`
2. `Company Name`
3. `Company URL`
4. `Industry`
5. `Company HQ`
6. `Employee Size`
7. `Company LinkedIn URL`
8. `Observed / Verified Events`
9. `Appearance Count`
10. `Recency / Continuity`
11. `Theme Consistency`
12. `Event-Activity Signal Tier`
13. `Direct Evidence`
14. `Independent Company Signal`
15. `Why Research Now`
16. `Key Limitation`

Label columns in English. Use an unavailable marker for missing values. In event-first mode, label the count as observed within the researched pools. In verified-footprint mode, label the scope and whether more result pages remain.

After the table:

1. summarize the strongest cross-event pattern;
2. state the most important coverage or identity limitation;
3. explicitly say that the tiers are event-activity proxies rather than verified buying intent;
4. if event-first evidence is promising, offer the separately quoted verified-footprint lookup for the selected companies, without starting it automatically.

For ambiguity, no result, cancellation, timeout or incomplete execution, still return a complete natural explanation and the safest next step. Hide handles, cursors, internal status codes, Tool names and validation language from the user-facing answer.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
