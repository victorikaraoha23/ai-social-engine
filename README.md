# AI Social Engine

A value-first professional social presence engine for the owner's personal **LinkedIn** and **X** accounts, written from the perspective of a senior software/AI engineer.

It discovers useful AI/software tools, open-source repositories, engineering discussions and technology developments; researches them; develops concise opinions, observations and recommendations; then prepares platform-specific short posts for Telegram approval.

This is a social-post engine, **not an article or newsletter generator**.

## Editorial promise

Every post should give developers, software engineers, AI builders and SaaS founders something useful: a considered engineering perspective, a worthwhile tool/repository discovery, a practical recommendation, or a clear observation about technology.

### Content categories

- Engineering opinions: architecture, reliability, maintainability, trade-offs and software development practices.
- AI engineering: agents, LLMs, RAG, inference, evaluation, automation and production systems.
- AI/software discoveries: useful products, developer tools, models, platforms and frameworks.
- Open-source discoveries: GitHub repositories worth exploring, with a clear explanation of what they do and who may benefit.
- Recommendations: tools and approaches with a specific use case and honest caveats.
- Industry observations: meaningful developments in AI, software and SaaS.
- SaaS and building: product decisions, distribution, technical choices and lessons grounded in verified project context.

### Editorial rules

- Be useful before being promotional.
- Explain why a tool or repository matters; do not publish empty lists or hype.
- Verify a recommended tool/repository exists, is relevant, and supports the described capability. Include its official link.
- Distinguish facts, community opinions and the proposed viewpoint.
- Reddit engagement is a discovery signal, not proof.
- Do not invent first-person experiences, personal beliefs, project progress, statistics, benchmarks or product claims.
- AI may propose a stance, but it must not attribute that stance to the owner until the owner approves it.
- Keep posts concise, natural and social-native. No articles, newsletters, long tutorials or essay-like explainers.
- No clickbait, engagement bait, excessive hashtags, generic motivational language or repetitive product promotion.
- The engine may choose no post when there is no sufficiently useful, verified opportunity.

## Platforms

- Personal LinkedIn profile
- Personal X account

Create distinct versions for each platform from one central idea. Do not blindly duplicate the same text. Other social/video workflows remain separate.

## Operating principles

- NVIDIA is the primary AI provider; Claude is not part of this project.
- Existing n8n is the orchestration engine; Supabase is the source of truth.
- Telegram is the approval and control surface.
- Approval is required before publishing in the initial release.
- LinkedIn and X publishing states are independent.
- No forced daily post or forced image generation.
- Keep the system small and reuse existing configured services.

## Architecture and build plan

See [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD_PLAN.md](BUILD_PLAN.md).

## Security

This repository is currently public. Never commit API keys, tokens, credentials, private account information, database connection strings, exported n8n credentials, or unredacted execution logs. Use example configuration files only.
