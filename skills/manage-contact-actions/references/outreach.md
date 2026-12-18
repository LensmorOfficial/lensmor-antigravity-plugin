# Personalized outreach workflow

## Tools

- `create_contact_outreach`
- `get_contact_outreach`

## Scope

Outreach creates message drafts and does not send email or LinkedIn messages. It requires `contact_handle` values from one resolved event. Company-only contacts without event context are not valid for this operation.

## Channels

- Preserve the requested channel; default to email when no channel is specified.
- Generate both channels only when the user requests both.
- Send `linkedin_message_types` only when the user explicitly limits output to `inmail`, `connection_note`, or `connected_message`.

## Workflow

- If the user asks to view an existing message, call `get_contact_outreach`; do not regenerate.
- Call `create_contact_outreach` only when the user requests new or revised drafts, not merely to view an existing message.
- Preserve an explicitly stated purpose, tone, meeting link, and signature. Do not invent these preferences.
- After creation, report accepted and rejected counts. Do not fabricate message text while processing.
- Poll `get_contact_outreach` for accepted contacts. Stop after a ready/failed result or a bounded processing check; do not loop indefinitely.
- Present drafts in English. Clearly label translations of existing drafts and preserve the saved originals.
- Label returned content as drafts. Never report that an email or LinkedIn message was sent.
- Do not create or upload files and do not export results to any integration.
