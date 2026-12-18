---
name: annual-event-portfolio-planner
description: Design or revise an annual trade-show portfolio across budget, dates, regions, event-GTM objectives, and ICP fit using Lensmor event and exhibitor evidence. Use for yearly event calendars, multi-event combinations, regional quotas, budget allocation, or resolving date conflicts; not for choosing one event, ranking accounts inside an event, unlocking data, or competitor attendance history.
---

# Annual Event Portfolio Planner

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Create an evidence-backed set of events that works as a portfolio rather than a list of individually attractive shows. Use the logical Lensmor tool names below; the host assigns their runtime namespace.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Scope

Capture the planning year or date range, product or capability, ICP, regions and quotas, desired number of events, objectives, hard date constraints, and budget when supplied. Distinguish hard constraints from preferences. Ask one compact clarification question only when a missing year, ICP, or regional requirement would materially change discovery; otherwise proceed and mark unknowns.

Use only Lensmor evidence and user-provided facts. Do not add web research unless explicitly requested. This is read-only: do not check Credits, quote access, create confirmations, or unlock events.

## Candidate construction

When the user supplies a candidate list, resolve every named edition once with `resolve_event`, clarify genuine ambiguity, and call `get_event` for resolved candidates. Do not start an unrelated discovery search.

For discovery, create one independent `search_events_v2` scope per explicitly named country or city, keeping its topic and date filters fixed. Its location filter accepts one country or one city, not an arbitrary region or a country list:

- Always pass a named country or city through the corresponding filter. For a multi-country request, create one scope per named country. For the common commercial meaning of North America, use United States, Canada, and Mexico and disclose the assumption; ask for the included countries when a broader region such as Europe is materially ambiguous.
- Build a candidate pool instead of treating the first page as a relevance ranking. Default to at least 20 candidates per country or city scope; when that scope has a requested quota N, target `max(20, 3 × N)`, capped at 50.
- Continue a scope only with its `next_cursor` and unchanged filters. Do not issue synonym, translation, or broadened replacement searches.
- Stop at the target, when no next cursor remains, or when the server reports no more results.
- Deduplicate event editions, then enforce hard year, region, date, and exclusion constraints.

If a required region has no candidates, preserve the unmet quota and offer specific relaxations instead of silently filling it from another region.

## Deep assessment

Call `get_event` for viable candidates. For each finalist that will participate in portfolio optimization, call `research_event_exhibitors` once using the same product and ICP criteria. Use one to five product, capability, technology, or buyer-category phrases as matching keywords and use business outcomes only as boost signals.

When no more than 8 viable candidates remain within a planning scope, deeply assess all of them. When there are more, shortlist up to 8 using event metadata first. Disclose the searched, shortlisted, and exhibitor-assessed counts.

The exhibitor research may calculate match counts and relevance over all matching exhibitors in the authenticated account's accessible scope while returning only representative Top rows. Returned rows are evidence examples, not the evaluated total.

Limit deep assessment to eight events in one delivery. When more remain, disclose the assessed subset and remaining count; provide the useful bounded result and offer the next batch. Do not describe a partial assessment as a complete portfolio.

## Event scoring and access fairness

Score finalist events consistently out of 100:

| Dimension | Weight |
|---|---:|
| Topic and ICP fit, including exhibitor-match evidence | 40 |
| Region fit | 20 |
| Timing fit | 15 |
| Scale and commercial value | 15 |
| Evidence confidence | 10 |

Award points only for returned evidence. If the user did not specify a constraint for a dimension, mark it `N/A` and normalize the earned score across applicable dimensions to 100; never score an unspecified preference as zero. If a specified criterion lacks evidence, mark it unknown and award no unsupported points. Missing facts are unknown, not negative. State when a score was normalized over fewer dimensions. Do not invent attendance, audience composition, exhibitor totals, or event costs.

Read each exhibitor-research access result:

- reuse `FULL_ACCESS` automatically without another purchase;
- treat `PREVIEW_COMPLETE_FOR_QUERY` as complete for that query, not proof the whole directory is unlocked;
- label `PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE`, or `unlock_required: true` as preview-limited;
- do not guess when access metadata is absent.

Do not compare raw match counts as equally complete across different access scopes. Use common event metadata for fair comparison, lower evidence confidence where preview limits matter, and describe mixed-access rankings as preliminary. Offer a separate unlock workflow for exact finalists only when full-directory comparison would materially change the portfolio; never initiate it automatically.

## Portfolio optimization

Select the combination after individual scoring:

1. satisfy hard region, count, date, and exclusion constraints;
2. remove direct date overlaps and expose unresolved travel or preparation risks when dates are close;
3. preserve coverage across the user's objectives rather than selecting redundant events with identical roles;
4. use event score, regional balance, timing, topic diversification, and returned evidence to choose among feasible combinations;
5. show the best alternative for every event removed because of a conflict.

Use participation prices only when supplied by the user or returned as official event data. Mark every other cost as `Not verified`; do not estimate booth, sponsorship, travel, staffing, or currency conversion. When material costs are unknown, provide a known-cost subtotal and unknown-cost ledger, but do not claim the portfolio is within budget. A user-supplied budget ceiling is a hard constraint. If required prices are unknown, the opening summary must say the portfolio is provisional and budget feasibility is unverified; never say all hard constraints are met or that attending the whole portfolio is feasible. Event inclusion decisions must remain conditional on costs. A budget caveat later in the answer does not correct an unconditional feasible/include recommendation at the top.

## Output

Return:

1. a portfolio summary stating whether all hard constraints were met;
2. a Markdown table with event, dates, region, role in portfolio, fit score, exhibitor evidence, known cost, key risk, and decision;
3. conflicts, rejected alternatives, and replacement logic;
4. a budget ledger separating user/official known costs from `Not verified` items;
5. material unknowns and recommended verification steps;
6. search coverage: candidates found, hard-filter survivors, deeply assessed events, whether more pages remained, and whether this is a candidate-pool portfolio or complete searched scope;
7. one concise access statement covering full-event, query-complete free, preview-limited, or unknown data.

For ambiguity or no match, still provide a complete natural response and the minimum clarification needed. Do not include internal Tool names, status codes, handles, cursors, Skill rules, or validation language in the user-facing answer.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
