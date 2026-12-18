---
name: event-prospect-list-enricher
description: Clean, deduplicate, resolve, and enrich a user-provided trade-show prospect list with Lensmor company and contact summaries. Use for uploaded or pasted exhibitor, attendee, target-account, or lead tables that need firmographics, current role summaries, LinkedIn URLs, and explicit unmatched or ambiguous rows. Do not use to discover new event prospects, rank exhibitors, scrape an external directory, or write to a CRM.
---

# Event Prospect List Enricher

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Turn a user-provided list into a cleaner research table without losing provenance. Lensmor resolution supplements the user's rows; it does not prove that a person attended, that a company exhibited, or that a private CRM status is current.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain matches a stored record, not a verified legal entity or corporate group. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Reviewing availability and a quote is free; only a separately confirmed unlock can spend credits. A request not to spend credits does not mean the user declined a free availability review. Mention the table's Enrich control as the place to review availability and cost before deciding, without promising a value will exist after purchase.

When explaining an interactive table, describe its actual controls: choose Enrich Email, Enrich Phone, or the selected-row action, review the quote, then use Cancel or Confirm unlock. Do not tell users to type "confirm" for a table-button workflow or offer to recreate a table that already has these controls. A quote reports the current chargeable/skipped scope and price; it does not guarantee that a usable phone/email value will be returned. Other hosts may expose a different trusted confirmation surface; describe only the surface that host actually provides.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Require an input list

Use a table, CSV, spreadsheet, attachment, or pasted rows supplied by the user. Identify whether each row is primarily a company, a person, or both, and capture requested output fields. Preserve the original row number and original values.

If the user has not supplied a list, ask for it rather than discovering companies from an event. If the user supplies an external event URL or PDF and asks for extraction, use the directory-extraction workflow first; this Skill begins once usable rows exist.

For a multi-row company list on a deferred-tool host, discover `research_target_accounts` first; discover `create_data_export` in the same step when CSVs are requested. Use the single-company fallback only when the batch Tool is absent from Tools/list or a returned successful cursor requires pagination. Do not preload the fallback resolution/search tools merely to check availability.

When `research_target_accounts` is available in Tools/list, send up to 25 parsed company rows per read-only batch, with unique original `row_id` values and supplied company name, domain, LinkedIn URL, headquarters, industry, and company type. Set `include_contacts` only when contacts are requested. It audits coverage; it does not upload a file, persist an import, unlock fields, or verify attendance. For larger files, disclose the row count and processed batches. Never process an undisclosed prefix and claim the whole file is enriched. If this optional Tool is not advertised in Tools/list, use the single-company workflow below. A runtime failure is not tool absence: respect its retryability and do not run the same failed scope through single-company alternatives.

Prefer the native readable Markdown companion for uploaded binary workbooks when available. Read enough to establish the complete row count and fields once; do not repeatedly decode the XLSX or re-read an already complete source.

When the batch completes, reuse its company handles, contact rows, counts and statuses. The single-company steps below are a fallback, not a second mandatory pass. Do not re-query successful matched or unmatched domains merely to confirm the same audit. Retry only actual read errors or explicitly requested identity checks. If CSVs are requested, materialize the returned resolved company contact scopes immediately, before optional event diagnostics. Reuse each exact company handle and unchanged filters; finish the requested receipts and delivery before exploring broader scopes.

## Finish the first delivery before expanding

Follow the batch `delivery_guidance`: preserve exact profile cells and give one usable stored-contact table with the five profile columns. Treat the UI's Email/Phone states as authoritative; do not call every redacted value "locked" or infer a person's country from company headquarters. Quote prices only when the user asks about unlocking; never turn a pricing summary into a contacts deliverable.

Include every original account row, including unmatched rows, in the final audit table so the host can save the complete table CSV. For `contact_total: null`, show "Not queried" (or "Read unavailable" for `contact_status: ERROR`), never zero: no contact query was completed. Use zero only for a successful contact read returning zero. Base each review-note cell on that row's `evidence_notes` and `assessment`; do not add parent/brand relationships from familiar domain or LinkedIn words. Per-company contact exports are additional deliverables, not a substitute for the original account audit. Say "no exact match returned in this query"; do not infer that a company is absent from all Lensmor records or that an entire industry has thin coverage. Internal receipt IDs such as [r13] are not usable customer citations; describe the actual Lensmor result and saved filename instead.

Complete requested CSV calls before optional broader name searches. Do not retry all unmatched accounts by name after an exact-domain batch. When a requested event query is empty, report its filters and coverage gap, complete the account/contact deliverables, and offer one bounded next research step. Do not consume the whole turn exploring successively wider scopes.

For an agency with an unknown end-client ICP, deliver research priorities (identity review, coverage gaps, role validation), not a claim that available contacts are qualified buyers. State missing ICP briefly and continue the useful coverage work. Keep business progress updates concise; do not narrate schema discovery or internal tool names.

## Normalize before resolution

Normalize whitespace, casing, URL forms, and obvious company suffixes while preserving originals. Use deduplication keys in this order:

- company: exact domain, company LinkedIn URL, then normalized name plus headquarters;
- person: contact or personnel handle when already present, LinkedIn URL, then normalized name plus company.

Keep possible duplicates separate when the identity is not strong enough. A shared domain can represent several brands or subsidiaries: retain each original row, especially when LinkedIn company pages differ. Do not merge similarly named subsidiaries, regional entities, or people by name alone.

## Resolve companies

For each unique company row, call `search_companies` once, preferring an exact user-supplied domain over a name keyword.

- Accept a unique exact-domain group or unique exact-name company when no domain was supplied. Preserve differing original and canonical brand/group names. A sole fuzzy candidate is still ambiguous; never treat a school, another industry's business, or a conflicting domain as the target account because it is the only result.
- For `SCOPE_AMBIGUOUS`, retain the candidate distinctions and ask the user to choose; do not select the first result.
- For no match, keep the original row and mark it unmatched. Request only fields absent from that row. If its domain, LinkedIn URL and headquarters were supplied, propose verification of those exact values rather than asking the user to supply them again.

The batch Tool returns `MATCHED`, `NEEDS_REVIEW`, `UNMATCHED`, or `ERROR` per original row. Respect those states; do not override a LinkedIn identity conflict or silently name-search a different domain into a match. `complete` means the disclosed batch had no read errors, not that all accounts matched or the campaign is ready.

Use the MCP row `identity_evidence` as the claim boundary. `MATCHED` means a stored-record match; neither same-company nor different-company identity is established by this tool. Do not describe a result as a wrong entity, likely unrelated, or a wrong domain based on names, headquarters or URL words. A no-match cannot justify domain correction or list clean-up. Preserve the original values and propose independent relationship verification when needed. A difference between supplied and stored headquarters, country, brand name, or LinkedIn metadata is an identity-review flag. It does not prove that the entities are unrelated, separate businesses, parent/subsidiary, or the same legal company. State the relationship as unverified unless returned evidence explicitly establishes it. Missing event coverage is not proof of absent attendance.

Use only returned company name, website/domain, industry, headquarters/country, employee-size range, personnel count, and LinkedIn URL. Never infer an exact employee count or missing firmographics.

## Resolve people when requested

When a row contains a person and company, resolve the company first, then call `search_company_contacts` with that company handle and the person's name in `keyword`. `resolve_company_contacts` may combine these steps for a single clear domain/company request, but it must not hide company ambiguity.

For a contact result table, use Name, Title, Company, Management level and LinkedIn as the five profile columns. Put identity/geography warnings outside the company/name cells. Describe Email/Phone availability as unchecked unless an authenticated field result explicitly confirms locked, unavailable or unlocked. Redaction alone does not establish any of those states; the host adds its authenticated Enrich fields and controls.

Use returned name, title, company, department, management level, seniority, LinkedIn URL, and contact unlock state. Treat these as Lensmor's current stored summaries, not independent real-time verification. Do not unlock email or phone fields as part of enrichment unless the user separately requests those exact fields and authorizes the normal contact-unlock flow.

For batch results, report `contact_status`, `contact_total`, and `contact_next_cursor`. Continue with `search_company_contacts` using the returned company handle and identical filters when more rows are needed. A contact read error keeps the company's match but does not mean zero contacts. Company-summary personnel counts may lag; use the contact query's total for measured contact coverage.

When the live `create_data_export` schema supports `company_contacts` and a downloadable full company contact list is requested, reuse the exact returned company handle and contact filters. It retrieves all authorized pages, preserves locked fields, and creates a private CSV through the existing Files workflow. Present saved files by their descriptive names and actual availability; let the host show authenticated download cards. Opaque company/contact handles and file IDs belong in tool calls, not a customer-facing receipt table. It is not a ranked shortlist, full target-account workbook, or CRM export. On older schemas, use native file creation for the audited results and disclose its actual scope; never invent an unsupported export kind or saved-file receipt.

A timeout, service error, malformed response, or missing result is a Tool failure, not an unmatched row. Retry once with the same identity inputs only when `retryable: true`; otherwise, or if the retry fails, mark the row **Not processed — Tool unavailable** and keep it out of unmatched-rate calculations.

## Status model

Assign each original row one status:

- **Record matched**: one exact stored record, with legal identity and contact affiliation limitations retained;
- **Ambiguous**: several plausible candidates need selection;
- **Unmatched**: no current Lensmor candidate;
- **Duplicate**: strong identity key points to another original row;
- **Partial**: company resolved but requested person or field did not.

Missing profile values remain unknown; they are not negative signals. Unchecked contact fields must not be labelled unavailable.

## Output

Return a row-preserving table with original row ID, normalized company/person, resolved identity, requested enrichment fields, resolution status, and a concise evidence note. Follow with:

- deduplication summary;
- resolved, ambiguous, unmatched, partial, and duplicate counts;
- rows requiring user confirmation;
- fields Lensmor could not substantiate;
- the processed batch and any remaining rows.

Do not add ICP priority, meeting value, outreach copy, CRM stages, or event-relationship claims unless the user invokes the corresponding separate workflow.

## ABM and event strategy handoff

When the user also requests an ABM campaign, hand these audited rows to the ranking/meeting-list workflow. For an agency, distinguish the agency's service offering from its end-client's product and buyer roles. If the end-client ICP is unknown, deliver coverage and conditional role suggestions, not invented buyer-fit scores. Flag region-specific titles such as UK/EU Sales before prioritizing for an Australian campaign.

Keep official external event recommendations separate from Lensmor event coverage. An official future event date does not establish a Lensmor directory record, target-account participation, or a contact's registration. Empty Lensmor queries mean only that no record was returned under the requested filters. When `empty_result_guidance.coverage_assessment` is `NOT_ASSESSED`, do not call this a coverage gap, weak sector coverage or a missing dataset. Preserve the original country and date window in every proposed next step: do not suggest removing dates or broadening to unrelated topics. Offer at most one optional official-calendar check with the same geography and dates, clearly separate from stored Lensmor results. An organizer registration list may contain people Lensmor has not captured. Report target-list match counts separately from event-query outcomes; neither establishes platform-wide coverage.

## Final evidence review

Before returning the audit, check every conclusion against the returned `coverage_assessment` and row `input`:

- Report the match rate for the supplied rows only. The cause of a non-match is unknown. Remove speculation that an industry, country, private companies or family businesses have thin, sparse or typical data coverage. A sample does not measure platform-wide market coverage.
- A domain or LinkedIn slug is an identity clue, not evidence of a parent company, brand split or legal relationship. Label the relationship unverified, including for unmatched rows.
- Do not ask the user to provide fields that are already in the source. Mention precisely which rows lack a field, or propose a specific identity check using the supplied evidence. Never promise that supplying LinkedIn URLs guarantees a match.
- If buyer roles are unknown, call the contacts research candidates. Do not call the accounts contact-ready, qualified or ready for sequencing.
- End with the smallest useful next business decision: the end-client product and target buyer responsibilities, or an unresolved identity choice. Use disjoint research-action groups: accounts requiring identity review must not simultaneously appear in an outreach-ready or highest-priority group. A failed event query remains a disclosed partial deliverable; explain the unavailable research in business terms without mentioning retry flags or index internals.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
