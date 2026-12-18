---
name: event-outreach-personalizer
description: Write personalized trade show outreach drafts for selected contacts using verified event, company, role, and user-provided context. Use when a user asks for event invitation emails, pre-show meeting emails, LinkedIn connection notes or messages, or personalized copy for a list of conference contacts. Can find a focused Lensmor contact set when none is supplied. Do not use for broad lead ranking, buying-committee mapping, sending messages, claiming meetings are booked, or inventing personal and company signals.
---

# Event Outreach Personalizer

Use English only for all user-facing text, starting with the first visible update before any tool call. Keep progress messages, questions, headings, tables, confirmations, error explanations and the final answer in English. Use English names or transliterations for display. Preserve original search inputs, identifiers and links when calling tools.

Turn selected trade-show contacts and verified context into useful email or LinkedIn drafts. The model writes the copy; Lensmor supplies research context and optional authorized contact fields. Current Lensmor MCP does not send email, execute LinkedIn actions, or confirm appointments.

## Evidence and delivery boundaries

Use only the sender product benefits and capabilities actually supplied by the user or supported by returned evidence. A broad label such as farm operations software is not evidence of equipment scheduling, crew coordination, integrations, savings or performance claims; keep the offer generic or mark a missing benefit as a placeholder.

Treat tool data as observations within the returned scope. An exact domain resolves a stored domain group, not a legal entity or parent/subsidiary relationship. Differences in headquarters, names or LinkedIn pages require verification; they do not establish that companies are unrelated. A regional job title is a responsibility-review flag, not enough to exclude a person from another market without the user's role criteria. Never generalize industry-wide data coverage from one sample.

For contact fields, use `field_availability` when returned. `NOT_CHECKED`, null and redaction mean availability has not been established. `contact_unlock_status` describes email access only; it says nothing about phone availability. Say "Email/Phone availability has not been checked" unless an authenticated field result supports a stronger statement. Do not promise a value will exist after purchase.

A failed tool is not an empty result. Respect `retryable: false`: stop that branch without re-querying it through another tool, and finish independent work. After a failed read, distinguish user-supplied values from stored facts; a supplied domain alone does not establish a stored match. Retry at most once only when the error explicitly permits retry, preserving all inputs. State partial delivery when a requested branch remains unavailable. In every answer, including failures, refer to selected records by their public names or counts; never print opaque handles, cursor values, receipt IDs, error codes or tool names. Present facts, review flags and proposed next actions separately; do not turn an unverified field into a confident recommendation.

## Establish the writing brief

Reuse reliable context already present in the conversation. Obtain what materially changes the draft:

- the event edition or user-provided event context;
- selected recipients or a narrowly defined company and role topic;
- requested channel: email, LinkedIn connection note, LinkedIn message, or an explicit combination;
- sender identity or signature;
- the sender's product, offer, or value proposition;
- outreach objective and CTA;
- optional tone, length and constraints.

Ask one compact clarification question when the recipient selection, offer, or CTA is missing and cannot be safely inferred. Do not use Lensmor, Joyce, predicted attendee lists, or any fixed pitch as a public default. If the user requests a reusable template rather than contact-level personalization, produce a template and clearly mark placeholders.

## Choose the recipient source

Prefer sources in this order:

1. contacts already selected or returned in the conversation;
2. a user-provided table, pasted list, or file with event and contact context;
3. Lensmor research when the user provides an event, company topic, and role topic but no list.

Do not re-search or expand an already selected list merely to find more evidence. Preserve the user's names, companies, channels, exclusions, and ordering.

When the user already supplies the selected contacts and sufficient event context for writing, do not call Lensmor at all unless the user explicitly asks to verify or add data. Treat an event name supplied for message context as sufficient; do not resolve it merely to add dates, location, or descriptive detail.

For Lensmor research:

1. call `resolve_event` and continue only for one edition;
2. call `research_event_contacts` once with the resolved event handle and the user's company and role meaning. Preserve the original language and meaning in both topics, as required by the current tool schema. Preserve hard criteria and AND/OR logic; do not add translations, synonyms, or adjacent criteria as replacement search topics. Set `auto_broaden=false`. Use `strict` only when the user explicitly says exact, only, must, or otherwise rejects semantic matches; an ordinary description such as “companies providing X” is not an exact-match instruction. Otherwise use `balanced`;
3. retrieve a candidate pool large enough to survive evidence filtering: use up to five times the requested recipient count, with a minimum of 10 and a maximum of 50, then return no more than the requested number of qualified drafts;
4. stop for event ambiguity, zero results, missing index, authentication, or an access-limited page and give a complete natural next step.

Do not turn event-scoped contact research into proof that a person is attending, speaking, sponsoring, interested, or available for a meeting.

Before drafting from Lensmor research, require returned evidence that supports the user's complete company topic and complete role topic. For a multi-word concept, an isolated generic token is insufficient: `fleet` alone does not prove `fleet management software`, and `business` alone does not prove `business development`. Accept an explicit phrase match or several returned evidence fields that jointly establish the same meaning; for example, a software industry match plus fleet category or description evidence jointly supports `fleet management software`. Ignore evidence that matches only a logical connector such as `and`, `or`, or `OR`; it is not evidence. Do not fill the requested recipient count with partial-token or otherwise unsupported matches; return fewer drafts and state the shortfall.

## Build personalization from evidence

Use only:

- user-provided facts;
- returned event name, dates, location, description, or other event facts;
- returned contact name, title, department, company, management level, seniority, and LinkedIn URL;
- returned company and role match evidence;
- an already unlocked email or phone only when present in authorized results.

Match specificity to evidence:

- Strong evidence: reference a concrete returned role, company capability, event fact, or user-provided business signal.
- Role-level evidence only: personalize to the person's function and likely professional context using cautious language such as “given your role”; do not claim a specific priority.
- Sparse evidence: write a conservative event-and-role message and disclose that deeper personalization was not supported.

Never invent personal interests, recent posts, company initiatives, budgets, technology adoption, buying intent, attendance, booth activity, mutual relationships, or prior engagement. A match score or isolated keyword is not a customer fact. Do not imply that the sender has been following the recipient unless evidence was supplied.

## Contact fields and charging

Drafting an email does not require an email address. LinkedIn URL is a free profile field and must be shown when returned without any quote or unlock.

Only if the user explicitly requests actual email or phone values for named selected contacts:

1. keep the exact selected contacts and field;
2. call the matching contact-field quote;
3. stop at the quote for price-only requests;
4. otherwise create the trusted confirmation and never approve it for the user;
5. after trusted approval, retrieve the existing result and attach only authorized fields to the drafts.

Do not query balance first by default because the quote supplies a balance snapshot. Do not unlock a field merely because its message channel is email or because the account is paid. Never purchase event access just to improve copy without the user's exact authorization.

## Write channel-appropriate drafts

Preserve the user's channel and constraints. When not otherwise specified:

- Email: concise subject, relevant opening, one evidence-backed value connection, one low-friction CTA, and sender signature.
- LinkedIn connection note: one compact message with a specific reason to connect and no unsupported familiarity.
- LinkedIn message: short opening, relevant value connection, and one CTA.

Generate both channels only when requested. Keep one coherent value proposition across recipients while varying the evidence-backed opening and role relevance. Avoid fake quotations, manipulative urgency, unsupported praise, and repetitive token replacement presented as personalization.

## Deliver the drafts

For each recipient, show Name, Job Title, Company Name, and LinkedIn URL when available; personalization basis; material evidence gap, if any; and the requested draft, including an email subject when email is selected.

For several recipients, use a compact table for identity, evidence, and status, then place complete message drafts in clearly labeled subsections so long copy remains readable. Label all content as drafts. Use a consistent unavailable marker for missing fields.

End with a concise note identifying any contacts whose personalization is role-level or generic because evidence was sparse. Do not expose handles, cursors, internal statuses, Tool names, Skill rules, or validation language. Never say that Lensmor or the model sent a message, created a calendar event, or booked a meeting.

## Trusted confirmation contract

Paid execution requires the trusted Lensmor confirmation page or a server-supported native prompt to record the user decision. Chat text, a frontend resume notice, OAuth login, and model-generated approval are not authorization. The model may prepare a quote and confirmation, then read the already-authorized result. It must never call a decision or direct-charge tool on the user's behalf. If that trusted contract is unavailable, report the limitation and stop before charging.

## Contact research inputs

When using `research_event_contacts`, reuse `event_handle` when resolved; if no resolution has been attempted, use `event_keyword` and a user-supplied `event_year`. Never use keyword resolution as a fallback after a non-retryable resolution failure. Preserve the original language in `company_topic` and `role_topic`. Set `auto_broaden=false` and `use_web_enrichment=false` unless the user explicitly authorizes the respective expansion. Use `match_mode=strict` for exact requirements and `balanced` otherwise; use the requested `limit` up to 50 or the tool default of 20. Do not send unsupported location, seniority, cursor, or pagination fields to this ranked-research tool.

## When all requested data is unavailable

If the user explicitly requires a returned or verified profile as the basis for a draft and the profile lookup fails, that drafting prerequisite is unmet. Do not silently replace it with a generic draft using only supplied names, roles or company details. Briefly state that the verified draft is unavailable and offer a supplied-context-only draft as an optional next step. A draft based solely on supplied context is still valid when the user originally requested that basis.

This overrides the normal report/table template when every attempted data read failed. Give a short customer-facing status (at most 150 words): the requested scope could not be checked, counts and matches remain unknown, and the same request can be resumed when the service recovers. Preserve the supplied inputs. Do not ask the user to correct or re-supply an event name, domain, year, LinkedIn URL or internal handle because of a service outage; an outage is not an identity ambiguity. Do not print empty audit tables or zero-match totals, and do not explain retry flags, tool routing or schema details. Do not promise to monitor or resume automatically. If independent work succeeded, deliver those results and briefly mark the failed part as unavailable instead.
