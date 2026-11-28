# Build Plan

Implementation proceeds in small, testable phases. Do not start the next phase until the current phase's acceptance checks pass.

## Phase 0 — Infrastructure and account verification

- [ ] Confirm the existing n8n instance and its current operating constraints.
- [ ] Verify NVIDIA API access and identify the suitable model(s), limits and pricing.
- [ ] Verify Cloudflare Workers AI model availability for secondary tasks and optional image generation.
- [ ] Identify configured Bright Data products and the exact existing fetch service.
- [ ] Verify Supabase project availability and access.
- [ ] Verify Telegram bot availability.
- [ ] Verify Zernio account, supported personal LinkedIn/X connections and current billing behaviour.
- [ ] Record a redacted integration inventory; never commit secrets.
- [ ] Confirm the GitHub repository's intended visibility before adding sensitive operational documentation.

**Acceptance:** a verified inventory of existing services, access paths, limits, costs and remaining setup actions. No production workflow or server changes.

## Phase 1 — Foundation

- [ ] Create the minimum Supabase schema and migration.
- [ ] Connect n8n to Supabase using secure credentials.
- [ ] Add brand/editorial configuration.
- [ ] Add basic structured logging and a Telegram connectivity check.
- [ ] Test persistence, retrieval and access boundaries.

**Acceptance:** a test record can be safely created, read and updated; credentials are not exposed.

## Phase 2 — Topic discovery

- [ ] Connect selected sources through existing configured services.
- [ ] Collect candidate topics and retain source URLs and retrieval timestamps.
- [ ] Read selected GitHub repositories for meaningful milestones only.
- [ ] Filter low-quality, duplicate and stale candidates.

**Acceptance:** a small, traceable topic pool with source evidence.

## Phase 3 — Editorial intelligence

- [ ] Define audience, voice, content pillars and promotion boundaries.
- [ ] Rank candidate topics for usefulness, relevance, freshness, originality and evidence quality.
- [ ] Check recent content history to reduce repetition.
- [ ] Allow a no-post decision.

**Acceptance:** the engine can explain why a topic is selected or rejected.

## Phase 4 — Research and writing

- [ ] Research the selected idea using credible sources.
- [ ] Verify important claims and preserve evidence.
- [ ] Produce a central idea and distinct LinkedIn/X drafts using NVIDIA as the primary model provider.
- [ ] Benchmark available NVIDIA model options for quality, latency and cost.

**Acceptance:** drafts are accurate, useful, platform-appropriate and traceable to sources.

## Phase 5 — Optional media

- [ ] Decide whether an image adds value for each post.
- [ ] Verify available Cloudflare Workers AI image models and their limits/costs.
- [ ] Generate and validate media only when appropriate.
- [ ] Add R2 only if storage is genuinely needed.

**Acceptance:** optional media generation works without making images mandatory.

## Phase 6 — Quality and content memory

- [ ] Check factuality, source quality, freshness, originality and repetition.
- [ ] Check authenticity: no invented personal experience, metrics or project progress.
- [ ] Check platform formatting, promotion balance and sensitive topics.
- [ ] Store approved/rejected content history.

**Acceptance:** weak, unsupported, stale or misleading drafts are blocked or escalated.

## Phase 7 — Telegram approval

- [ ] Send both drafts, sources and optional media in one concise Telegram package.
- [ ] Support approve/reject/revise for each platform independently.
- [ ] Support pause/resume and approval expiry.
- [ ] Authenticate Telegram actions to the intended owner.

**Acceptance:** no post can publish without a valid approval for that platform.

## Phase 8 — Publishing

- [ ] Integrate Zernio for LinkedIn and X.
- [ ] Track each platform's publish state independently.
- [ ] Persist provider IDs and post URLs.
- [ ] Implement duplicate prevention and ambiguous-timeout reconciliation.
- [ ] Verify current X-related charges and insufficient-balance behaviour before enabling paid requests.

**Acceptance:** approved posts publish once, and failures are clearly reported without blocking the other platform.

## Phase 9 — Analytics

- [ ] Collect metrics that are actually available and permitted.
- [ ] Send a concise weekly Telegram report.
- [ ] Identify useful topic and format patterns without overreacting to small samples.

**Acceptance:** a useful weekly summary based on real data.

## Phase 10 — Production hardening and bounded autonomy

- [ ] Add global pause, daily limits, health alerts, backup/recovery and credential-expiry checks.
- [ ] Test retries, duplicate protection, stale approvals and provider outages.
- [ ] Keep approval-only operation until reliability and quality are demonstrated.
- [ ] Consider limited auto-publishing only after explicit owner authorization.

**Acceptance:** documented recovery procedures and proven safe operation.

## Delivery rule

Each phase must have an implementation prompt, a test/verification prompt, acceptance criteria and a documented result. Do not add services or complexity without a demonstrated need.
