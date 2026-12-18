---
name: exhibitor-list-extractor
description: Find, extract, filter, or export the exhibitor list for a specific trade show from Lensmor or user-provided official directory content. Use when a user asks for an event exhibitor list, trade show vendor list, participating companies, exhibitors by country or keyword, more directory pages, or the complete exhibitor directory. Do not use for ICP ranking, contact research, or inferring attendees, sponsors, or speakers.
---

# Exhibitor List Extractor

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Produce a usable list of companies represented as exhibitors at one identified event. Keep the event edition, source, filters, access coverage, and requested output format explicit.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Choose the source branch

- If the user supplies pasted directory text, a readable page, or an attached file, extract from that material. Preserve source URL or filename, booth, and original row text only when present; mark missing values unavailable rather than inferring them.
- If the user gives an event name or asks Lensmor to find the list, use the Lensmor branch below.
- Do not silently merge external and Lensmor rows. If both are useful, label them as separate sources and explain any deduplication.
- If an external URL cannot be read in the current host, say so and offer to use the event name with Lensmor or accept pasted/file content. Do not claim to have parsed an inaccessible official page.

Directory inclusion supports an exhibitor relationship for that event edition. It does not by itself prove that a person attended or that the company was a sponsor, speaker, customer, or qualified lead.

## Resolve the event

For the Lensmor branch, call `resolve_event` with the user's event wording. Set `recency_hint` only when the user explicitly says latest, next, or this year.

- Continue only when one edition is resolved.
- If multiple series or years remain, list the useful candidates and ask the smallest question needed to select one. Do not list exhibitors yet.
- If no edition matches, say what Lensmor could not find and ask for the official name, year, location, dates, or Lensmor link. Do not switch to a different event or year.

Reuse the returned event handle throughout the request. Never expose it.

## List and paginate

Call `list_event_exhibitors` with the resolved event handle and only the filters the user requested:

- put a country in `country` and an exhibitor/company text filter in `keyword`; normalize an unambiguous country name to its uppercase ISO 3166-1 alpha-2 code, such as `US`, `DE`, or `CN`, because the directory index uses country codes rather than display names;
- send `limit` only when the user requested a count, with a maximum of 50 per page;
- continue with the exact returned `next_cursor`; never edit it, invent it, or replace it with a page number;
- preserve the event, country, and keyword on every continuation;
- keep server order and numbering across pages;
- stop when the requested count is reached, `next_cursor` is absent, or the returned access window says the next page is inaccessible.

Do not remove or loosen filters to collect additional free rows. Deduplicate only across pages or sources, preferring the exhibitor handle when available, then exact website/domain, then normalized company name. Do not collapse different companies merely because their names look similar.

Do not convert broad regions such as Europe, North America, or Southeast Asia into one country value. Ask which countries to include, then run each confirmed country as a separate preserved scope if the user wants several.

For zero results, read `zero_result_reason`, coverage, and suggested relaxations. Explain whether the query was too narrow, the directory was unavailable, authentication is required, or the current data had no matching rows. Ask before changing scope.

## Respect directory access

Ordinary resolving and listing are read-only. Never query credit balance merely to decide whether the event is unlocked.

- `FULL_ACCESS`: reuse it and continue the requested pagination without quoting or purchasing again.
- `PREVIEW_COMPLETE_FOR_QUERY`: deliver the complete filtered result and state that the free accessible range covered this query.
- `PREVIEW_RESULTS_TRUNCATED` or `PREVIEW_PAGE_INACCESSIBLE`: deliver the accessible rows and state that the remaining directory requires access to this exact event.
- Missing access metadata: describe only the rows actually returned; do not guess that the directory is free, complete, locked, or purchased.

If the user requests all exhibitors but has not explicitly authorized an unlock, do not infer financial consent. Show the accessible preview and ask whether they want an access quote for the resolved event.

If the user explicitly requests an unlock or, after seeing the limitation, explicitly agrees to unlock:

1. Call `quote_event_access` with that event and `EVENT_ACCESS`.
2. If the request was price-only, show the quote and stop.
3. Otherwise call `create_event_access_confirmation` with the returned quote so the user can approve the exact scope and credits through the trusted prompt. Never approve it for the user.
4. Wait for the trusted Lensmor confirmation page or supported native prompt to record the user decision. A chat reply never substitutes for that decision. Do not send an approval boolean or a confirmation decision through a model tool.
5. Follow the returned result handle with `get_event_access_result` only when needed. After approval, resume the original listing with unchanged filters and pagination intent.

A paid account or prior login is not financial consent. A declined, cancelled, expired, or uncertain confirmation ends that attempt; do not create a replacement quote or retry a possible charge.

## Deliver the list

Render returned companies as a Markdown table unless the user requested a downloadable format that the host can create. Use these columns in this order, in English:

1. Company Name
2. Company URL
3. Industry
4. Company HQ
5. Employee Size
6. Company LinkedIn URL

A sequence column may come first. Append requested fields such as Country, Booth, Source, or Original Text after the six core fields. Map employee size only from the returned product range and never infer an exact employee count. Use a consistent unavailable marker for missing values.

Before or after the table, identify the event edition and applied filters. End with one natural coverage sentence stating whether the result is a supplied-source extraction, full accessible directory, complete filtered preview, or limited preview. Hide handles, cursors, internal statuses, trace data, and validation terminology.

This Skill does not rank companies against an ICP, research capabilities, find people, unlock contact details, or infer audience composition.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
