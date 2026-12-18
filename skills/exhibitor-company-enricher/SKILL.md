---
name: exhibitor-company-enricher
description: Enrich and rank exhibitors at a specific trade show with company profiles and evidence for requested products, capabilities, solutions, or technologies. Use when a user asks which exhibitors offer something, wants richer exhibitor company information, compares vendors at an event, or looks for exhibitors using a named technology. Do not use for simple directory paging, arbitrary company-list enrichment outside an event, contact lookup, or attendee verification.
---

# Exhibitor Company Enricher

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Turn a capability, product, solution, or technology question about one trade show into an evidence-backed shortlist of exhibitor company profiles. This is event-scoped research, not arbitrary global company enrichment or full-directory batch processing.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Required scope

Obtain:

- one event edition;
- at least one user-stated product, capability, solution, technology, or use case to match;
- optional explicit country, industry, outcome, and result-count preferences.

If the user only supplies company names without an event, explain that this Skill enriches exhibitors within a specific event and ask for the event. If the user supplies an event but no research criterion, ask what product, capability, solution, or technology should identify relevant exhibitors. Do not turn company names into capability keywords.

If the companies were returned earlier in the conversation with profile fields, reformat those known fields when that completes the request. Do not claim a new batch-enrichment pass that the Tool did not perform.

## Resolve the event

Call `resolve_event` with the user's exact event wording. Set `recency_hint` only when the user explicitly says latest, next, or this year.

- Continue only for one resolved edition.
- For ambiguity, show the useful candidates and ask the minimum edition question. Do not research exhibitors yet.
- For no match, ask for the official event name, year, location, dates, or Lensmor link. Do not choose another event or year.

Reuse the resolved event handle without exposing it.

## Translate the research request

Call `research_event_exhibitors` once for the requested scope:

- `keywords`: only concise product, technology, capability, solution, or use-case phrases the user stated;
- `boost_keywords`: business outcomes such as reducing TCO or improving conversion; these rerank and are not hard filters;
- `country` and `industry`: only explicit hard filters; normalize an unambiguous country name to its uppercase ISO 3166-1 alpha-2 code because the research index uses country codes rather than display names;
- `limit`: the requested shortlist size, maximum 20; omit it when no count was requested.

Do not add adjacent topics, synonyms that narrow or broaden the request, or unstated requirements. Do not fan out into separate directory searches per keyword. The server searches its supported exhibitor evidence, deduplicates candidates, and ranks the shortlist.

Do not put a broad region such as Europe or North America into `country`. Ask for its country membership before applying a region filter.

The returned Top N is the display shortlist, not proof that only N exhibitors were evaluated. Conversely, do not claim the full directory was evaluated unless returned coverage and access metadata prove it.

Treat `matched_keywords` and `match_evidence` as retrieval metadata, not automatic proof that a company offers the complete requested capability. Before labeling a row as a match, check whether its returned description, categories, tech stacks, or evidence substantively support the user's phrase as a whole. For a compound capability, a generic occurrence of only one token is insufficient. Keep supported alternatives separate when the user said “or”; require all essential concepts when they form one named solution or when the user said “and.”

If the Tool returns text-near candidates but none substantively support the requested capability, say that no evidence-backed match was found. Do not manufacture a Top N by repeating the query phrase in the “Matched Capability” column. Show the closest partial candidates only when useful, label them as partial, and state the missing concept for each.

## Interpret evidence and coverage

- `RESOLVED` with `capability_match`: present the ranked companies and the returned match evidence.
- `DIRECTORY_FALLBACK`: do not call the rows capability matches. Explain that capability evidence was unavailable or did not produce a match; show the directory preview only if useful and label it clearly.
- `NO_MATCHING_RESULTS`: use `zero_result_reason`, coverage, and suggested relaxations to explain whether the request was too narrow, the capability index was unavailable, authentication was required, or current data had no matches. Ask before relaxing criteria.

Treat company website, industry, headquarters, employee-size range, categories, tech stacks, buying signals, and linked evidence as facts only when returned. Treat the relevance score as ranking evidence for this query, not an absolute company-quality score. Mark missing fields unavailable. Never infer an exact employee count, unreturned technology, external verification, attendance, sponsorship, or contact identity.

This research call is read-only and does not unlock contacts or charge credits. Read the returned access metadata and add one concise coverage statement:

- reuse `FULL_ACCESS` without quoting or purchasing;
- for `PREVIEW_COMPLETE_FOR_QUERY`, say the accessible range completely covered this filtered query;
- for `PREVIEW_RESULTS_TRUNCATED` or an inaccessible page, say the shortlist reflects the accessible range;
- when access metadata is absent, do not label the population free, full, or unlocked.

Do not call balance, quote, confirmation, event-access purchase, contact search, or contact-unlock Tools. If the user wants an exhaustive full-directory export, hand off to the exhibitor-list workflow; current research returns at most 20 enriched candidates and is not a full-list batch enricher.

## Deliver the enriched shortlist

Render companies as a Markdown table with these columns in order, in English:

1. Company Name
2. Company URL
3. Industry
4. Company HQ
5. Employee Size
6. Company LinkedIn URL
7. Matched Capability
8. Evidence

Add Categories, Tech Stacks, Buying Signals, Country, or Relevance when useful or requested. Preserve server order. Use concise evidence summaries and include source links only when returned. Separate direct evidence from any clearly labeled model interpretation.

State the resolved event, applied match criteria, returned count, and actual coverage supported by metadata. Hide handles, internal statuses, trace data, and validation terminology. Do not turn a zero-result or ambiguity stop into silence: explain the outcome naturally and give the safest next input.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
