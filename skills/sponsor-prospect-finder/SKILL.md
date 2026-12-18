---
name: sponsor-prospect-finder
description: Find and tier sponsor-fit company prospects for a trade show or conference using the organizer's audience, themes, partnership goals, conflict rules, and evidence from selected companies or exhibitors at relevant events. Use for sponsor prospecting, conference sponsorship target lists, brand-partnership candidates, or companies to approach for event sponsorship. Do not claim verified sponsor identity, sponsorship history, package level, budget or intent, and do not use exhibitor status as proof of sponsorship.
---

# Sponsor Prospect Finder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Build a research list of companies whose verified profile and capabilities suggest that they may fit an organizer's sponsorship proposition. Current Lensmor MCP does not expose Sponsor identity, sponsorship relationships, sponsor tiers or sponsorship history. Every result is a **sponsor-fit candidate** and its fit tier is a model inference, not a verified Sponsor relationship.

Use logical Tool names; the host assigns their namespace. This workflow is read-only. Do not check Credits, purchase event access, unlock contact fields, find people, generate outreach or claim a partnership action occurred.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the sponsor brief

Identify:

- the target event or a sufficient new-event brief;
- the attendee or buyer audience and event themes;
- the sponsor's expected value, such as brand reach, category leadership, demos, pipeline or partnerships;
- target sponsor categories or named candidate companies;
- desired result count;
- geography and any material company constraints;
- existing sponsors, exclusivity categories, direct-competitor exclusions and do-not-contact companies;
- optional source events whose exhibitors should form the candidate pool.

Ask one compact question when the audience/theme or candidate source is missing and no defensible proxy analysis can begin. When a source and event theme are available but the sponsor objective is incomplete, continue with a theme-fit proxy, mark activation and commercial fit as unassessed, and request the missing objective after returning useful candidates. Do not infer exclusivity terms, conflict brands or package inventory from an event name.

The target event need not exist in Lensmor. If it is named and the user wants available event context, resolve it once and use `get_event`; otherwise use the organizer's brief without forcing resolution.

## Choose a candidate source

Use sources in this order:

1. a user-provided company list;
2. exhibitors from user-named relevant events;
3. exhibitors from a small set of adjacent events discovered from the organizer's brief;
4. `search_companies` only for named companies or domains that require resolution.

If the user explicitly asks to learn from reference events' sponsors, sponsorship structure, sponsor tiers or sponsor history, state that current Lensmor MCP cannot verify those facts. Unless the user requires verified Sponsor identities, continue with an explicitly labeled **company-fit proxy**: resolve the reference events, research relevant exhibitors, and infer which returned companies have higher sponsorship fit from their company profiles, capabilities, scale, market relevance and plausible activation value. Call this a proxy for sponsor prospecting, never a comparison of actual Sponsor structures. If the user requires verified Sponsor relationships, request their Sponsor lists instead.

`search_companies` is not a global industry-facet finder. Do not use it to pretend that all CRM, cloud or data-platform companies were searched when the user supplied only a category.

For named source events, call `resolve_event` once for each edition and continue only for unique resolutions. Do not call `search_events_v2` for a named source, and do not call `get_event` merely to begin exhibitor research. If a named source is ambiguous or not found, stop that source and request the minimum correction instead of guessing or switching Tools. For genuine source-event discovery, use `search_events_v2` with the user's exact topic, geography and dates, continue only with the returned cursor and unchanged filters, then select at most five defensible source editions.

For each source edition, call `research_event_exhibitors` once with one to five sponsor-category, product, capability or technology phrases. Use `boost_keywords` only for explicit audience or activation outcomes. Request up to 20 candidates per source event. Do not repeat synonym searches to fill a quota.

Exhibitor status proves only that Lensmor associates the company with the source event as an exhibitor. It may support candidate discovery and a sponsorship-fit inference, but it does not prove that the company sponsored that event or wants to sponsor the target event.

## Validate company evidence

Use returned:

- industry and categories;
- product, capability and description evidence;
- tech stacks;
- company headquarters and country;
- employee size and funding round when present;
- dated buying signals and their summaries;
- user-provided sponsor, exclusion and conflict facts.

Current research schemas support structured industry/category IDs, revenue ranges, employee-size ranges, headquarters, technology-stack and funding-stage filters. Use only fields and exact enum values exposed by the connected tool schema, and only when stated by the user. Do not invent dictionary IDs, exact revenue or missing returned values. A supported filter does not prove that every company has the corresponding field populated.

Require evidence for the user's complete concept. A partial word, company name association or logical connector is not sufficient. Return fewer qualified candidates instead of filling the requested count with weak matches.

## Deduplicate and apply conflicts

Deduplicate with normalized domain first, company LinkedIn URL second and normalized company name as a fallback. Preserve all source events and strongest evidence.

Apply only exclusivity terms supplied by the user. If the user provides the exclusive sponsor and protected category, use returned company products, capabilities and categories to infer **probable competitive overlap** and explain the evidence; label this as a model assessment rather than a contractual fact. Do not infer that an agreement is exclusive or that a category is protected. If neither the protected sponsor nor protected category is supplied, request them before excluding candidates.

If the user supplies sponsor lists from reference events, retain their supplied Sponsor relationship as user-provided evidence. Without such a list, never substitute Lensmor exhibitor rows for a Sponsor list or claim to have compared sponsorship structures.

## Tier sponsor fit

Use qualitative sponsor-fit tiers, not likelihood of purchase, calibrated probabilities or real sponsorship packages:

- **Strong theme fit**: strong supported audience/theme relevance and a plausible activation idea;
- **Potential fit**: clear relevance with a material audience or product-evidence gap;
- **Explore**: plausible adjacency that needs validation.

These tiers describe evidence for research relevance only. Keep commercial fit, budget and willingness explicitly unassessed unless directly evidenced. Do not label an account "High likelihood" merely because its product fits the event theme.

Assess only applicable dimensions:

- audience access value;
- theme and category relevance;
- plausible activation use case;
- target-market alignment;
- returned company strength and evidence confidence;
- organizer-provided conflict compatibility.

Do not turn funding, employee size or buying signals into proof of sponsorship budget or intent. Suggested activation ideas and approach angles are recommendations, not verified company plans.

## Interpret access and coverage

Read `access` and `coverage` for every source-event research result. Reuse existing full access, distinguish query-complete free coverage from preview-limited results, and do not purchase access automatically.

Mixed access scopes make candidate pools uneven. Do not compare raw counts as equal market coverage. State how many source events were considered, how many were deeply researched, how many returned candidates, and how many companies remained after deduplication and evidence filtering.

## Deliver the sponsor-fit list

Open with the event audience, sponsor objective, target categories, candidate sources and applied conflict rules.

For every company, use a Markdown table with these columns in order:

1. `#`
2. `Company Name`
3. `Company URL`
4. `Industry`
5. `Company HQ`
6. `Employee Size`
7. `Company LinkedIn URL`
8. `Candidate Source`
9. `Sponsor-Fit Tier`
10. `Audience / Theme Fit`
11. `Suggested Activation or Partnership Angle`
12. `Evidence`
13. `Conflict / Competitor Assessment`
14. `Risk / Unknown`

Label columns in English and use an unavailable marker for missing fields. If no company meets the evidence threshold, explain the exact scope and ask before relaxing it.

After the table, state clearly that results are sponsor-fit research candidates rather than verified sponsors. When reference-event Sponsor data was requested but unavailable, explain that the ranking is a company-fit proxy built from verified company and exhibitor evidence, not actual Sponsor-structure analysis. Summarize missing Sponsor-history data, unresolved conflict inputs and one concise access-coverage statement. Hide handles, cursors, internal statuses, Tool names and validation language.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
