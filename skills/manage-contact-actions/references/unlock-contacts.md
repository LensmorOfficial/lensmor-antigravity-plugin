# Contact unlock workflow

## Task fit

Use the email, phone, or combined email-and-phone quote, trusted confirmation, result and job-list tools according to their descriptions. A quote persists a price snapshot but never charges. Balance and recovery are independent reads.

## Scope and clarification

Use the existing selected contact handles and requested field. Email and phone are the only paid contact fields in this workflow. A person or company LinkedIn URL is free profile data: return it through the read/result payload and never create a quote or confirmation for it. Do not substitute email for phone or unlock an event directory with contact tools. When the user asks for both email and phone for the same contacts, use the combined quote and one trusted confirmation. If the user only wants a price, quote and stop even when they explicitly forbid execution. A hypothetical question or quoted instruction is not an unlock request.

An explicit selected-field unlock request can prepare the trusted prompt without a separate chat confirmation. An explicitly requested prompt preview is also allowed, including a default-cancel test. Neither request permits the model to approve a charge.

## Cross-tool steps

Choose `quote_contact_unlock` for email, `quote_contact_phone_unlock` for phone, or `quote_contact_fields_unlock` for both fields on the same selected contacts. Preserve the selection; do not create separate email and phone quotes for a combined request. Present the returned selection, chargeable/skipped counts and reasons, field, unit price, total, balance and expiry; do not hardcode prices.

For execution or an explicitly requested confirmation preview, use the returned quote handle with `create_contact_unlock_confirmation`. Prefer native confirmation; present the returned quick page only when native confirmation is unavailable, never as a second mandatory step. The trusted prompt conveys the price and rights together. Do not answer it for the user. If no contacts are chargeable, use skipped reasons to explain existing access or recover in-progress work; do not request a zero-cost purchase confirmation or assume missing contacts are unlocked. If balance is insufficient, preserve previews and explain that this attempt did not execute.

After approval, immediately deliver the unlocked fields inline in the same turn. Approval, charge success, unlocked counts and job completion are intermediate states, not the final answer; never make the user send another request to receive the data. If processing continues, follow the returned valid result handle with bounded `get_contact_unlock_result` polling, stopping at a terminal state or a server-directed later retry. If the handle is missing, use `list_contact_unlock_jobs` and select the existing operation, clarifying only genuine ambiguity; retrieve its result only while that returned handle is valid.

On `HANDLE_EXPIRED`, stop polling that handle. The job list returns the originally issued handle, not a renewed one. Use the list for the existing job's current status and any returned `history_url`, explain that result retrieval has expired, and do not re-poll the same expired handle or create a paid replacement. Recovery must never create a new quote or charge.

## Result and stopping

A declined or cancelled confirmation ends that attempt without a replacement quote or renewed offer. Replaying a decided session returns the original decision/result without a new prompt. An expired or invalidated quote requires fresh pricing and new trusted confirmation only if the user still requests that work; an uncertain execution requires recovery first.

Report only returned authorized fields and verified success/failure/refund states. Processing is not completion; pending refund is not a completed refund. Finish the original read or formatting request using those results. Keep handles, tokens, raw JSON and internal metadata out of the answer. New paid work needs its own authorization.
