---
name: lookalike-event-prospect-finder
description: Find and rank companies at relevant trade shows that resemble the user's best customers or seed accounts, with explainable shared traits, differences, event evidence, and prospecting next steps. Use for lookalike account discovery, finding companies similar to existing customers at an event, cloning a best-customer profile into trade-show prospect lists, or seed-account-based event prospecting. Do not use for generic ICP ranking without seed accounts, global company search, contact unlocks, or claims of purchase intent.
---

# Lookalike Event Prospect Finder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Find evidence-backed lookalike prospects inside relevant event exhibitor pools. A lookalike is a model comparison between explicit seed traits and Lensmor-returned company evidence; it is not a verified customer relationship, global nearest-neighbor result or buying-intent prediction.

Use logical Tool names; the host assigns their runtime namespace. This is a read-only workflow. Do not check Credits, quote or buy event access, unlock contacts, generate outreach or claim that any action was sent.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the lookalike brief

Identify:

- one to five seed customers or ideal accounts;
- why those seeds are valuable or which traits should be cloned;
- a target event edition, a bounded set of source events, or event-discovery constraints;
- required similarity dimensions, such as product capability, customer problem, industry, geography or company size;
- hard filters and exclusions;
- requested result count and prospecting objective.

At least one decisive similarity dimension must be usable. Product capability, target audience or customer problem is normally more discriminating than headquarters or employee size alone.

If the user supplies only seed names, resolve each with `search_companies` once. The returned company identity, industry, headquarters, country, employee size and personnel count may support firmographic similarity, but they do not establish products, capabilities, customer audience or use cases. Ask one compact clarification question when the requested lookalike analysis depends on a trait that neither the user nor Lensmor supplied. Do not fill that gap from model memory.

When company search returns genuine ambiguity, show the useful candidate names, websites, headquarters and other distinguishing facts, then ask the user to choose. When there is no match, request a domain, LinkedIn URL, headquarters or corrected name. A timeout or service error is not a zero-result response.

Preserve every explicit trait, filter and exclusion. Do not add adjacent markets, technologies or company sizes to fill a quota.

Treat explicit preferences such as "prioritize North America and medium or larger companies" as ranking dimensions. Rank candidates satisfying all stated preferences before candidates missing one, and those before candidates missing both, within each similarity tier. A generic relevance score cannot override the user's priorities. State which preference an exception misses; if fewer qualifying companies are available, return that smaller primary list and keep optional exceptions separate. Never count an exception toward a requested list of qualified matches.

## Select event pools

When the user names event editions, call `resolve_event` once per edition. Continue only with uniquely resolved events. Ask for the minimum correction for an ambiguous or unmatched source; do not silently choose a different edition or series.

When event discovery is needed:

1. call `search_events_v2` with the user's topic, region and dates;
2. use a concise English `topicQuery` when the index requires it, while preserving the user's original meaning;
3. continue a search only with its returned cursor and unchanged filters;
4. select at most five defensible event editions for company research.

Explain why each selected event belongs in the search scope. Do not treat the first event-search page as a final ranking.

## Research candidate companies

For each selected event, call `research_event_exhibitors` once:

- put one to five seed-supported products, technologies, capabilities or solution phrases in `keywords`;
- use `boost_keywords` only for user-stated business outcomes, buyer value or prospecting objectives;
- pass `country` or `industry` only when explicitly required;
- request up to 20 candidates per event.

Do not search a seed company name as if the name were a capability. Do not repeat synonym variants against the same event to manufacture a larger pool. If the Tool returns fewer evidence-supported candidates than requested, return fewer.

Require evidence for the complete concept. A partial token, logical connector or directory fallback is not proof of capability. Use returned description, industry, categories, tech stacks, company size, headquarters, funding round, matched evidence and dated company signals only as available.

## Compare, deduplicate and rank

Deduplicate candidates across events by normalized domain first, LinkedIn URL second and normalized company name only as a fallback. Merge all verified source events and retain the strongest evidence.

Compare every candidate against the same explicit seed profile. Separate:

- **Shared traits**: supported similarities;
- **Material differences**: supported differences or missing evidence;
- **Evidence gaps**: unknowns that Lensmor did not return.

Use qualitative tiers:

- **High similarity**: the decisive product, capability or audience trait matches, plus at least one additional relevant trait;
- **Medium similarity**: a credible core match with a material difference or evidence gap;
- **Explore**: only adjacent, firmographic or directory-level similarity is supported.

Preserve server relevance order within a tier. Missing information is unknown, not a negative. Do not invent a numeric similarity percentage, revenue, customer overlap, event budget, purchase intent or willingness to meet.

Returned `buying_signals` are independent company evidence. They may inform timing or a research next step, but they do not prove that the company is buying the user's product or that event participation caused the signal.

## Interpret access and coverage

Read each research result's `access` and `coverage`:

- reuse `FULL_ACCESS` without quoting or purchasing again;
- treat `PREVIEW_COMPLETE_FOR_QUERY` as complete for that query's free scope;
- identify `PREVIEW_RESULTS_TRUNCATED`, `PREVIEW_PAGE_INACCESSIBLE` or `unlock_required: true` as preview-limited;
- do not guess completeness when access metadata is absent.

The Tool returns at most 20 researched companies per event and has no research cursor. The final list is a ranking within the researched pools, not proof that the full event directory or global market was searched. Do not treat a company that was not returned as a confirmed non-match.

## Deliver the lookalike list

Open with the seed profile, decisive similarity dimensions, event pools, candidate count before and after deduplication, and returned result count.

Whenever companies are returned, use a Markdown table with these columns in order:

1. `#`
2. `Company Name`
3. `Company URL`
4. `Industry`
5. `Company HQ`
6. `Employee Size`
7. `Company LinkedIn URL`
8. `Source Event(s)`
9. `Similarity Tier`
10. `Shared Traits`
11. `Material Differences`
12. `Evidence`
13. `Why It Is a Prospect`
14. `Next Research Action`

Label columns in English. Use an unavailable marker for every missing mandatory value rather than omitting a column. Keep differences and evidence gaps visible; do not write only positive fit claims.

After the table, summarize the strongest lookalike pattern, the largest evidence gap, and one concise coverage statement. Hide handles, cursors, internal status codes, Tool names and validation language from the user-facing answer.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
