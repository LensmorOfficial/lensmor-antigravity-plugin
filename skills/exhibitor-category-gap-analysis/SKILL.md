---
name: exhibitor-category-gap-analysis
description: Analyze underrepresented or missing exhibitor industries and categories in one trade show against a user-defined target mix or comparable benchmark events. Use for organizer category-gap, exhibitor-supply, or show-floor portfolio questions before recruitment. Do not use to generate the prospect-company list, infer exact shares from a Top N or preview, or claim a complete taxonomy when Lensmor lacks comparable aggregation.
---

# Exhibitor Category Gap Analysis

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Identify defensible exhibitor-supply gaps while making the current category and denominator limitations explicit. This Skill produces gap evidence and hypotheses; company recruitment belongs to the exhibitor-prospect workflow.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Define the comparison basis

Require one target event and at least one of:

- a user-defined target category list or target mix;
- one to three benchmark event editions; or
- a prior edition of the same event.

Clarify what “category” means when the user mixes industries, products, technologies, audience segments, or the product's category taxonomy. Use one consistent basis across the comparison. Ask for the target-event data or brief when a new event does not exist in Lensmor.

Do not promise second-level taxonomy or exact percentages merely because the user requests them. Exact deficit counts require a complete comparable denominator and a category value for every included row.

## Resolve and inspect events

Resolve each named edition once. Stop on ambiguity or no match rather than substituting a year or series. Call `get_event` for the target and benchmarks to collect event metadata, coverage, freshness, exhibitor counts, and returned top categories.

Top categories indicate reported prominence, not a full distribution.

## Collect exhibitor evidence

For counts, distributions, or percentages, prefer `get_event_exhibitor_facets` for each resolved event with the same explicit filters and the same `group_by`: `industry`, `industry_l1`, `industry_l2`, or `category`. Copy only known dictionary IDs; never invent them from names. Use its returned `matched_total`, `denominator`, `bucketed_exhibitor_count`, `unbucketed_exhibitor_count`, `aggregation_complete`, `buckets_truncated`, and access scope to establish comparability. A truncated bucket list is not the complete taxonomy even when the aggregation itself is complete.

Use the server's denominator and bucket counts rather than dividing a Top N by event metadata totals. Multi-category companies can appear in several buckets, so category shares may sum above 100%. Do not sum category counts as distinct company totals. Compare full or query-complete populations only under the same filter and category definition; label preview-limited distributions as accessible-scope observations. If aggregation is unavailable, return directional evidence and state the missing population measure.

Use `list_event_exhibitors` to inspect returned industry, headquarters, company size, and identity fields. Continue through exact cursors only when the user asks for broader coverage and access permits it. A full directory can support an industry-level census only when the relevant field is sufficiently populated; missing industry values remain Unknown.

Use `research_event_exhibitors` for a bounded set of user-stated or benchmark-supported product/category hypotheses. Put one to five supported category, product, technology, or capability phrases in `keywords`; do not add adjacent categories. Returned `categories`, `industry`, descriptions, matched keywords, and match evidence can substantiate presence examples and query-level match counts. Because research returns a ranked shortlist of at most 20, its rows are not a full category distribution.

Do not issue many synonym searches to manufacture coverage. Keep comparison queries identical across target and benchmark events.

A timeout, service error, malformed response, or missing result is unavailable evidence, not an empty category. Retry once with the same event and category phrases only when `retryable: true`. Otherwise, or if the retry fails, mark that event/category comparison as unavailable and do not classify it as a gap.

## Classify conclusions

For each category, use one of:

- **Supported gap**: comparable complete evidence shows the target has fewer or no represented companies under the agreed definition;
- **Directional gap**: visible or query-level evidence is weaker in the target, but coverage or taxonomy is incomplete;
- **Not demonstrated**: returned evidence cannot distinguish a true gap from missing index, missing fields, or access limits;
- **No observed gap**: the target has substantive returned evidence for the category, without implying an ideal share.

Only calculate shares and “companies needed to reach X%” when the same complete population, taxonomy, and denominator are available. Never extrapolate a Top 20 research result or a 50-row preview to the entire event.

Unknown or unbucketed records stay unknown. Do not allocate them to the compared categories or claim their classification would narrow a gap, move toward parity or preserve the ranking. They may belong to other categories. Any range must state its hypothetical allocation and taxonomy assumptions; prefer observed counts and the unknown count. Equality between summed bucket counts and the bucketed count does not independently prove mutually exclusive membership.

## Access and limitations

Reuse already-unlocked directories. Do not purchase access solely to attempt an analysis the current schema still cannot support. If full directory access would materially complete an otherwise supported industry-level analysis and the user explicitly requests it, follow the normal exact-event quote and trusted-confirmation flow.

Current MCP provides first-/second-level industry and category aggregation, but completeness is a returned fact, not an assumption. State unbucketed company coverage, bucket truncation, access limits, and incomplete aggregation whenever they limit precision. Top categories in event metadata and ranked research rows remain examples rather than substitutes for the aggregation contract.

## Output

Return:

1. target, benchmarks, category definition, and access comparability;
2. a category evidence table with target evidence, benchmark/target-mix evidence, conclusion class, and confidence limitation;
3. unknown or uncategorized coverage;
4. the strongest supported and directional gaps;
5. the specific data or MCP aggregation needed for exact shares.

Do not include prospect-company recommendations, sponsor conclusions, or organizer CRM claims. If the user wants companies to recruit for an accepted gap, pass the chosen category and event brief to `exhibitor-prospect-finder` as a separate task.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
