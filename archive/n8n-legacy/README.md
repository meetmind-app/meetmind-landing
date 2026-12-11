# LOREVI — n8n legacy workflows (2026-12-11)

**Project paused / migration reference.** This folder is for the LOREVI product only, not AVELIKA.

## Production source of truth (owner-confirmed)
- **LOREVI v1.1 REBRANDED TEST — DO NOT ACTIVATE**: published, production meeting processing, despite its misleading name.
- **LOREVI Starts - Prod**: published, production Telegram entry, subscriptions and Telegram Stars payments.

## Reference-only exports
- **LOREVI Intelligence v1.2 ISOLATED TEST — DO NOT PUBLISH**: experimental; not production.
- **Meeting Assistant v2 (с БД) Prod - Бэкап**: legacy backup; not production.

## Migration target
Telegram Bot/Mini App -> own backend (webhooks, API, jobs/queue) -> media processing -> transcription -> OpenAI structured analysis -> Supabase (meetings, report_json, minutes/ledger) -> Telegram/Web/PDF.

Workflow exports preserve node configuration, Code-node JS, SQL, prompts, graph connections, API contracts. They do **not** contain n8n credential values, production execution history or the complete database/backend source. Do not equate exports with a runnable replacement backend.

## Security
The owner-provided exports contained embedded Telegram bot / CloudConvert credentials. **Never commit the unredacted originals to this public repository.** Rotate exposed tokens before reuse. Only sanitized workflow copies may be published.

## Archive status
The sanitized four-workflow ZIP is prepared as a conversation artifact, but has **not yet been uploaded to GitHub**. Do not cancel n8n until it is durably stored and checked. See the 2026-12-11 LOREVI n8n conservation conversation for the attachment.
