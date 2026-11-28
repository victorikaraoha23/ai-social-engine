# Architecture

## Goal

A small, dependable value-first professional social workflow for the owner's personal LinkedIn and X profiles. The voice is that of a senior software/AI engineer. The system publishes concise social posts—not articles, newsletters or long-form explainers. n8n is the orchestration engine; Telegram is the control surface.

## Components

| Component | Responsibility |
|---|---|
| Existing self-hosted n8n | Scheduling, workflow orchestration, API calls, approvals, publishing, retries and alerts |
| Supabase PostgreSQL | Persistent source of truth for configuration, discoveries, briefs, drafts, approvals and publishing state |
| NVIDIA API / NVIDIA models | Primary AI engine for discovery synthesis, editorial reasoning, research synthesis and short-post writing |
| Cloudflare Workers AI | Existing configured secondary capability where useful; optional image generation only after model availability and cost are verified |
| Bright Data + Reddit Posts dataset | Community discussion discovery and source extraction; Reddit signals surface questions, pain points and emerging interests |
| Tavily / configured research services | Find corroborating primary sources, official documentation and current product information |
| GitHub API | Discover and inspect useful public repositories; read selected owner repositories for meaningful milestones |
| Telegram Bot API | Concise post previews, source links, per-platform approval, revision, pause/resume and operational alerts |
| Zernio | Publishing integration for personal LinkedIn and X |
| Cloudflare R2 | Optional media storage only if a real requirement is demonstrated |

NVIDIA is the chosen primary AI provider. Do not introduce Claude into this project. Keep the model configurable and benchmark quality, latency and cost before choosing a default.

## Editorial model

The engine is a **professional value channel**, not an article publisher or a project-advertising bot.

Content categories:
- Engineering opinions: architecture, reliability, maintainability, scalability and technical trade-offs.
- AI engineering: agents, LLMs, RAG, inference, evaluation, automation and production engineering.
- AI/software discoveries: tools, models, platforms, frameworks and developer products.
- Open-source discoveries: GitHub repositories with a concrete use case and an explanation of why they are worth attention.
- Recommendations: practical tools or approaches, with clear fit and caveats.
- Industry observations: relevant changes in AI, software and SaaS.
- SaaS/building insights: only claims grounded in verified project context or owner-provided experience.

Every candidate must answer: **What value does this give another engineer or builder?** A recommendation must explain what the tool does, who may benefit, why it is notable, and any meaningful limitation. A repository must be checked against its actual README, license/activity where relevant, and official repository URL before endorsement.

## Daily flow

1. n8n starts on the configured schedule (Africa/Lagos time).
2. Discover candidate signals from Reddit discussions, GitHub repositories, AI/software tools and credible technology sources.
3. Treat community engagement as a weak discovery signal, never as factual validation.
4. Deduplicate and filter stale, low-quality, spammy, promotional or irrelevant candidates.
5. NVIDIA creates short **editorial opportunity briefs**, not finished articles or posts. Each brief records the signal, audience value, possible viewpoint/recommendation, counterpoint or caveat, evidence still needed, and source links.
6. Verify factual/product/repository claims against official sources before drafting.
7. Select one useful opportunity—or deliberately choose no post.
8. Produce concise, distinct LinkedIn and X social posts from the approved central angle.
9. Decide whether an image adds meaningful value; images are optional.
10. Run factuality, freshness, originality, repetition, authenticity and platform checks.
11. Save the package and evidence in Supabase.
12. Send previews and source links to Telegram for approval.
13. Publish only approved platform variants through Zernio.
14. Record each platform's result independently and notify through Telegram.

## Writing rules

- Short social-native posts only. No articles, newsletters, essays or long tutorials.
- Sound like an experienced engineer: clear, thoughtful, technically credible, direct and conversational.
- Opinions may challenge assumptions, but must be reasoned and defensible.
- Tool/repository recommendations must be specific, verified and useful—not generic lists.
- Never fabricate personal use, testing, ownership, experience or belief.
- Phrase an unapproved stance as a proposed angle internally; do not claim it is the owner's opinion until approved.
- Keep LinkedIn more contextual and X tighter/direct; adapt rather than cross-post verbatim.
- Avoid engagement bait, clickbait, excessive hashtags/emojis and repeated product promotion.

## Initial workflow boundaries

- Discovery and Opportunity Briefs: gather signals, inspect sources and create a small ranked set of briefs.
- Telegram Approval: approve/reject/revise/reschedule, platform by platform.
- Publishing Manager: Zernio requests, idempotency, reconciliation and result tracking.
- Reliability Manager: bounded retries, health checks and actionable alerts.
- Weekly Intelligence: add after publishing is stable and useful metrics are available.

Keep these as a small number of n8n workflows. Add subworkflows only when they reduce duplication or materially improve testing.

## Reliability rules

- LinkedIn and X publishing states are independent.
- Never blindly retry an ambiguous publish timeout; reconcile first to avoid duplicates.
- Expire approvals when time-sensitive content becomes stale.
- Do not publish automatically in the initial release.
- Use bounded retries and alert on exhausted retries.
- Store timestamps in UTC; schedule and display daily operations in Africa/Lagos time.
- Keep credentials in n8n's credential store or secure environment configuration, never in Git.
- X funding holds must not block LinkedIn; keep approved X items queued and recheck freshness before release.

## Explicit non-goals

No separate backend server, Redis, second database, vector database, dashboard, autonomous engagement bot, article/newsletter generator, forced image generation or additional paid research stack in the initial release.
