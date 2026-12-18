---
name: regional-event-prospect-finder
description: Find and rank prospect companies headquartered in a target country or sales territory by discovering relevant trade shows and researching their exhibitor pools. Use for requests such as finding German industrial prospects, US event-based target accounts, regional trade-show leads, or companies from a target market active at relevant exhibitions. Do not use for CRM comparison, choosing which events to attend, one named event only, seed-account lookalikes, contact lists, or claims of purchase intent.
---

# Regional Event Prospect Finder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Build a regional prospect list from evidence-backed company appearances in relevant event exhibitor pools. A result supports that Lensmor returned the company as an exhibitor in a selected source-event scope and that its stored headquarters matches the requested country. It does not prove buying intent, attendance by a particular person, willingness to meet, or presence in every company database.

Use logical Tool names; the host assigns their runtime namespace. This is a read-only workflow. Do not check Credits, quote or buy event access, unlock contacts, connect a CRM, generate outreach, or claim that any message was sent.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the regional prospecting brief

Identify:

- the target company's products, capabilities, industry or customer problem that defines the ICP;
- one or more target company-headquarters countries;
- a date range for source events;
- optional source-event topic, named source events or event-location constraints;
- hard company-size, industry and exclusion criteria;
- requested result count and prospecting objective.

The target geography means **company headquarters** by default. Event location is a separate optional constraint. Do not pass the company-HQ country into event discovery unless the user also restricts where the event must take place.

Normalize a named country to the runtime's two-letter country code, such as `DE`, `US` or `GB`, for company research. For a named multi-country territory, create one explicit company-country scope per country. If the user says Europe, APAC, DACH or another region without defining its countries, ask which countries belong in the run. Do not silently substitute an arbitrary country set.

Ask one compact clarification question when the company-HQ territory, target-company capability or source-event time range is missing and would materially change the search. Do not turn the user's own product description into the target-company capability unless that is genuinely the ICP definition.

If the request concerns one already named event, route it to event-account prioritization. If it starts from seed customers, use lookalike prospecting. If it asks to score repeated activity across user-selected events, use multi-event signal scoring. This Skill starts from a sales territory plus an ICP and discovers or resolves multiple relevant source events.

## Select source events

When the user names source-event editions, call `resolve_event` once per edition. Continue only with uniquely resolved events. Ask for the minimum correction when one is ambiguous or missing; do not silently substitute a different year or series.

When source events must be discovered:

1. start `search_events_v2` with the relevant event industry or ecosystem as `topic`, or an explicitly requested stored event category as `categories`, and set `limit=20`; keep the target company's precise capability for exhibitor research rather than requiring every source event to be dedicated to that phrase;
2. preserve the user's date range and separate optional event-country or event-city constraint;
3. build a useful candidate pool rather than treating the first page as a final relevance ranking;
4. reuse the returned cursor with unchanged scope when more candidate events are needed to meet the requested useful count; inspect each returned page once and stop when enough qualified prospects have been found, the scoped results are exhausted, or 100 distinct event candidates have been assessed in this run;
5. deduplicate event editions and research a small batch of up to three suitable sources at a time, prioritizing real directory coverage. Keep a ledger of assessed, researched and unavailable sources.

Do not use company-HQ geography to discard an otherwise relevant international source event. A German-headquartered company may appear at a US or Asian event. Do not choose an event only because its name contains one target keyword; use returned description, dates, topic and coverage.

Continue another eligible source event when an earlier candidate has no directory, a source-specific read fails, or the qualified result count is still below the user's request. This changes the retrieval path within the brief, not the company's required capability or geography. Keep all explicit event dates and locations, record failed and empty sources, and avoid repeating the same event-country query. Limit this run to 20 researched event-country scopes; at that bound deliver the actual results and identify the remaining scope. A requested final three-event solution may require assessing more than three source candidates. Never process an undisclosed prefix and call it the complete territory.

## Research regional company candidates

For each selected event and company-HQ country, call `research_event_exhibitors` once:

- pass the two-letter company country in `country`;
- put one to five user-supported target-company products, technologies, capabilities or solution phrases in `keywords`;
- put the user's desired business outcome in `boost_keywords` only when explicitly supplied;
- pass `industry` only when it is a stated hard criterion;
- when the requested final list has 10 or fewer companies, request 10 candidates per scope; otherwise request the user's count capped at 20.

Keep the same company criteria across source events and countries. Do not issue synonym variants or remove the country filter to fill the requested count. The Tool has no research cursor: `actual_total` may describe more matching companies than the at-most-20 returned shortlist. Rank only returned companies; do not imply that every reported match was individually displayed or reviewed. If `actual_total` is greater than `returned_count`, label the scope as `reviewed returned Top N only; additional matches were not returned` and never call it complete or query-complete. Only label a scope complete when the response explicitly indicates completion and `actual_total <= returned_count`.

Call each finalized event-country scope exactly once, except for the single identical retry allowed after a transient failure. Record every finalized scope, including zero results, unavailable evidence and the number of returned companies retained after evidence review. Do not silently omit a researched source from the coverage summary.

After each batch, review the qualified count and continue unassessed in-scope sources when needed and within the run bounds above. Once sufficient useful rows are obtained or the scoped sources are exhausted, produce the result tables. Do not switch an event-derived goal to unrelated global company search. Return already verified source events and companies even if the later contact or enrichment step is unavailable; report exactly that missing layer.

Treat `matched_keywords`, relevance scores and categories as candidate signals. Require returned description, category, industry, tech stack or match evidence to support the complete target-company concept. A partial token, logical connector or directory fallback is not proof of fit.

Apply two admission gates before ranking the requested prospect list: the returned headquarters must support the requested country for the named entity, and the returned evidence must support every required capability dimension. For `industrial automation software`, require both industrial-automation context and an explicit software product, software capability or software industry/category. IIoT, AI, controls, digitalization, smart solutions, equipment or electronics alone do not prove software. Evidence can span returned fields, but a phrase invented in the explanation cannot supply a missing dimension. An entity whose stored country conflicts with its returned description or parent identity needs clarification and fails the headquarters gate for this list.

Communication, diagnostics and visualization systems without explicit software evidence do not pass the software gate. A named Taiwan subsidiary with a German parent does not pass the German entity-headquarters gate from the parent's address. Keep such entries in the unverified appendix until both required facts are actually supported. Do not describe them as qualified through a `group headquarters` substitution.

If returned match evidence states `software requirement unverified`, the company fails the software gate even when its industry is automation machinery or its diagnostic tools might in reality be software. Do not infer an unreturned product name to make it pass. Similarly, accessible matches are not reviewed rows: a query with 32 accessible matches and a returned Top 10 must be labeled `only 10 of 32 reviewed` even if its access reason says the preview covers the query.

A timeout, service error, malformed response or missing result is unavailable evidence, not an empty country or event. Retry the affected scope once with identical parameters. If it still fails, exclude that scope from comparison, report it as unavailable and do not label its unseen companies absent.

## Deduplicate and rank

Deduplicate companies across events by normalized domain first, company LinkedIn URL second, and normalized company name plus headquarters only as a fallback. Merge all verified source events and retain the strongest evidence.

Assign qualitative tiers:

- **High**: company-HQ country is returned, the complete target-company capability is directly supported, and at least one additional returned company attribute, category or independent source-event appearance strengthens fit;
- **Medium**: headquarters and the core capability are supported, but a material requested attribute is unknown;
- **Explore**: regional identity is supported but capability evidence is adjacent, incomplete or directory-only.

Only High and Medium companies that pass both admission gates count toward the requested number. Explore companies and unresolved headquarters identities are excluded from the primary prospect table. If useful, show them in a separate, clearly labeled unverified appendix, without numbering them as qualified prospects. If fewer than the requested number pass, state the exact qualified count and return that smaller list; never promote an Explore entry to fill a quota. A company cannot appear in the primary list when its own evidence or next action says the required software capability or headquarters still needs verification.

Preserve server relevance order within a tier. Multiple source-event appearances may strengthen evidence that the company is active in the selected event ecosystem, but do not call them buying signals or purchase intent. Missing company information is unknown, not negative. Do not invent revenue, exact employee counts, customers, budgets, expansion plans or willingness to buy.

## Interpret access and coverage

Read each event research result's access and coverage:

- reuse `FULL_ACCESS` without quoting or purchasing;
- treat `PREVIEW_COMPLETE_FOR_QUERY` as complete for that exact event-country-capability query;
- label `PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE` or `unlock_required: true` as preview-limited;
- do not guess completeness when access metadata is absent.

Do not compare raw match totals as equally complete across different access modes. The final Top N is the display count within the returned research pools, not proof that Lensmor searched every relevant event or every company in the territory. Do not start an access purchase merely to enlarge this discovery list.

## Deliver the regional prospect list

Open with the target-company definition, company-HQ countries, source-event selection, candidate counts before and after deduplication, and exact qualified count after both admission gates. State explicitly when that count is below the requested number.

Before the prospect table, provide a compact source-coverage summary for every finalized event-country scope: source event, event location, company-HQ country, query match total when returned, shortlist rows returned, candidates retained after evidence review, and access limitation. A zero or unavailable scope remains visible in this summary.

The retained column must contain a numeric count of qualified companies from that scope, not `see below`, `deduplicated later` or a reference to the table. Count a qualified company in each source scope where it appeared, then deduplicate the final primary list. Keep unverified appendix entries out of these retained counts.

Whenever companies are returned, use a Markdown table with these columns in order:

1. `#`
2. `Company Name`
3. `Company URL`
4. `Industry`
5. `Company HQ`
6. `Employee Size`
7. `Company LinkedIn URL`
8. `Source Event(s)`
9. `Fit Tier`
10. `Regional Match`
11. `Why It Fits`
12. `Evidence`
13. `Next Research Action`

Label columns in English and use an unavailable marker for missing mandatory fields. Do not omit a column because data is missing.

After the table, summarize the strongest regional pattern, material evidence gaps, event or country scopes that could not be researched, and one concise coverage statement. Hide handles, cursors, internal statuses, Tool names and validation language from the user-facing answer.

Return the complete report directly in the current chat immediately after the finalized research calls. Do not call `write_file`, create an artifact, narrate a separate consolidation step, or announce that a report will be written. The user did not request a file, and this read-only workflow must end with the evidence-backed answer itself.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
