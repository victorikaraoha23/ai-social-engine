# Build Plan

Implementation proceeds in small, testable phases. Do not start the next phase until the current phase's acceptance checks pass.

## Phase 0 — Infrastructure and account verification

- [x] Confirm the existing n8n instance and its operating constraints.
- [x] Verify NVIDIA API access and a working model endpoint.
- [x] Verify Bright Data Reddit Posts dataset access and sample retrieval.
- [x] Verify Supabase project availability and access.
- [x] Verify Telegram bot connectivity.
- [x] Verify Zernio account lookup for personal LinkedIn/X connections.
- [ ] Verify Cloudflare Workers AI model availability for optional media.
- [ ] Confirm X publishing readiness/reconnection and current billing behaviour before first X publish.
- [ ] Confirm which GitHub repositories are the owner's projects versus external/forked repositories.

**Acceptance:** verified inventory with remaining setup actions. No production posting.

## Phase 1 — Foundation

- [x] Create the minimum Supabase schema and migration.
- [x] Connect n8n to Supabase using secure credentials.
- [x] Add brand/editorial configuration.
- [x] Add Telegram connectivity and control workflow.
- [x] Test persistence, retrieval and access boundaries.

**Acceptance:** foundation and read-only connectivity checks pass. Phase 1 is complete.

## Phase 2 — Discovery and opportunity intelligence

- [x] Connect Bright Data Reddit Posts dataset and retrieve a 15-post sample.
- [x] Confirm the sample snapshot is ready and downloadable.
- [x] Confirm NVIDIA can analyse the compact Reddit sample.
- [x] Reframe Reddit analysis as concise professional opportunity briefs, not article ideas or finished posts.
- [x] Verify GitHub Search API access using the existing GitHub credential; retrieve and normalize 20 public AI-agent repository candidates.
- [x] Preserve source URLs, source type, retrieval time and evidence snippets for GitHub search candidates.
- [ ] Add independent official-source verification for repository README, license, capabilities and activity before endorsement.
- [x] Verify one Tavily search call returns source-linked results, including official NVIDIA documentation/model-card results. The initial smoke test's AI final output was empty due to its 500-token output cap; search connectivity, not end-to-end brief quality, was verified.
- [x] Build a separate manual-only Tavily tool-discovery workflow using existing credentials and NVIDIA synthesis. Limit: one basic search, three search results, at most two candidates; no database writes, Telegram, or publishing. Workflow: `sSCZgkDm41ASWs7c`.
- [x] Re-run Reddit analysis against the stricter rule that Reddit mentions remain unverified tool leads; execution 780 succeeded and returned three opportunity briefs.
- [ ] Improve relevance filtering beyond a broad GitHub topic search.
- [ ] Improve the Tavily candidate brief using one carefully budgeted manual run after reviewing the workflow settings; do not run it merely as a connectivity check.
- [ ] Deduplicate candidates and filter spam, self-promotion, stale topics and weak signals across sources.
- [ ] Rank opportunities by audience value, relevance to software/AI engineers, freshness, originality and evidence quality.

**Opportunity brief format:** signal; why engineers/builders may care; value type (engineering opinion, technical observation, SaaS-building insight, or unverified tool lead); proposed viewpoint or recommendation; counterpoint/caveat; facts requiring verification; source references; confidence. Verified tool/repository recommendations are created only after a separate primary-source verification step. The proposed viewpoint is not represented as the owner's personal belief. Reddit mentions and GitHub search results remain unverified leads until checked against primary sources.

**Acceptance:** a small, traceable pool of useful briefs—including verified tool/repository discoveries where supported—not article titles or finished posts. Empty pool is acceptable when nothing meets the quality bar.

## Phase 3 — Editorial intelligence

- [ ] Apply audience, voice, content categories and promotion boundaries.
- [ ] Rank opportunities for usefulness, relevance, freshness, originality and evidence quality.
- [ ] Check recent content history to reduce repetition.
- [ ] Ensure every recommendation explains its practical value and audience fit.
- [ ] Allow a no-post decision.

**Acceptance:** the engine can explain why a topic is selected or rejected.

## Phase 4 — Short social-post creation

- [ ] Verify important product, repository and factual claims using official sources.
- [ ] Produce one concise central idea and distinct LinkedIn/X social posts.
- [ ] Never generate articles, newsletters, essays or long tutorials.
- [ ] Benchmark available NVIDIA model options for quality, latency and cost.
- [ ] Keep first-person experience and personal-belief claims out unless owner-grounded/approved.

**Acceptance:** short, accurate, useful posts with source traceability and platform-specific writing.

## Phase 5 — Optional media

- [ ] Decide whether an image adds value for each post.
- [ ] Verify available Cloudflare Workers AI image models and their limits/costs.
- [ ] Generate and validate media only when appropriate.
- [ ] Add R2 only if storage is genuinely needed.

**Acceptance:** optional media generation works without making images mandatory.

## Phase 6 — Quality and content memory

- [ ] Check factuality, source quality, freshness, originality and repetition.
- [ ] Check authenticity: no invented personal experience, beliefs, metrics or project progress.
- [ ] Check platform formatting, promotion balance and sensitive topics.
- [ ] Store approved/rejected content history.

**Acceptance:** weak, unsupported, stale or misleading drafts are blocked or escalated.

## Phase 7 — Telegram approval

- [ ] Send concise drafts, source links and optional media in one Telegram package.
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
