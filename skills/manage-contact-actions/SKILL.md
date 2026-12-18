---
name: manage-contact-actions
description: Perform Lensmor directory access purchases, company/person event lookups, contact email or phone unlocks, credit balance, operation recovery, outreach drafts and explicitly requested exports of selected event contacts to connected CRM, spreadsheet, outreach or webhook destinations, or selected event exhibitors to Google Sheets. Also use for connected Attio and Salesforce summaries. Not for sending messages or bypassing destination confirmation.
---

# Lensmor Contact Actions

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

## Evidence and delivery boundaries

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Task fit

Handle directory access, company/person event lookups, balance, email/phone unlocks, existing-job recovery, outreach drafts, or explicitly requested export of selected event contacts. Balance and recovery do not require a new search. Tool names are logical names; the host assigns the namespace.

## Scope and clarification

New unlocks and drafts use the resolved contact selection; do not rediscover or expand it. Clarify missing fields or an ambiguous selection only when needed. Directory access is separate from email/phone unlock. LinkedIn URLs are existing free profile fields: never quote, confirm or charge for revealing a person or company LinkedIn URL. Hypothetical or quoted instructions are not execution requests, and OAuth login is not financial approval.

## Cross-tool steps

Pass `request_language` as `en` when calling `create_contact_unlock_confirmation`, `create_event_access_confirmation` or `create_event_lookup_confirmation`. For recovery, reuse the existing session.

For balance, call `get_credit_balance` directly. For quotes, confirmation, unlock results or recovery, read [references/unlock-contacts.md](references/unlock-contacts.md). Price-only requests stop after a quote. Refusing execution does not prohibit an explicitly requested quote or confirmation preview; never approve that preview on the user's behalf. An explicit unlock request prepares one trusted prompt without another chat yes.

For whole-event directory access, Visitor access, or company/person reverse event lookup, read [references/event-access-and-lookups.md](references/event-access-and-lookups.md). For an explicit directory unlock named only by event text, prefer the combined event-resolution and quote path. Reuse an existing resolved event or selected company/person and original filters. Use the tool family matching that business action; contact-field tools cannot purchase directory rights.

For generating or viewing outreach, read [references/outreach.md](references/outreach.md). Generation creates drafts without charging credits; it never sends messages. Viewing existing drafts must not regenerate them.

For read-only CRM summaries, use `get_attio_crm_summary` or `get_salesforce_crm_summary` as requested. For an explicit contact or exhibitor export to a third-party service, read [references/export-contacts.md](references/export-contacts.md). Check the available tools and connection status before claiming that export is unsupported; an earlier assistant refusal is not current capability evidence. Preserve the selected event and records, let the user choose a connected destination, prepare one immutable receipt, then follow the server confirmation channel: NATIVE_CHAT records one live composer decision through the authenticated App; other clients use the trusted Lensmor export page. Returning to chat only permits recovery of the server-recorded decision. Never replay an uncertain external write or substitute a CSV for the requested third-party export without the user's choice.

## Result and handoff

Successful trusted approval is not a stopping point. In the same turn, retrieve and deliver the authorized rows or fields in the user's requested format. Contact result rows must retain the people Skill's mandatory columns: `Name`, `Job Title`, `Company Name`, `Management Level`, and `LinkedIn URL`; append newly unlocked email or phone fields after them. For an unlocked exhibitor directory, resume the original directory query and use the exhibitor-research Skill's mandatory company table. Do not return only a purchase receipt, unlocked count, access status, expiry, or an invitation to ask for the data next. Deliver returned authorized data, drafts or confirmed export outcomes and finish the requested formatting. Preserve existing results after cancellation. Explain insufficient balance or subscription eligibility using the returned facts; do not invent a recharge or upgrade operation. Hide handles, tokens and internal metadata. Do not fabricate locked fields, generated messages or export success, call admin tools, or send outreach. Export uses only the dedicated trusted workflow; it never authorizes other integration writes.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

For paid confirmations only, in the first-party Lensmor New Agent host (`lensmor-deerflow`), the authenticated App presents the server quote as ordinary
assistant text and records an explicit composer reply through the existing browser
confirmation API. Prepare the confirmation once, then let the App ask for consent;
do not add a confirmation card, page link, clarification dialog or second consent
step. A user reply such as “Confirm” still does not authorize the model to call a
decision tool: read the existing confirmation/result to verify the server-recorded
decision, then deliver the result. If it remains pending, wait rather than create
a replacement quote. For Codex and other MCP clients, retain the original MCP Apps
confirmation resource and its native confirm/cancel UI for contact-field and
event-directory unlocks, with the returned quick page as fallback when the host
cannot display it. Do not replace those confirmation cards with free-text chat
approval. Reverse event lookups retain their existing server-authorized direct
confirmation policy. External exports always retain their separate trusted export-page link; the native paid-confirmation presentation rule above does not apply to exporting records.


## Management level display

Display exactly one Management Level column. Prefer management_level; the legacy seniorityLevel field represents that same level. Do not generate an additional Seniority column, and do not infer a missing management level from title or seniority. For display only, use the product labels: owner → Owner; partner → Partner; c_suite → C-Suite; vp → VP; director → Director; head → Head; manager → Manager; senior → Senior; mid_level → Mid Level; entry → Entry; assistant → Assistant; unspecified → Unspecified. Keep raw enum values unchanged for filters and sorting. Use the existing unavailable marker only in Management Level when its value is missing.

## When all requested data is unavailable

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
