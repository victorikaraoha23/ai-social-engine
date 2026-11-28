# Build Plan

Implementation proceeds in small, testable phases. Do not start the next phase until the current phase's acceptance checks pass.

## Phase 0 — Infrastructure and account verification

- [x] Confirm the existing n8n instance and its operating constraints.
- [x] Verify NVIDIA API access and a working model endpoint.
- [x] Verify Bright Data Reddit Posts dataset access and sample retrieval.
- [x] Verify Supabase project availability and access.
- [x] Verify Telegram bot connectivity.
- [x] Verify Zernio account lookup for personal LinkedIn/X connections.
- [x] Verify Cloudflare Workers AI image generation using the existing FLUX.1 Schnell endpoint and credential.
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
- [x] Add independent official-source verification for repository README, license, capabilities and activity before endorsement. WF-04 `kcTuGM7L9XgBJQTU` fetched official metadata/README and used NVIDIA for suitability review; tests 785/786 completed. Cua, DocKit and Pi Agent Desktop were verified/recommended; finance/trading was rejected; Hermes remains retry-required after an empty model response.
- [x] Verify one Tavily search call returns source-linked results, including official NVIDIA documentation/model-card results. The initial smoke test's AI final output was empty due to its 500-token output cap; search connectivity, not end-to-end brief quality, was verified.
- [x] Build a separate manual-only Tavily tool-discovery workflow using existing credentials and NVIDIA synthesis. Limit: one basic search, three search results, at most two candidates; no database writes, Telegram, or publishing. Workflow: `sSCZgkDm41ASWs7c`.
- [x] Re-run Reddit analysis against the stricter rule that Reddit mentions remain unverified tool leads; execution 780 succeeded and returned three opportunity briefs.
- [x] Convert Reddit intake into a daily 08:00 Africa/Lagos collection workflow with Supabase snapshot-event logging; workflow remains inactive pending full-pipeline launch.
- [x] Convert GitHub discovery into a daily 08:20 Africa/Lagos intake workflow with Supabase batch logging; manual execution 782 succeeded and stored 20 candidates.
- [x] Tighten GitHub relevance filters to exclude obvious finance/trading noise and focus on AI agents, LLMs, MCP, RAG, developer tooling, inference, evaluation and related open-source projects.
- [x] Broaden GitHub discovery beyond the `ai-agent` topic using a valid five-term boolean text query plus topic-based downstream filtering. Manual test 806 succeeded: 88,191 search matches, 20 returned by GitHub, 15 normalized candidates after relevance and finance/trading filters; all remain unverified until WF-04.
- [x] Build a dynamic Reddit snapshot processor scheduled for 09:00 Africa/Lagos; it selects the oldest unprocessed snapshot, checks readiness, downloads it, analyses it with NVIDIA and stores the result in Supabase. Manual execution 783 succeeded against the existing 15-post sample and stored three briefs.
- [x] Build the official GitHub repository verification workflow: it fetches official repository metadata and README content, then uses NVIDIA to assess relevance, license, activity, capabilities and caveats. First end-to-end test execution 785 was still running at the time of this update; do not count it as passed until verified.
- [x] Improve relevance filtering beyond the broad initial topic search with AI-agent, LLM, MCP, RAG, developer-tooling, inference and evaluation focus. Further tuning remains possible.
- [ ] Improve the Tavily candidate brief using one carefully budgeted manual run after reviewing the workflow settings; do not run it merely as a connectivity check.
- [x] Deduplicate official RSS items by canonical article URL against the recent Supabase event ledger; test 801 stored 35 unique recent items and test 802 found zero duplicates.
- [ ] Deduplicate candidates and filter spam, self-promotion, stale topics and weak signals across all discovery sources.
- [ ] Rank opportunities by audience value, relevance to software/AI engineers, freshness, originality and evidence quality.

**Opportunity brief format:** signal; why engineers/builders may care; value type (engineering opinion, technical observation, SaaS-building insight, or unverified tool lead); proposed viewpoint or recommendation; counterpoint/caveat; facts requiring verification; source references; confidence. Verified tool/repository recommendations are created only after a separate primary-source verification step. The proposed viewpoint is not represented as the owner's personal belief. Reddit mentions and GitHub search results remain unverified leads until checked against primary sources.

**Acceptance:** a small, traceable pool of useful briefs—including verified tool/repository discoveries where supported—not article titles or finished posts. Empty pool is acceptable when nothing meets the quality bar.

## Phase 3 — Editorial intelligence

- [x] Apply the senior software/AI engineer audience, concise voice, content categories and promotion/authenticity boundaries in WF-05 `sKehkcJ44HUDzTjy`.
- [x] Rank individual opportunities by relevance, freshness and originality; select one per run to keep prompts small and avoid discarding other candidates.
- [x] Extend editorial selection to include official primary-source feed updates alongside Reddit briefs and verified GitHub repositories; undated feed items receive a conservative freshness score.
- [ ] Check recent approved/rejected content history to reduce repetition.
- [x] Require every recommendation to explain practical value, audience fit and caveats.
- [x] Allow an explicit no-post decision.

**Acceptance:** the engine can explain why a topic is selected or rejected.

## Phase 4 — Short social-post creation

- [x] Verify repository recommendations against official GitHub metadata and README evidence before they enter the editorial pool.
- [x] Produce one concise central idea and distinct LinkedIn/X social drafts. Test execution 795 succeeded and stored one Cua idea plus two pending platform variants.
- [x] Block articles, newsletters, essays and long tutorials in the editorial prompt.
- [ ] Benchmark available NVIDIA model options for quality, latency and cost.
- [x] Block invented first-person experience, personal beliefs, tool usage, tests, benchmarks, metrics and project progress; strengthen the prompt to prohibit fabricated claims such as 'I've been looking at' or 'I haven't tested it myself'.
- [x] Use the NVIDIA Chat Completions API with `chat_template_kwargs.enable_thinking=false` for concise structured drafting; the LangChain wrapper previously exhausted its token budget on hidden reasoning.

**Acceptance:** short, accurate, useful posts with source traceability and platform-specific writing.

## Phase 5 — Optional media

- [ ] Decide whether an image adds value for each post in the editorial workflow; images remain optional, never a daily quota.
- [x] Verify Cloudflare Workers AI image generation with `@cf/black-forest-labs/flux-1-schnell` using four steps and the existing account credential.
- [x] Build and smoke-test the optional image subworkflow: generate one image, validate the returned Base64 payload, request a Zernio presigned upload URL, upload the binary, and return the public HTTPS media URL. Manual execution 784 succeeded.
- [x] Reuse Zernio's temporary media storage; no additional R2 bucket or storage service is required. Temporary uploads expire after seven days, so publishing must refresh media if approval is delayed beyond that window.
- [x] Connect the editorial image/no-image decision to the Cloudflare FLUX/Zernio image subworkflow in WF-05. The Cua draft correctly skipped image generation because it added no value; WF-06 standalone smoke test 784 passed.
- [ ] Add a pre-publish media freshness check and refresh Zernio temporary uploads after their seven-day retention window.

**Acceptance:** optional media generation works without making images mandatory.

## Phase 6 — Quality and content memory

- [ ] Check factuality, source quality, freshness, originality and repetition.
- [ ] Check authenticity: no invented personal experience, beliefs, metrics or project progress.
- [ ] Check platform formatting, promotion balance and sensitive topics.
- [ ] Store approved/rejected content history.

**Acceptance:** weak, unsupported, stale or misleading drafts are blocked or escalated.

## Phase 7 — Telegram approval

- [x] Build `/pending` review plus `/approve <variant-id>` and `/reject <variant-id>` commands in the existing active Telegram control workflow `fXQpNj8h1QsALGoK`. The review package now includes the draft, idea context, official source links and optional image URL.
- [x] Support approve/reject independently for each LinkedIn/X variant; approval creates a unique publish job, while rejection never creates one.
- [ ] Add revision requests, pause/resume and approval expiry.
- [x] Restrict the Telegram trigger to the owner's verified chat/user and repeat the authorization check in the command parser.
- [ ] Complete an owner-side Telegram `/pending` and approval/rejection test; the workflow is built but awaiting that real incoming-message test.

**Acceptance:** no post can publish without a valid approval for that platform.

## Phase 8 — Publishing

- [x] Build WF-08 `pAMUbTt6muIrQm9x` for approved LinkedIn/X variants using Zernio; it remains inactive.
- [x] Track each platform variant/job independently and check `platform_settings` before sending.
- [x] Persist Zernio post IDs, URLs, status, attempts and errors in `publish_jobs`.
- [x] Use the variant UUID as Zernio's `Idempotency-Key`, with bounded retries to prevent duplicate posts after ambiguous failures.
- [x] Keep X jobs in `awaiting_funding` while X publishing is disabled; the worker can release them after the owner enables X in platform settings.
- [x] Confirm Zernio's documented idempotency and insufficient-balance behaviour. Do not send X requests while the funding hold remains.
- [x] Run safe no-op tests (executions 796/797): zero approved variants, queued jobs and funding-held jobs; no POST /posts was made.
- [x] Add stale-job recovery: publishing jobs stuck for 15 minutes are safely requeued only within a 23-hour idempotency safety window; later jobs require manual provider reconciliation.
- [ ] Complete the first real LinkedIn publish only after the owner approves a draft and explicitly authorizes launch; verify X account health/billing before enabling X.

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

## Current build notes — 2026-11-28

- Editorial direction: short, opinion-led LinkedIn/X posts from a senior software/AI engineering perspective, plus useful verified AI software/repository recommendations. No articles, newsletters or essays.
- WF-09 Official Feed Discovery `RfmjU0SJFSFOLnCx` is built with five primary-source feeds: NVIDIA Developer, Hugging Face, GitHub Blog, Cloudflare and Google Developers. First test 801 saved 35 unique recent updates; repeat test 802 saved an empty delta with 35 URLs recognized as already seen. Daily schedule 08:40 Africa/Lagos; workflow remains inactive.
- WF-05 `sKehkcJ44HUDzTjy` now accepts `official_feed_discovery_completed` evidence events as well as Reddit and verified GitHub evidence. The new RSS event is available to editorial selection, but the latest successful editorial test 808 selected an already-verified DocKit repository instead of an RSS item because it ranked higher.
- GitHub discovery WF-02 `L886Sx6QfTuF3g10` now searches broader AI/agent/LLM/MCP/RAG terms, then applies existing topic relevance and finance/trading exclusions. Test 806 succeeded with 15 normalized candidates; official verification remains required before recommendation.
- WF-05 test 807 exposed invalid quoting in the NVIDIA request expression; this was corrected and test 808 passed. It produced a DocKit draft. The pending LinkedIn/X copy was tightened to remove unsupported first-person phrasing; the editorial prompt now explicitly prohibits invented claims about browsing, trying, using or testing tools. Both variants remain pending approval.
- No post has been published. WF-05 and WF-09 remain inactive, WF-08 remains inactive, X remains held for funding, and the Telegram owner-side `/pending` test is still outstanding.
- WF-04 GitHub verification completed two batches. Cua, DocKit and Pi Agent Desktop are verified/recommended candidates; finance/trading was rejected. Hermes remains retry-required because NVIDIA returned an empty structured response.
- WF-05 editorial execution 795 successfully stored a Cua idea and separate LinkedIn/X drafts in Supabase. Both variants are pending owner approval; no post has been published.
- WF-06 Cloudflare FLUX.1 Schnell image generation and Zernio media upload passed smoke test 784. WF-05 now calls WF-06 only when its editorial image decision is true; the tested Cua draft did not need an image.
- Telegram control `fXQpNj8h1QsALGoK` is active and owner-restricted. `/pending`, `/approve <variant-id>` and `/reject <variant-id>` are implemented; the pending review now includes source links and optional media. Owner-side command testing remains outstanding.
- WF-08 publisher `pAMUbTt6muIrQm9x` is built but inactive. It creates missing jobs, checks platform settings and Zernio accounts, uses the variant UUID for idempotency, persists outcomes, recovers stale jobs safely and holds X jobs until funding is enabled. Safe no-op executions 796/797 passed; no publish request was sent.
- Discovery, editorial, image and publishing workflows remain inactive until the complete pipeline is owner-tested. The Telegram control workflow is the only active AI Social Engine workflow.
- Remaining major work: Telegram revision/pause/expiry, media freshness checks, first owner-approved LinkedIn publish, X account/billing recheck after funding, analytics and production hardening.

## Delivery rule

Each phase must have an implementation prompt, a test/verification prompt, acceptance criteria and a documented result. Do not add services or complexity without a demonstrated need.
