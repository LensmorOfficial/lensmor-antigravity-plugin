---
name: pre-event-meeting-list-builder
description: Build and prioritize a pre-event meeting or appointment target list for one trade show using the user's ICP, target company profile, desired roles, and meeting objective. Use when a user asks who to meet at a conference, wants a trade show appointment list, needs the best contacts to approach before an event, or asks to unlock selected recipients' email or phone details. Do not use for mapping one account's buying committee, ranking exhibitor companies without people, writing outreach copy, checking calendars, or claiming meetings are booked.
---

# Pre-Event Meeting List Builder

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Create a ranked list of people worth inviting to meetings before one identified event. `Meeting candidate` means a contact is worth approaching; it does not mean the person is confirmed to attend, has calendar availability, accepted an invitation, or has been booked.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Required scope

Before any Lensmor call, confirm that the request contains all four business inputs: an event edition, a target company or industry profile, a target role or job family, and a meeting objective. Also capture the desired count when supplied.

If any of the four business inputs is missing, do not resolve the event or start contact research yet. Ask one compact combined question for only the missing inputs. Preserve exclusions, exact-match requirements, geography, seniority, and count. Do not invent adjacent ICP criteria.

## Resolve and research

1. Call `resolve_event` with the user's event wording. Set `recency_hint` only when the user explicitly says latest, next, or this year.
2. Continue only for one resolved edition. If ambiguous, show the useful editions and ask the minimum question. If unmatched, ask for the official name, year, location, dates, or Lensmor link. Do not choose another edition.
3. Call `research_event_contacts` with the resolved event handle, the user's company or industry meaning in `company_topic`, and the user's role meaning in `role_topic`. Preserve the original language and meaning in both topics, as required by the current tool schema. Preserve every hard criterion and AND/OR relationship; do not add translations, synonyms, or adjacent criteria as replacement search topics.
4. Set `auto_broaden=false` unless the user explicitly permits wider matching. Use `match_mode=strict` for exact-match language; otherwise use `balanced`. Do not use `broad` or web enrichment by default.
5. Pass the requested result count when it is at most 50. The Tool can return at most 50 ranked contacts; for a larger request, research 50, disclose the cap, and do not imply exhaustive coverage.

If the user explicitly requests several distinct role families, keep them separate rather than combining them into one strict phrase. Use no more than three calls, state the allocation per role family, preserve every original filter, and deduplicate by contact handle, LinkedIn URL, then normalized name plus company.

For zero results, read the returned reason and suggested relaxations. Explain whether the role/company scope was too narrow, the index was unavailable, authentication is required, or the current data contained no match. Ask before widening anything.

## Score meeting value

Rank only returned contacts. Use one 100-point rubric:

| Dimension | Weight | Evidence |
|---|---:|---|
| Company and ICP fit | 35 | Company match type, match evidence, and user-stated hard criteria |
| Role and meeting-objective fit | 30 | Job title, department, role evidence, and relevance to the requested conversation |
| Seniority and influence proxy | 15 | Returned management level; title is only a proxy, not proof of authority |
| Evidence confidence | 10 | Exact/high/medium/low match confidence and completeness of supporting evidence |
| Outreach feasibility | 10 | Returned LinkedIn URL or an already unlocked authorized contact field |

Award points only for returned evidence. Missing fields are unknown, not automatically negative. Do not claim a person owns budget, attends the event, or wants a meeting from title or match data alone. Ignore evidence that matches only a logical connector such as `and`, `or`, or `OR`; it is not company or role evidence. A qualified contact must have evidence supporting one complete allowed company-topic branch and one complete role topic. For a multi-word concept, an isolated generic token is insufficient: `EV` alone does not prove `EV telematics`, and `business` alone does not prove `business development`. An OR query is satisfied by either complete branch, not by one word from a branch. Accept an explicit phrase match or several returned evidence fields that jointly establish the same meaning; for example, a returned software industry match plus fleet category or description evidence jointly supports `fleet management software`, while EV evidence without telematics does not support `EV telematics`.

Suggested meeting angles are proposed questions, not discovered responsibilities. A Sales Manager title does not establish partnership ownership, commercial-terms authority, or technical integration duties; a VP title does not establish that this person is the strategic partnership decision-maker. Phrase these as "ask whether they handle partnership discussions" or "confirm who owns integrations" when evidence is missing. Do not place unsupported ownership claims in table cells and then rely on a general disclaimer below the table. Distinguish literal role matches from adjacent senior roles, and do not count the latter as strict matches.

Group qualified results into `P1` highest-fit people and `P2` useful secondary or multithreading contacts whose evidence is still sufficient. Use `P3` only for a user-requested exploratory appendix and do not count it as qualified. Exclude connector-only and partial-phrase matches from the main list. Do not fill the requested count with weak matches; return the actual qualified number.

Read the source-field excerpts in combined company evidence, not just its concept label. A category for fleet management plus unrelated testing/simulation software does not establish a fleet-management software product. Generic account executives without returned management-level or leadership-title evidence do not satisfy a request for leaders. Exclude these from the qualified list instead of treating server match scores as proof. If the source text leaves the product relationship unknown, state the gap and keep that contact out of the requested count.

IoT connectivity serving the fleet/logistics vertical does not by itself establish fleet-management software. Wireless networking with fleet or eMobility categories also remains adjacent unless the returned text explicitly supports a fleet-management software product or EV telematics. Aeris-style connectivity and Ericsson-style networking must not fill the primary meeting quota on those adjacent signals. P2 still requires the complete ICP; never label an adjacent candidate qualified and then explain that its required product remains unknown. When fewer than ten pass, return the smaller exact number.

## Understand coverage

Use the contact query's `access` as the authority for the returned query. Event-level `coverage.visible_exhibitor_count` and `actual_exhibitor_count` count companies, not contacts, and do not mean that research was limited to the first N companies. The preview cap applies to matching contacts after filtering. If `actual_total=0`, `remaining_locked_count=0` and `unlock_required=false`, state that the current query completed with no matches; do not claim that paying would reveal matches or is required to complete this zero-result query. Distinguish this from an unverified locked full directory.

The server already expands supported Chinese role families to English titles. A Chinese input by itself is not evidence of a language mismatch. Read `query_interpretation` when returned; do not propose a translated retry as a broader search or repeat the same query under a different language. Ask about changing actual requirements only when that would help the user. Keep a zero-result answer concise and omit internal error/status codes.

When the zero-result query says `unlock_required=false`, finish with the current zero count and evidence gaps. Do not add event-access purchase or full-directory unlock as an option in a clarification card. Only a material preview restriction on this contact query can support that option.

The final Top N is a displayed shortlist, not the population evaluated. Read the access metadata:

- `FULL_ACCESS`: rank the accessible full-event query scope and do not repurchase it;
- `PREVIEW_COMPLETE_FOR_QUERY`: say the accessible range completely covered this filtered query;
- `PREVIEW_RESULTS_TRUNCATED`: deliver a preliminary shortlist from the visible scope and state that better candidates may remain outside it;
- `PREVIEW_PAGE_INACCESSIBLE`: explain that the requested range is outside current access;
- missing access metadata: state only the returned count and do not guess whether the result was free, full, or unlocked.

If the user explicitly wants the best contacts across the full event and preview limits materially prevent that claim, offer event access for this exact edition. Do not start it automatically. On explicit authorization, use `quote_event_access` with `EVENT_ACCESS`, create the trusted confirmation, follow `get_event_access_result` after approval, and rerun the original contact research with unchanged criteria. Event-directory access and contact-field unlocks are separate products.

## Optional email or phone unlock

Building the list is read-only. LinkedIn URL is free. Writing a future email also does not require an address.

Only when the user explicitly requests email or phone values for specific selected contacts:

1. keep exactly that selection; do not add people;
2. call `quote_contact_unlock` for email or `quote_contact_phone_unlock` for phone;
3. present the returned selected count, chargeable count, skipped count, current quote, and balance snapshot;
4. for a price-only request, the final answer must explicitly include the returned unit price, selected count, chargeable count, skipped count, total quote, and balance snapshot, then stop after the quote;
5. otherwise create the trusted confirmation for that quote and never approve it for the user;
6. after trusted approval, read the existing result and merge only authorized fields into the same meeting list.

The quote already includes a balance snapshot, so do not call balance first by default. A paid account, login, or prior use is not consent to charge. Cancellation, decline, expiry, insufficient balance, or uncertain execution ends the attempt without changing the selected list or creating a replacement quote.

## Deliver the meeting list

Deliver one final ranked contact table. For a requested priority 10 list, its downloadable CSV must contain exactly those 10 selected people in the same ranked order, or the smaller qualified count; preserve every authorized table column. Separate role-family searches and company/exhibitor lookups are analysis inputs, not extra tables or CSV attachments. Do not create or deliver files for intermediate or zero-row searches. Do not call `create_data_export` with broader source filters to represent this selected set: that tool materializes the whole query and cannot encode a model-selected shortlist. Use the native host's final-table CSV, or an already available file-generation mechanism for precisely the selected rows; do not create a duplicate file or invent storage success. A whole-query export is appropriate only when the user separately requests that complete query as the final deliverable.

State the resolved event, ICP, role, meeting objective, candidate-pool count, qualified count, and displayed count. Return a Markdown table with these columns:

1. Priority
2. Meeting Value Score
3. Name
4. Job Title
5. Company Name
6. Management Level
7. LinkedIn URL
8. Company/ICP Evidence
9. Role Evidence
10. Suggested Meeting Angle
11. Outreach Feasibility

Keep the five person fields intact and use a consistent unavailable marker. After the table, explain scoring tradeoffs, important evidence gaps, and one concise access statement. Keep unlocked email or phone in additional columns only when the result explicitly authorizes them.

Do not expose handles, cursors, internal statuses, Tool names, Skill rules, validation language, or claim that Lensmor sent outreach or scheduled a meeting.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## Contact research inputs

When using `research_event_contacts`, reuse `event_handle` when resolved; if no resolution has been attempted, use `event_keyword` and a user-supplied `event_year`. Never use keyword resolution as a fallback after a non-retryable resolution failure. Preserve the original language in `company_topic` and `role_topic`. Set `auto_broaden=false` and `use_web_enrichment=false` unless the user explicitly authorizes the respective expansion. Use `match_mode=strict` for exact requirements and `balanced` otherwise; use the requested `limit` up to 50 or the tool default of 20. Do not send unsupported location, seniority, cursor, or pagination fields to this ranked-research tool.


## Management level display

Display exactly one Management Level column. Prefer management_level; the legacy seniorityLevel field represents that same level. Do not generate an additional Seniority column, and do not infer a missing management level from title or seniority. For display only, use the product labels: owner → Owner; partner → Partner; c_suite → C-Suite; vp → VP; director → Director; head → Head; manager → Manager; senior → Senior; mid_level → Mid Level; entry → Entry; assistant → Assistant; unspecified → Unspecified. Keep raw enum values unchanged for filters and sorting. Use the existing unavailable marker only in Management Level when its value is missing.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
