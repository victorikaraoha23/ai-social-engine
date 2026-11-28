# AI Social Engine

An audience-first AI content and publishing engine for the owner's personal **LinkedIn** and **X** accounts.

It discovers useful technology topics, researches and verifies them, creates platform-specific drafts, runs quality checks, and sends them to Telegram for approval before publishing.

## Operating principles

- Useful content before promotion; the audience comes first.
- No forced daily post: the engine may skip a day when no topic meets the quality bar.
- One central idea can produce distinct LinkedIn and X versions.
- Approval is required before publishing in the initial release.
- Publishing and failure tracking are independent per platform.
- NVIDIA is the primary AI provider; Claude is not part of this project.
- No fabricated personal experiences, project progress, statistics, or product claims.
- Keep the system small: existing n8n, Supabase, configured AI/research services, Telegram, and Zernio.

## Initial platform scope

- Personal LinkedIn profile
- Personal X account

Other social/video workflows remain separate.

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD_PLAN.md](BUILD_PLAN.md).

## Security

This repository is currently public. Never commit API keys, tokens, credentials, private account information, database connection strings, exported n8n credentials, or unredacted execution logs. Use example configuration files only.

## Build status

The project is in Phase 0 (infrastructure and account verification). No external services have been changed by this repository setup.
