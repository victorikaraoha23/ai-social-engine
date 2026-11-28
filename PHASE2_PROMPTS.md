# Phase 2 — Discovery and Opportunity Intelligence Prompts

These prompts define the Phase 2 implementation and verification work. Phase 2 discovers opportunities and creates briefs only. It must not generate finished social posts, message Telegram, write to production tables, or publish.

## Implementation prompt

You are implementing Phase 2 of the AI Social Engine in the existing n8n instance and repository.

### Product context

This is a value-first professional social presence for a senior software/AI engineer on personal LinkedIn and X. The account shares:
- Defensible software engineering and AI engineering opinions.
- Useful AI/software tools and developer product recommendations.
- Worthwhile public GitHub repository discoveries.
- Technical observations and relevant industry developments.
- SaaS/building insights only when grounded in verified owner context.

This is not an article, newsletter, blog, long tutorial or generic content generator.

### Existing stack — reuse it

- Existing self-hosted n8n is the only orchestrator.
- NVIDIA is the primary AI provider. Do not use Claude or add a new AI provider.
- Bright Data Reddit Posts dataset is already connected and has a working sample workflow.
- Tavily and Bright Data research credentials already exist.
- GitHub connection exists.
- Supabase is the persistent source of truth, but Phase 2 discovery tests must remain read-only until persistence is explicitly implemented and tested.
- Do not add services, databases, servers, Docker containers, Redis, dashboards or paid subscriptions without a demonstrated requirement.

### Build requirements

1. Build one compact discovery process with separate source adapters only where required:
   - Reddit discussions from the existing Bright Data Reddit Posts dataset.
   - Public GitHub repositories relevant to AI engineering, software development, agent frameworks, developer tools and automation.
   - AI/software products and tools discovered through existing research services.
   - Credible technical/official sources for emerging developments.
2. Preserve source URL, source type, title/name, retrieval timestamp and a short evidence snippet for every candidate.
3. For GitHub recommendations, capture repository URL, owner/name, description, primary language, license if available, recent activity if available, and README evidence. Do not equate stars with quality.
4. For tool recommendations, verify the official product site and relevant documentation. Capture what it does, who it serves, pricing/free-tier information only when verified, and limitations.
5. Treat Reddit engagement and comments as discovery signals, not factual proof or endorsement.
6. Deduplicate candidates across sources and against recent history where available.
7. Filter spam, self-promotion, stale topics, low-quality sources, irrelevant topics and unsupported claims.
8. Ask NVIDIA to produce at most three concise **opportunity briefs**, never articles or finished posts.
9. Each brief must contain:
   - topic
   - value_type: engineering_opinion, AI_tool_recommendation, GitHub_repository_discovery, technical_observation, or SaaS_building_insight
   - discussion_signal
   - audience_value
   - proposed_viewpoint (clearly a proposal, not the owner's personal belief)
   - why_this_angle_is_useful
   - counterpoint_or_caveat
   - verification_needed
   - source_refs
   - relevance_score, freshness_score, originality_score (0–100)
   - confidence
10. Do not fabricate personal use, testing, beliefs, project progress, repository facts, tool capabilities, pricing, benchmarks or metrics.
11. If no candidate is sufficiently useful, return an empty brief list. No post is better than weak filler.
12. Keep the workflow inactive/manual during testing. Do not connect Telegram approval or Zernio publishing in this phase.

### Safety and reliability

- Reuse existing credentials by reference; never read, print or commit secrets.
- Keep requests bounded and respect API limits.
- Add retries only for transient failures and avoid unbounded loops.
- Preserve source evidence and distinguish verified facts from community claims.
- Keep each source independent so a failure in one discovery lane does not erase successful results from another.
- Do not activate or publish a workflow without explicit owner approval.

### Deliverables

- n8n workflow(s) with clear names and descriptions.
- A compact documented opportunity-brief schema.
- Example output based on test data.
- Test evidence showing source provenance and quality filtering.
- Updated ARCHITECTURE.md and BUILD_PLAN.md.
- No production posts and no production database writes during discovery testing.

## Verification prompt

Act as an independent reviewer of Phase 2.

1. Inspect the workflow graph, credentials by name/type only, node parameters and execution evidence.
2. Confirm the workflow only discovers and creates opportunity briefs; it does not create article drafts, send Telegram messages, write production data or publish.
3. Confirm every brief has at least one source URL and a clear audience-value explanation.
4. Confirm Reddit engagement is not treated as proof.
5. For tool/repository recommendations, confirm official product/repository evidence is required before endorsement.
6. Confirm the model never attributes an unapproved opinion or personal experience to the account owner.
7. Check deduplication, stale/low-quality filtering, empty-result handling, request bounds and transient-failure handling.
8. Verify that no secret values appear in workflow exports, logs or GitHub.
9. Run a manual test using sample data and report:
   - source counts by lane
   - candidates rejected and why
   - final briefs
   - source provenance
   - any failed or unverified claims
10. Do not activate the workflow or publish anything.

Return PASS/FAIL for each criterion, list concrete evidence, and identify the smallest fixes needed. Do not claim a test passed without execution evidence.
