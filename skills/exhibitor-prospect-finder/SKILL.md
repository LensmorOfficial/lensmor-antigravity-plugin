---
name: exhibitor-prospect-finder
description: Find and rank potential exhibitors for a new or growing trade show using companies from named or discovered adjacent events. Use when an event organizer asks for exhibitor prospects, an event sales target list, companies to recruit from competing or related shows, regional exhibitor expansion, or evidence-backed exhibitor acquisition angles. Do not use for ranking accounts already inside one event, claiming companies intend to exhibit, finding sponsors, or accessing an organizer's private CRM history.
---

# Exhibitor Prospect Finder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Build an evidence-backed exhibitor recruitment list from companies that exhibit at relevant source events. Lensmor proves the source-event exhibitor relationship and returned company evidence; suitability for the organizer's target event and the recruitment angle are model judgments.

Use logical Tool names; the host assigns their namespace. This is a read-only workflow. Do not check Credits, quote access, create confirmations, unlock directories, find contacts, or send outreach.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the prospecting brief

Identify:

- the target event or event concept;
- its themes, audience or buyer group, target market and exhibitor value proposition;
- the requested result count;
- named source events, or constraints for discovering adjacent events;
- hard company criteria and exclusions;
- any organizer-provided current, past, rejected or do-not-contact company list.

The target may be a new event that Lensmor does not contain. Use the user's target-event brief directly rather than forcing target-event resolution. Ask one compact question before using Lensmor when the target theme/audience or candidate source is too vague to establish exhibitor fit.

Preserve every explicit criterion and exclusion. Do not add adjacent industries, countries, company sizes or technologies merely to fill the requested count.

## Select source events

When the user names source-event editions, call `resolve_event` once for each. Continue only for uniquely resolved editions. If any source is ambiguous or not found, explain that source naturally and ask for the minimum correction; do not choose a year, series or substitute event.

When source events must be discovered:

1. call `search_events_v2` using the target's stated topic, region and dates;
2. pass the user's original topic plus a concise English `topicQuery` when the index is English;
3. preserve location and date constraints; a broad region without an agreed country set requires clarification;
4. build a candidate pool rather than treating the first page as a ranking, continuing only with the returned cursor and identical filters;
5. select at most five source editions for exhibitor research, explaining the relationship to the target event.

Prefer source events that share relevant themes, buyer audiences or commercial ecosystems. Geographic difference is not automatically negative when the organizer explicitly wants regional expansion. Do not call an event “adjacent” from name similarity alone.

## Research source exhibitors

Call `research_event_exhibitors` once per selected source event:

- put one to five user-supported products, technologies, capabilities or exhibitor categories in `keywords`;
- put the organizer's business outcomes or buyer value in `boost_keywords` only when explicitly supplied;
- pass `country` or `industry` only when the user specified it;
- request up to the Tool maximum of 20 candidates per source event.

The Tool has no cursor. Do not repeat the same source event with rewritten synonyms to manufacture a larger pool. If the requested count cannot survive evidence filtering, return fewer qualified companies and state why.

Treat `matched_keywords`, scores and returned categories as candidate signals. Require the returned description, industry, categories, tech stack or other evidence to support the complete user concept. A partial token or logical connector is not proof of fit. When `qualification` is returned, only `MATCH` can enter the qualified prospect list; keep `UNKNOWN` in an explicitly separate needs-evidence pool and exclude `NO_MATCH`.

If capability research is unavailable and only directory rows are returned, label them as companies to explore; do not present directory presence as a capability match.

## Deduplicate and exclude

Deduplicate across source events using normalized company domain first, company LinkedIn URL second and normalized company name only as a fallback. Merge all verified source events and retain the strongest evidence; do not discard repeat exhibition as a potentially useful signal.

Apply organizer-provided exclusion lists before ranking. Lensmor does not contain the organizer's private CRM, sales history, rejection reasons or do-not-contact state. If the user asks to exclude prior participants without supplying that history, request the list rather than claiming the exclusion was applied.

When a named target-event edition exists in Lensmor, its accessible exhibitor rows may be used as additional current-edition exclusion evidence only when the user explicitly requests that comparison. They do not replace multi-year organizer history.

## Rank fit and write acquisition angles

Assign qualitative tiers:

- **High**: strong target-theme or audience fit plus another useful market, scale or capability signal;
- **Medium**: credible fit with incomplete supporting evidence;
- **Explore**: indirect fit, directory-only evidence or material unknowns.

Preserve server relevance order within a tier. Missing company data is unknown, not negative. Do not invent budgets, event strategy, expansion plans, buying intent, sponsorship interest or willingness to exhibit.

Write one recruitment angle from verified evidence and the organizer's stated value proposition. An angle is a suggested conversation opener, not proof of interest or a sent message.

## Interpret access and coverage

Read each source event's returned `access` and `coverage`:

- `FULL_ACCESS`: reuse existing full access without quoting or purchasing;
- `PREVIEW_COMPLETE_FOR_QUERY`: the free scope fully covered that source query;
- `PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE` or `unlock_required: true`: the source pool is preview-limited;
- missing access metadata: do not guess completeness.

Do not compare raw source-event match totals as if their access scopes were equal. The final Top N is the display count, not proof that only N companies were evaluated or that the full market was covered.

## Deliver the prospect list

Open with the target-event brief, source editions, candidate-pool size before and after deduplication, and returned prospect count.

For every company, use a Markdown table with these columns in order:

1. `#`
2. `Company Name`
3. `Company URL`
4. `Industry`
5. `Company HQ`
6. `Employee Size`
7. `Company LinkedIn URL`
8. `Source Event(s)`
9. `Fit Tier`
10. `Why It Fits`
11. `Evidence`
12. `Exhibitor Recruitment Angle`
13. `Key Unknown`

Label columns in English. Use an unavailable marker for missing fields. Show all verified source events for duplicates. Never call the companies confirmed prospects, committed exhibitors or attendees.

After the table, summarize the strongest prospect pattern, major evidence gaps, exclusions that could not be applied, and one concise coverage statement for the mixed source-event access scopes. Hide handles, cursors, internal statuses, Tool names and validation language.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
