# Architecture

## Goal

A small, dependable daily editorial workflow for personal LinkedIn and X. n8n is the only orchestration engine; Telegram is the user's control surface.

## Components

| Component | Responsibility |
|---|---|
| Existing self-hosted n8n | Scheduling, workflow orchestration, API calls, approvals, publishing, retries and alerts |
| Supabase PostgreSQL | Persistent source of truth for configuration, ideas, drafts, approvals and publishing state |
| NVIDIA API / NVIDIA models | Primary AI engine for editorial reasoning, research synthesis, topic selection and content writing |
| Cloudflare Workers AI | Existing configured secondary capability where useful; optional image generation after model availability and cost are verified |
| Bright Data + existing fetch service | Research discovery and page extraction; identify the exact configured service and capabilities |
| GitHub API | Read-only inspection of selected project repositories for meaningful milestones |
| Telegram Bot API | Draft previews, per-platform approval, revision, pause/resume and operational alerts |
| Zernio | Publishing integration for personal LinkedIn and X |
| Cloudflare R2 | Optional media storage only if a real requirement is demonstrated |

NVIDIA is the chosen primary AI provider. Do not introduce Claude into this project. Verify the exact NVIDIA model(s), API access, rate limits, context limits and pricing before implementation. Keep the model configurable so it can be changed without redesigning workflows.

## Daily flow

1. n8n starts on the configured schedule (Africa/Lagos time).
2. Collect candidate topics from credible technology sources, community discussions and meaningful project activity.
3. NVIDIA-powered editorial reasoning selects a useful topic or returns a deliberate no-post result.
4. Research and verify factual claims against reliable sources.
5. Produce one central idea and platform-specific LinkedIn and X drafts.
6. Generate an image only when it adds meaningful value and a suitable configured model is verified.
7. Run quality, freshness, originality, repetition and authenticity checks.
8. Save the package and evidence in Supabase.
9. Send the drafts to Telegram for approval.
10. Publish only approved platform variants through Zernio.
11. Record each platform's result independently and notify through Telegram.

## Initial workflow boundaries

- Daily Content Engine: discovery, research, writing and quality checks.
- Telegram Approval: approve/reject/revise/reschedule, platform by platform.
- Publishing Manager: Zernio requests, idempotency, reconciliation and result tracking.
- Reliability Manager: bounded retries, health checks and actionable alerts.
- Weekly Intelligence: add after publishing is stable and useful metrics are available.

Keep these as a small number of n8n workflows. Add subworkflows only when they reduce duplication or make testing materially easier.

## Reliability rules

- LinkedIn and X publishing states are independent.
- Never blindly retry an ambiguous publish timeout; reconcile first to avoid duplicates.
- Expire approvals when time-sensitive content becomes stale.
- Do not publish automatically in the initial release.
- Use bounded retries and alert on exhausted retries.
- Store timestamps in UTC; schedule and display daily operations in Africa/Lagos time.
- Keep credentials in n8n's credential store or secure environment configuration, never in Git.

## Explicit non-goals

No separate backend server, Redis, second database, vector database, dashboard, autonomous engagement bot, or additional paid research stack in the initial release.
