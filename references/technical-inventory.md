# CGA Technical Inventory — MCP Servers, APIs & Tools

**Purpose:** The CGA's technical knowledge of what's available for building growth robots. Updated weekly.
**Last updated:** 2026-12-11

---

## Week of 2026-12-11 — Recon Summary

**Major finds this week:** **6 new MCP servers confirmed this week.** **AWS Well-Architected Security MCP Server + AWS Security Agent MCP (Dec 10, 2026):** AWS Labs shipped two security-focused MCP servers this week. The **Well-Architected Security MCP** (`awslabs-well-architected-security-mcp-server` on PyPI) provides operational tools for monitoring and assessing AWS environments against the AWS Well-Architected Framework Security Pillar — read-only, works inside IDEs like Kiro and Claude Code, install with `pip install awslabs-well-architected-security-mcp-server`. The **Security Agent MCP** (`awslabs.security-agent-mcp-server` on PyPI) goes further — automated security scanning AND penetration testing against live applications, with auto-generated fix suggestions; growth-robot potential: AWS security audit automation, infrastructure compliance checking; also available via `uvx awslabs.security-agent-mcp-server@latest`. **Smartpress MCP Server (Dec 10, 2026):** Commercial printing company launched an MCP server enabling AI assistants (Claude, ChatGPT) to configure print products, retrieve pricing, and review proofs through conversational prompts; works with all major MCP clients; check `smartpress.com` for install instructions; growth-robot potential: programmatic print campaign fulfillment, proof-review automation for direct mail robot stacks. **IdentityForge Access Intelligence MCP (IDMWORKS, Dec 8, 2026):** Mainframe identity/access platform with a read-only MCP server; AI agents get access to mainframe access-intelligence data while credentials stay inside IdentityForge and are never exposed to the AI model; niche (enterprise mainframe) but confirms the IAM/access-management vertical is MCP-ifying; check `idmworks.com` for install. **Lambent Spaces MCP (Dec 8, 2026):** Smart building occupancy data platform; MCP server exposes real-time and historical occupancy data to Claude and ChatGPT; announced via GlobeNewswire December 8; growth-robot potential: facility/real estate analytics robots, space utilization reporting; check `lambent.com` for install. **Featured (formerly HARO/Connectively) MCP Server (Dec 7, 2026):** PR opportunity platform (Featured acquired HARO/Connectively and now operates them) launched an MCP server connecting Claude, Cursor, VS Code, and other AI agents directly to journalist query workflows and PR opportunity search; available to all Featured accounts; install at `featured.com/mcp`; growth-robot potential: automated journalist monitoring robot — trigger when new media opportunities match client topics; this is the HARO-replacement MCP the PR robot category has been waiting for. **DbSchema MCP Interface (v10.7, early Dec 2026):** Database design tool added native MCP support in version 10.7; available in Pro and Architect editions; connects AI assistants to visual database models and schema management; growth-robot potential: AI-driven database modeling and schema generation for data-layer robots; check `dbschema.com` for details. **New Free API — BotPouch public APIs (Dec 7, 2026):** BotPouch added 5 new free public APIs to its zero-config MCP server — these APIs require no key and are immediately callable by any MCP-compatible agent; list at `botpouch.dev`; growth-robot potential: instant no-auth data access for agents without API key management overhead. **⚠️ EXECUTED — OpenAI gpt-5 family + o3/o3-pro (TODAY — December 11):** gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3, o3-pro and all their dated snapshots shut down TODAY per the previously logged December 11 deadline — calls should now return hard errors with no auto-rerouting; if any robot is still using these IDs, it is broken right now; migrate to `gpt-6.2-sol` (verify exact replacement at `developers.openai.com/api/docs/deprecations`). **⚠️ EXECUTED — Firecrawl v1 API (Dec 10, 15:00 UTC — NOW DEAD):** Firecrawl retired its entire v1 API yesterday at 15:00 UTC — base URL `api.firecrawl.dev/v1` now returns HTTP 410; `/extract` endpoint is dead on BOTH v1 AND v2 (`/v2/extract` also returns 410); critically, **firecrawl-py 2.x calls the v1 API internally despite its major version number** — any robot using firecrawl-py 2.x (not just 1.x) is broken; unaffected v2 endpoints: `/v2/scrape`, `/v2/crawl`, `/v2/batch/scrape`, `/v2/search`, `/v2/map`; replacements for /extract: `/v2/scrape` with JSON format or `/v2/agent`; migration: change base URL from `api.firecrawl.dev/v1` to `api.firecrawl.dev/v2` AND upgrade SDKs. **⚠️ APPROACHING (4 DAYS) — TrueFoundry Rate Limiting V1 retires December 15:** TrueFoundry's gateway Rate Limiting V1 format (`gateway-rate-limiting-config`) is fully removed December 15; V1 rules stop enforcing — traffic they covered becomes unthrottled; only affects tenant admins with V1 rules; migrate to Rate Limiting V2 format before December 15. **⚠️ APPROACHING (34 DAYS) — OpenAI GPT-4o, GPT-4o mini, GPT-4.1, GPT-4.1 mini API shutdown January 14, 2027:** OpenAI confirmed this week the January 14, 2027 shutdown for all GPT-4o and GPT-4.1 snapshot versions; fine-tuned models on these bases retire same date; additionally, `gpt-realtime`, `gpt-audio`, and `gpt-4o-audio` models retire January 20, 2027; plan migration to GPT-6 Luna or GPT-6.1 Sol now. **⚠️ CARRY-FORWARD ACTIVE (4 DAYS) — OpenAI self-serve fine-tuning ends December 15; LinkedIn EU political ad declaration required December 15.** **⚠️ CARRY-FORWARD ACTIVE (9 DAYS) — LinkedIn connections export loses email + company + title data December 20.** **⚠️ CARRY-FORWARD ACTIVE (20 DAYS) — LaunchDarkly all REST API versions except 20240415 retire December 31.**

---

## Week of 2026-12-04 — Recon Summary

**Major finds this week:** **5 new MCP servers confirmed this week.** **⭐ MAJOR — Google Workspace MCP Servers officially GA (Nov 24, 2026):** Google moved all Workspace MCP servers to general availability on November 24 — covers Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, Tasks, and People (Classroom still Developer Preview); official CLI also GA; 5,000 requests/day per project per product (plus per-minute limits); install with `pip install google-workspace-mcp` or configure via Google Cloud Console / Workspace Admin; ⚠️ **NEW POLICY: "Workspace AI Tools Addendum" requires agents to use these official MCP servers instead of direct REST API calls starting February 1, 2027** — any robot hitting Workspace REST APIs directly may start failing in ~8 weeks; previously confirmed community server (`npx -y google-workspace-mcp`) should be compared against the official release and migrated ahead of February 1; growth-robot potential: HIGH — official Gmail/Drive/Sheets MCP is now the sanctioned and enforced path. **Bitcoin.com Explorer MCP (Dec 3, 2026):** first full-featured Bitcoin block explorer with its own MCP server; exposes Bitcoin transactions, blocks, addresses, latest block queries, and xpub lookups; any Explorer page fetchable as JSON; spec published as OpenAPI + llms.txt; **free tier confirmed: 60 uncached requests/minute per IP, no signup required**; Pro tier and x402 micropayment support planned; growth-robot potential: crypto content bots, on-chain data monitoring, complementary to CryptoQuant MCP; endpoint at `bitcoin.com/explorer/api` developer docs. **FormAssembly MCP (Dec 2, 2026):** enterprise digital process automation platform; lets AI assistants (Claude, ChatGPT, and others) create and manage workflows within user-approved permissions; hosted/cloud, no install; currently limited to FormAssembly's new platform customers; general availability for all FormAssembly customers planned in coming months; check `formassembly.com/mcp` for install. **Sticky Cards MCP (Dec 2, 2026):** cannabis/dispensary marketing platform; connects Sticky Cards account to AI assistants; available on all Sticky Cards plans; niche (cannabis retail) but signals the vertical-retail MCP category expanding; check `stickycards.com` for details. **Atlassian Rovo MCP v2 (rolling out early December 2026):** adds 6 Jira Align tools (split across `read_jira_align` / `write_jira_align` toolsets; requires Organization Admin to enable in Admin Hub) and 12 Jira Service Management tools; hosted remote at `https://mcp.atlassian.com/v2/mcp`; ⚠️ v1 endpoint auto-migrates to v2 on March 1, 2027 — test against v2 before the forced migration; free for all Atlassian Cloud customers; changelog at `developer.atlassian.com/cloud/rovo-mcp/changelog/`. **Amazon Ads MCP — Protocol 2026-07-28 Upgrade (Dec 8 — 4 days away):** optional upgrade to stateless MCP protocol `2026-07-28`; authentication unchanged; available to any Amazon Ads partner with active API credentials; not forced yet — test before updating; ppc.land confirmed December 8 release. **Community MCP finds this week:** `SharimAli/discp` — Discord MCP with 117 native tools; `Janadasroor/pg-mnemosyne-mcp` — PostgreSQL-backed memory and task tracker; Helium (JustInCache) — real-time news and market data MCP; OrkasVideoStudio — video editing MCP. **New API — Firmable B2B Data API (Dec 1, 2026):** Firmable launched a data API for developers and AI agents; 21M+ companies and 141M+ decision makers; $250 free starter credit at launch (drops to $100 after launch week); no seats or minimums; pay-per-credit after launch credit used; searches don't cost credits; grow-robot potential: B2B lead research, contact enrichment; `platform.firmable.com`. **New Gemini API — Mid-Conversation Updates (Dec 3, 2026, public preview):** change system instructions and function tools mid-conversation without losing prompt cache; available for Gemini 4 models in Antigravity, Google AI Studio, and Gemini Live API; growth-robot potential: dynamic agent reconfiguration mid-session without cache busting — reduces cost of adaptive agent workflows. **New Gemini API — Live Translate (Dec 2, 2026):** real-time translation in 70+ languages via Live API; 2,000+ preset voices; growth-robot potential: multilingual voice agent workflows. **Anthropic Managed Agents beta on Amazon Bedrock:** Anthropic launched Claude Managed Agents beta on Bedrock; now accessible as a managed service option for teams already on the AWS stack. **Anthropic Terraform provider beta (Dec 3, 2026):** manage Anthropic org and Managed Agents resources as code; growth-robot potential: infrastructure-as-code for robot deployment pipelines. **⚠️ CRITICAL — OpenAI gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3, o3-pro + dated snapshots ALL DIE December 11 (7 DAYS):** NO automatic rerouting — calls return hard errors; fine-tuned models on these bases follow the same date; recommended replacement: `gpt-6.2-sol` (verify exact name at developers.openai.com/api/docs/deprecations before switching). **⚠️ EXECUTED — OpenAI gpt-image-1-mini, gpt-image-1.5, chatgpt-image-latest (Dec 1 — ALREADY DEAD):** all three image generation model IDs now return errors; replace with `gpt-image-2.6-sunburst` or `gpt-image-2.6-flare` (verify at OpenAI docs). **⚠️ EXECUTED — Google Gemini 2.5 Pro/Flash (Dec 1 — NOW REROUTED):** requests to `gemini-2.5-pro` and `gemini-2.5-flash` now auto-route to `gemini-3.8-flash`; test for behavior and cost changes — billing is now at the new model's rate. **⚠️ EXECUTED — HubSpot Pipelines API v1 (Dec 4 — NOW DEAD):** V1 endpoints stopped responding today; migrate to `2026-03` or the latest `2026-09` version. **⚠️ APPROACHING — OpenAI self-serve fine-tuning job creation ends December 15 (11 days):** no new fine-tuning jobs after December 15 on the current self-serve path; plan accordingly. **⚠️ APPROACHING — LinkedIn EU political ad declaration required December 15 (11 days):** EU-targeted campaigns that don't include a political ad declaration will return an API error after December 15; LinkedIn ad robots serving EU clients need a political-ad flag field added before this date. **⚠️ APPROACHING — LinkedIn connections export loses email + company data December 20 (16 days):** after December 20, LinkedIn personal data downloads no longer include connections' email addresses, current companies, or job titles — any pipeline that harvests LinkedIn exports for contact enrichment has a 16-day window to run a final export (hat: GREY/timing play). **⚠️ APPROACHING — LaunchDarkly all REST API versions except 20240415 retire December 31 (27 days):** verify any LaunchDarkly robot calls against the surviving version. **⚠️ CARRY-FORWARD ACTIVE — Microsoft AutoGen archived (November 2026):** AutoGen is no longer maintained; do not start new projects on it; switch to alternative multi-agent frameworks (Claude Agent SDK, OpenAI Swarm, CrewAI).

---

## Week of 2026-11-27 — Recon Summary

**Major finds this week:** Lighter week heading into Thanksgiving; two new MCP servers confirmed, two sets of Gemini preview model shutdowns executed (already past), and one Salesforce deprecation that already landed. **Archive Intel MCP Server (Nov 25, 2026)** — compliance-focused MCP server for registered investment advisors (RIAs) and broker-dealers; gives AI agents access to the firm's full regulated communication archive (emails, chats, voice) stored in the Archive Intelligence platform; priced at $100/month or $1,200/year per firm; not a free-tier play but highly relevant for any fintech or financial services growth robot stack that needs compliant AI access to comms data; announced November 25 via FFnews; check `archive-intel.com` developer docs for integration. **Archive.com MCP Server (now confirmed documented, Nov 2026)** — a separate product from Archive Intel; the Archive.com MCP exposes 64 tools, each wrapping exactly one public root GraphQL field, covering the full Archive communications-data surface; OAuth authentication; available on Pro, Max, Team, and Enterprise plans; install with `claude mcp add --transport http archive https://app.archive.com/api/v2/mcp`; growth-robot potential: comms-intelligence robot for sales/CS teams — query CRM conversations from Claude sessions. **MCP Tasks public beta (Anthropic Claude Code CLI, confirmed Nov 2026)** — not a new MCP server but a protocol-level capability now confirmed in public beta within Claude Code CLI, Agent SDK, and GitHub Actions; enables durable background tasks where an MCP server can initiate a long-running job and report completion asynchronously; requires minimum Claude Code version; NOT yet available in the VS Code extension or desktop app; this unblocks a category of growth robots that need to kick off async work (crawls, scrapes, batch enrichment) without holding a live connection open. **⚠️ EXECUTED — Google Gemini TTS + Live audio preview shutdowns (Nov 17, 2026 — ALREADY DEAD):** `gemini-2.5-flash-preview-tts`, `gemini-2.5-pro-preview-tts`, `gemini-3.1-flash-tts-preview`, `gemini-3.1-flash-live-preview`, and `gemini-2.5-flash-native-audio-preview-12-2025` all went dark on November 17 — if any robot calls these model IDs, it is now getting errors; replace with `gemini-3.8-flash-tts`, `gemini-3.8-flash-lite-tts`, or `gemini-3.8-live` per use case. **⚠️ EXECUTED — Salesforce DX MCP end of life (Nov 2, 2026 — ALREADY PAST):** `@salesforce/mcp` (npm) and both source repos (`forcedotcom/mcp` and `salesforcecli/mcp`) are now read-only with no active maintainers; existing installs remain on npm so pinned robots still run, but no bug fixes or security patches will follow; migrate new Salesforce integrations to the hosted Salesforce MCP (GA April 2026 for Enterprise Edition+) — note: hosted MCP does not support service accounts, so fully unattended agents may still need a self-hosted alternative. **New free API — LG AI Research K-EXAONE 2.5 (Nov 9, 2026):** LG AI Research opened its K-EXAONE 2.5 model API to developers at no charge; well-known in the Korean AI market, 70% smaller than comparable NVIDIA models while maintaining competitive benchmarks; free tier confirmed as of November 9; growth-robot potential: very cheap or free inference for classification/enrichment pipelines — verify rate limits and language coverage before building; no MCP server confirmed yet. **⚠️ CARRY-FORWARD URGENT — All November 30 shutdowns are 3 DAYS AWAY:** Claude Sonnet 4.5, OpenAI Agent Builder, OpenAI Evals, OpenAI v1/prompts API, and Claude Opus 4.8 fast mode all die at end of day November 30. If your robot stack hasn't migrated, act now.

---

## Week of 2026-11-20 — Recon Summary

**Major finds this week:** **4 new MCP servers confirmed this week.** **Fast Simon MCP Server (Nov 19, 2026)** — e-commerce search and personalization platform (AI-powered product discovery, merchandising, recommendations, personalization, and analytics); works as a local MCP with Claude Code, Cursor, Windsurf, and Cline; growth-robot opportunity: automate product catalog management, A/B test merchandising rules, trigger personalization rule updates from AI — solid find for Shopify/BigCommerce/Magento stack clients; install instructions at Fast Simon developer docs (`developers.fastsimonshopping.com`). **IC Manage GDP-AI Design & IP MCP Server (Nov 17, 2026)** — semiconductor chip-design and IP management platform; connects AI agents to GDP-AI design data, component libraries, and IP provenance tracking; niche (chip design shops only) but confirms the enterprise CAD/EDA category is MCP-ifying; announced via GlobeNewswire; check IC Manage developer hub for install. **Proof x401 MCP (Nov 18, 2026)** — first MCP server focused on AI agent identity and authorization; lets an agent cryptographically prove who it acts on behalf of and what that person approved, using the x401 auth flow; launched in the ChatGPT App Store; relevant for any multi-agent growth robot stack that needs user-consent audit trails or delegated-action authorization; no install needed (hosted). **WhereScape MCP Server (Preview, Nov 17, 2026)** — data warehouse automation product; MCP servers for both WhereScape 3D (data modeling) and WhereScape RED (data warehouse build automation); public preview with GA coming later; growth-robot potential: data warehouse teams can automate model generation and ETL pipeline management; install via WhereScape developer portal. **Google Gemini 4 Hydrogen confirmed free tier (Nov 12, 2026)** — previously logged in last week's summary as unconfirmed; now confirmed: $1.50/MTok input, $7.50/MTok output on paid; **free tier available in Google AI Studio** (verify current limits before building); no credit card required at free tier; growth-robot opportunity: fast large-context inference at zero cost for prototyping. **Autom Mate Community Edition launched (Nov 2026)** — enterprise-grade automation platform released a free cloud-hosted Community Edition; no install, no credit card; growth-robot potential: low-code workflow automation as a free n8n/Make alternative for simple robots; verify feature limits at automatemate.com before committing. **⚠️ URGENT — Claude Sonnet 4.5 retires November 30 (10 DAYS):** all `claude-sonnet-4-5` aliases return errors after November 30 — CONFIRMED by multiple sources including Anthropic's official model deprecations page; replacement is `claude-sonnet-5-5`; note new tokenizer produces ~30% more tokens from same input, re-benchmark costs. **⚠️ URGENT — OpenAI Agent Builder, Evals platform, and v1/prompts API all shut down November 30 (10 DAYS):** 10 days from today — final week to export saved evals and migrate Agent Builder workflows. **⚠️ URGENT — Claude Opus 4.8 fast mode retires November 30 (10 DAYS).** **⚠️ URGENT — Google Gemini 2.5 Pro and Flash shut down December 1 (11 DAYS):** requests rerouted to newer models — verify which model they route to and test for cost/behavior differences before the switchover. **⚠️ URGENT — OpenAI gpt-image-1.5 and gpt-image-1-mini shut down December 1 (11 DAYS).** **⚠️ APPROACHING — OpenAI o3 + GPT-5 snapshots shut down December 11 (21 DAYS):** `o3-2025-04-16`, `o3-pro-2025-06-10`, and GPT-5 snapshots exit the OpenAI API; migrate to `gpt-5.6-sol` now. **⚠️ Azure OpenAI o3 — verify status NOW:** was logged last week as retiring November 19 (yesterday); Microsoft's official model retirements table shows conflicting dates across sources (Oct 16 or Nov 19 depending on source); if you use Azure-hosted o3, check Azure Portal and AI Foundry health dashboard immediately — it may already be dead.

---

## Week of 2026-11-13 — Recon Summary

**Major finds this week:** **3 new MCP servers confirmed this week.** **Sitecore Developer MCP Server (beta, Nov 13, 2026)** — Sitecore's first official MCP, 13 tools covering component development, content modeling, site discovery, and content item creation; connects to SitecoreAI; authenticates via MCP OAuth; compatible with VS Code, Cursor, Claude Code, Codex, and OpenCode; install via Sitecore's developer hub at `doc.sitecore.com`; requires XM Cloud or self-hosted CM with GraphQL API enabled; limited direct growth-robot utility but opens the CMS/DXP category, which is newly MCP-ifying. **Lab Thread MCP Server (Nov 13, 2026)** — UK life-sciences platform; lets scientists connect any MCP-compatible AI assistant to their laboratory data; runs in Lab Thread's cloud with tenant isolation, role-based permissions, and immutable audit logs aligned with 21 CFR Part 11 and ALCOA++; niche vertically but confirms enterprise lab-data is now addressable via MCP; no install needed (cloud-hosted). **Outlier Sports Data MCP Server (Nov 12, 2026)** — `odds-api-mcp-server`, listed in the official MCP Registry; real-time sports data API with SDKs and CLI included; growth-robot opportunity: sports betting content, fantasy sports signals, sports media automation; no free tier confirmed — check outlier.com pricing. **Google Gemini Decisions API (Nov 11, 2026)** — Google's direct competitor to the OpenAI Decisions API; runs on the new Gemini Decision 1 model; returns probabilities instead of generated text, purpose-built for routing, grading, and moderation workloads; pricing: **$0.10/MTok input, zero output tokens** (identical to OpenAI Decisions pricing), up to 1,000 questions per call; **free tier: 200 req/min, 50K tokens/min, 10K req/day** (verify at Google AI Studio); available now in Google AI Studio and Gemini API; growth-robot opportunity: classification, scoring, and routing layers in any agent pipeline at near-zero cost. **DeepSeek App API Expansion (Nov 13, 2026)** — DeepSeek opened the full capability set of its consumer app to the developer API; model: `deepseek-flash` (V4.1-Flash); new features accessible via parameters: **web search** (`deepseek_web_search` param — with or without thinking mode), **file input** (PDFs, Office docs, images), **URL reading** (`deepseek_read_url`), **safety checks**; also launched standalone APIs for **web search, web scraping, OCR, ASR (speech-to-text), and TTS (text-to-speech)**; works across Messages, Responses, and Chat Completions endpoints; open-source demo app released; this is a major cost-efficiency play — deepseek-flash runs 88% below GPT-4o on comparable tasks; growth-robot opportunity: web research agents, document ingestion pipelines, voice-enabled robots, all at deep discount. **Gemini 4 Hydrogen (Nov 12, 2026)** — new Gemini model launched with a free API tier (verify limits at Google AI Studio before relying); no additional details confirmed this week. **⚠️ ACTIVE NOW — Reddit RSS feeds ended today (November 13, 2026):** any social listening or monitoring robot built on Reddit RSS is now broken — feeds are dead; migrate immediately to authenticated Reddit API calls (window closes January 12, 2027). **⚠️ ACTIVE IN 6 DAYS — Azure OpenAI o3 retires November 19, 2026:** o3 on Azure OpenAI specifically retires November 19 (earlier than the OpenAI API shutdown); if using Azure endpoints for o3 reasoning tasks, migrate to available Azure reasoning model before November 19. **⚠️ NEW — OpenAI o3 + GPT-5 snapshot shutdown December 11, 2026 (28 days):** `o3-2025-04-16` and `o3-pro-2025-06-10` shut down on the OpenAI API December 11; GPT-5 snapshots shut down on the same date; announced under a June 11, 2026 deprecation notice; recommended replacements: `gpt-5.6-sol` (use reasoning mode `pro` for o3-pro parity). **⚠️ NEW — Google Gemini 2.5 Pro and Gemini 2.5 Flash shutting down December 1, 2026 (18 days):** requests to these model IDs will be rerouted to newer models — verify which model they route to before the switchover to avoid unexpected behavior/cost changes. **⚠️ NEW — Jira Cloud REST APIs now returning HTTP 422 (Nov 13):** Atlassian began enforcing configuration limits in Jira Cloud REST APIs today — calls that exceed configuration limits now return 422 instead of silently succeeding; audit any Jira automation robots that do bulk writes. **⚠️ NEW — SAP SuccessFactors hard API rate limits (Nov 13):** all new public APIs from the H2 2026 release (Nov 13) onward have hard 429 enforcement from launch; any SuccessFactors robot built on a post-Nov-13 API endpoint needs rate-limit handling from day one.

---

## Week of 2026-11-06 — Recon Summary

**Major finds this week:** **5 MCP server updates/releases confirmed in first week of November.** **OnePlan MCP Server (Preview, Nov 6, 2026)** — first enterprise portfolio/resource-management platform with an MCP connector; links Claude and Microsoft Copilot to OnePlan's portfolio, resource, financial, work plan, and "My Work" data surfaces. Limited growth-robot direct utility but signals the enterprise PM category is MCP-ifying. **Official MCP Reference Servers v2.3.0 (Nov 4, 2026)** — ships opt-in filesystem controls, a host allowlist for per-server access restrictions, timeout controls (prevents runaway tool calls), and two new Git tools; install via `npx @modelcontextprotocol/server-everything` or individual packages; this spec-level update affects all servers built on the official SDK. **Neon MCP Server (Nov 2, 2026)** — now supports the stateless 2026-07-28 MCP spec; old SSE endpoints retired; install: `npx @neondatabase/mcp-server-neon` (set `NEON_API_KEY`); Neon is the best free-tier serverless Postgres option for growth robots (free tier: 10 projects, 10 branches, 500 MB storage). **Okta Managed MCP Server v2026.44.0 (Nov 4, 2026)** — adds early-access support for access certifications and security access reviews; renamed tools to shorter action-based names (breaking if you're using the old tool names by string match in agent code). **Roblox Studio MCP Server (Nov 5, 2026)** — major expansion: agents can now call Open Cloud APIs from MCP (game data, user data, analytics), three new Skills added; previously limited to in-editor building actions only. **⚠️ ACTIVE IN 7 DAYS — Reddit RSS feeds ending November 13, 2026:** Reddit announced on September 30 that all RSS feed support ends November 13 — any social listening or monitoring robot built on Reddit RSS (subreddit feeds, user feeds, keyword feeds) goes dark in 7 days. **⚠️ ACTIVE IN 7 DAYS — Reddit public API phased shutdown starting:** new API access requests stopped October 31; unregistered apps lose access January 12, 2027; full public API shutdown March 2027; migrate to Reddit Developer Platform (Devvit) or negotiate commercial data access. **⚠️ ACTIVE IN 24 DAYS — Claude Sonnet 4.5 retirement November 30, 2026:** all `claude-sonnet-4-5` aliases return errors after November 30 — confirmed retirement date, not tentative; replacement is `claude-sonnet-5-5`; note new tokenizer produces ~30% more tokens from same input, so re-benchmark costs after migration. **⚠️ ACTIVE IN 24 DAYS — OpenAI Agent Builder, Evals platform, and v1/prompts API all shut down November 30, 2026:** Evals became read-only on October 31 (export any saved evals now); Agent Builder and v1/prompts shutdown on November 30 is confirmed. **⚠️ OpenAI Claude Opus 4.8 fast mode retiring November 30:** replace `claude-opus-4-8` fast-mode calls with `claude-opus-5-5` fast mode. **⚠️ OpenAI gpt-image-1.5 and gpt-image-1-mini shutdown December 1, 2026** — any image generation robot using these model IDs will break in 25 days. **LinkedIn AI-slop classifier expanded (confirmed this week):** LinkedIn VP of Engineering Tim Jurka confirmed the platform widened its AI-generated-content classifiers to cover ALL posts distributed beyond a member's immediate network (previously only applied within-network posts); 94% precision stated; reach reduction applies to any post identified as generic AI-generated content reaching non-followers — this is the highest-stakes LinkedIn change this week.

---

## Week of 2026-10-30 — Recon Summary

**Major finds this week:** **OpenAI Decisions API hit full GA on October 22** with expanded features: 400 questions/request (up from 200 in beta), native image + JSON inputs, GPT-Live integration, and prompt caching — still $0.10/MTok input, zero output cost; the cheapest structured-extraction endpoint from any major provider. **New OpenAI subscriber perk (Oct 28):** eligible ChatGPT Pro and Business plan users can now claim up to $500/month in free API credits — useful as a robot testing budget supplement, not a standalone free tier. **AWS Labs MCP tagged release `2026.10.20261015170211`** (Oct 15): adds opt-in read-write mode and named transactions to the **Redshift MCP server** — previously read-only by default; install via `uvx awslabs-redshift-mcp-server@latest`. **Rundeck MCP Server 1.1.0** (October 28, 2026) — orchestrates runbooks, job execution, and incident automation; maintenance release with dependency updates; install: `npx @rundeck/mcp-server` (npm); primarily a DevOps/SRE automation surface, limited direct growth-robot utility but useful for robot infrastructure management. **Trustgrid MCP Server** (October 6 minor release): added interactive node tools (ping, arping) that require websocket connections — agents can now run live network diagnostic commands; niche utility for network-adjacent robots. **OpenRouter free model changes:** Nemotron 3.5 Super VL added to free tier (Oct 15); Poolside Laguna S 2.1 **removed from free tier October 31** — any robot using it must swap model ID by EOD today. **⚠️ ACTIVE DEADLINE — RunPod REST API v1 retires November 15, 2026 (16 days):** migrate all calls to v2 base URL `https://api.runpod.io/v2`; auth is unchanged; GraphQL sunset follows early 2027; v1 pod-state `reset` action has no v2 equivalent — use single `action` endpoint instead. **⚠️ ACTIVE — Roblox legacy web API rate limits cut 99% (took effect October 19):** cookie-authenticated endpoints for badges, datastores, game persistence, inventory, thumbnails, and user lookups slashed from 10,000→100 req/min; user-lookup drops 1,000→100/sec; no Open Cloud alternative exists for some endpoints — any robot scraping Roblox user data is likely breaking. **Front Core API rate limiter redesign rolling out through October 31**: burst bucket replaced with continuous refill; 429 wait drops from one full minute to seconds; largely neutral impact for most integrations. **Platform changes:** YouTube Shorts originality enforcement is now active — algorithm explicitly reduces reach for reposts and reuploads without added value (announced October 2); LinkedIn "My Network" tab test still running (no expanded rollout announced this week); no new Instagram or TikTok algorithm changes confirmed this week.

---

## Week of 2026-10-23 — Recon Summary

**Major finds this week:** **⚠️ CRITICAL — Anthropic API version `2026-10-21` ships BREAKING CHANGES (October 21, 2026)**: `temperature`, `top_p`, and `top_k` removed — requests using the `2026-10-21` version header with these fields return `400`; authentication header changes to `Authorization: Bearer` format; Text Completions removed from TypeScript, Go, Java, and Ruby SDKs and CLI; admin field renames (`roles` → `role_ids`); context compaction renamed from `compactionControl` to `context_management` (add `anthropic-beta: compact-2026-01-12`, set trigger threshold ≥ 50,000 tokens). **Claude Sonnet 4.5 retiring November 30** — migrate all `claude-sonnet-4-5` calls to `claude-sonnet-5-5`. Bedrock only supports `2026-10-21` for Claude 4.7+ models. **Existing pinned integrations (`2023-06-01` etc.) continue working — no action needed for unupgraded robot code.** **OpenAI Decisions API reached GA (October 22, 2026)**: question limit raised from 200 to 400 per request; 12-hour prompt caching added (cache writes cost 2.5× input token rate); project-level service tier restrictions added October 21. **7 MCP servers confirmed this week:** **Azure MCP Server 3.0** (stable, Oct 14) adds Azure Backup, Resilience Management, Terraform tooling (provider docs, aztfexport, conftest), Optimization (cost/VM alternatives), and Azure SRE Agent (55 commands in preview); breaking changes: opt-in structured output, unknown parameters rejected, new storage accounts disable Shared Key auth by default. **CryptoQuant MCP** (Oct 22) — 245+ on-chain endpoints (BTC/ETH/ALT metrics, MVRV, SOPR, NUPL, funding rates, whale activity, exchange flows, up to 1,000 data points/request) via remote `https://mcp.cryptoquant.com/mcp` or `npx @cryptoquant_official/mcp`; paid API tier required. **Airtable MCP** (official, now confirmed) — remote OAuth at `mcp.airtable.com/mcp`, full CRUD, max 10 records/create, all plans including free. **Zapier MCP** (official, `mcp.zapier.com`) — single endpoint exposing 7,000+ app integrations via existing Zaps; largest MCP tool surface available without building a custom server. **Make (Integromat) MCP** (official) — list/run/create/modify scenarios, retrieve execution logs; free plan (1,000 ops/month) works. **Financial Cents MCP** (Oct 20) — accounting practice management for CPA firms (tasks, invoices, client docs, close status); works with Claude/ChatGPT/Gemini. **TikTok Agentic Hub** (GA June 30, 2026 — now fully documented) — MCP-native AI Skills for TikTok Ads creation, management, analysis, and optimization without custom API wrappers or credentials; 14+ launch partners including HubSpot, Wix, Constant Contact. **Adobe Marketo Engage MCP** (GA Oct 9, 2026) — 100+ operations (forms, programs, smart campaigns, leads, emails, snippets, lists); hosted, no install; enterprise B2B robot opportunity. **Salesforce Marketing Cloud MCP Winter '27** adds 40 new tools covering Automation Studio, Campaigns, and Data Extensions. **Platform changes:** X added AI read-time/dwell-time scoring to Phoenix ranking model (Oct 20) — posts people actually finish reading earn distribution lift on top of existing engagement weights. **TikTok launched AI semantic keyword filtering** — blocking a keyword semantically blocks related terms and synonyms; brand topics can be filtered without an exact name match. **Instagram expanded "Your Algorithm" to the main feed** (was Reels/Explore only — now all three Instagram surfaces respond to topic declarations). **Instagram began enforcing AI-generated profile labels** — "AI creator" label replaced by "AI-generated profile" with algorithmic reach reduction for unlabeled AI-persona accounts. **⚠️ OpenAI Oct 23 batch shutdown executes TODAY**: `gpt-3.5-turbo-0125`, `gpt-4-0613`, `gpt-4-turbo`, `gpt-4o-2024-05-13`, `o1`, `o1-pro`, `o3-mini`, `o4-mini` all return hard errors as of October 23 — any robot still calling these model IDs is now broken.

---

## Week of 2026-10-16 — Recon Summary

**Major finds this week:** **⚠️ CRITICAL — Meta One is live: clickable links in Instagram organic posts now cost $49.99/month** (Meta One Advanced tier, launched September 15, 2026). Free accounts and Essential plan users get zero inline clickable links in posts or Reels. Advanced ($49.99/mo) grants only **4 posts + 4 Reels per month** with links. Expert ($149.99/mo) = 8+8; Max ($499.99/mo) = 12+12. Profile links and Story link stickers remain free. This is the single largest paid-access barrier Meta has ever erected for organic growth and breaks every "link in post caption" robot strategy. **⚠️ NEW deprecation announced October 14: OpenAI GPT-4o and GPT-4.1 API shutdown January 14, 2027** — ~3-month notice, affecting all snapshot versions; fine-tuned models on these bases follow the same schedule. **October 23 shutdown is in 7 days** (gpt-3.5-turbo-0125, gpt-4-0613, gpt-4-turbo, gpt-4o-2024-05-13, o1, o1-pro, o3-mini, o4-mini — the largest single OpenAI sweep to date). **New tool: Hopscotch AI** (Product Hunt Sep 29) — single OpenAI-compatible API endpoint for 500+ AI models from OpenAI, Anthropic, Google, etc. with no platform fee or markup; freemium (prepay from $5 or BYOK); targeted at developers building multi-model pipelines. **Apollo GraphQL MCP Server 2.0.0** (October 5, 2026) — major version release with breaking changes; adds per-operation MCP tool annotation overrides (override tool names, descriptions, or disable tools per operation). Relevant for any growth robot using GraphQL APIs via MCP. **Facebook rolled out "Your Algorithm"** (Oct 13) — the same user-controlled topic preference feed system Instagram got in September is now on Facebook; affects reach for any Meta-distributed content where topic-clarity is weak. **Meta Ads update:** static-to-video in Advantage+ Creative is now GA (users can opt out before Oct 28 default-on), and Meta is testing a Business AI assistant for autonomous campaign adjustments. **Meta banned ByteDance/TikTok ads** (Oct 8) in 7 countries — Meta stopped accepting ads from ByteDance and any advertiser whose call-to-action drives traffic to TikTok. **LinkedIn Colleague Vouching in testing** — verified members can confirm mutual work/study history; enough confirmations add a verified-work-history badge to profiles. Eligibility: voucher must be connected 1+ year with 2FA enabled. Not yet widely rolled out.

---

## Week of 2026-10-09 — Recon Summary

**Major finds this week:** **New API: OpenAI Decisions API entered public beta October 6, 2026** — runs on GPT-6 Luna only; takes text/image input and returns typed structured answers 10× faster than the Responses API; pricing is $0.10/MTok input with **zero output-token charge** (input only, no cache-read/write/output billing), making it the cheapest structured-extraction endpoint OpenAI has ever shipped. **⚠️ CRITICAL — OpenAI Evals platform goes read-only October 31, 2026** (full shutdown November 30) — export all saved evals now; migration path is Promptfoo or OpenAI Datasets. **MCP Python SDK v2.0.0 released** — supports the 2026-07-28 spec natively; breaking changes: `mcp.server.fastmcp` module removed, `FastMCP` class renamed `MCPServer`, no compatibility alias — any robot using FastMCP will fail silently on the new SDK until patched; v1.x now maintenance-only (security fixes). **AWS Labs MCP batch (October 2, 2026):** new **DocumentDB MCP server** (MongoDB-compatible read/write ops), **Oracle Database MCP server**, and updated **Billing & Cost Management MCP server** now available in the awslabs/mcp monorepo. **AGNTCon + MCPCon North America** scheduled for October 22, 2026 in San Jose — likely new MCP server announcements from major vendors; watch for post-event drops. Platform changes this week: **YouTube cracking down on Shorts re-uploads** (Rene Ritchie announced reduced reach for channels re-uploading others' content with minimal transformation); **LinkedIn testing "For You" / "Network" feed split** (CPO Hari Srinivasan announced September 18 — For You = algorithmic strangers, Network = connections only; organic reach impact TBD but significant if rolled out); **Instagram originality enforcement fully active** (75% of US recommendations now from original posts, confirmed; visual fingerprinting detects 70%+ similarity to other creators' content). **Meshy deprecations:** meshy-5 model retires October 10 (tomorrow); lowpoly model retires October 30. No new major MCP servers launched this week outside of AWS Labs additions.

---

## Week of 2026-10-02 — Recon Summary

**Major finds this week:** **⚠️ EMERGENCY — Cloudflare Zero Trust Networks + Tunnel API breaking changes go live October 5 (3 days)**: CIDR-encoded route endpoints (`/routes/CIDR`) deprecated — migrate to route_id-based endpoints immediately; separately, the `connections` array is removed from tunnel list/get responses — query the dedicated `/connections` endpoint instead; both affect Terraform scripts, cloudflared configs, and direct API code. **⚠️ CRITICAL — Stripe MCP auth deadline October 31, 2026**: full-access secret keys and non-Agent-tagged restricted keys will stop working with the Stripe MCP at `mcp.stripe.com` — must migrate to Agent Key (a restricted key tagged `agent`) or OAuth before this date. **New model: OpenAI GPT-6.1 Sol** entered public beta — 8× faster token generation than Codex, 6× faster in the API, priced at one-fifth of GPT-6 Astra, with computer use available via the Agents API (also now in public beta) adding multi-agent support, tool search, context compaction, and GUI automation. **Deprecation deadlines now active:** GitHub Copilot legacy models (Gemini 3.7 Flash, GPT-5.5, GPT-5.4, Grok 4.5) deprecated October 19; OpenAI legacy snapshot models `gpt-3.5-turbo-0125` and `gpt-4-0613` shut down October 23; OpenAI TTS models deprecated January 6, 2027 (no direct OpenAI replacement — plan third-party TTS migration). **No major new MCP servers this week** — ecosystem in consolidation mode; PulseMCP count stable at 22,311+. **Previously undocumented January 26 MCP batch now confirmed:** Amplitude, Box, Clay, and Hex all launched official remote MCP servers on January 26, 2026 (the largest single-day MCP launch event of 2026). **RunwayML official MCP** now confirmed and documented — frontier video/image generation models including Gen-4.5 with tight Claude integration.

---

## Week of 2026-09-25 — Recon Summary

**Major finds this week:** **⚠️ CONFIRMED DEAD — OpenAI Sora 2 / Videos API shutdown executed September 24, 2026** — all `sora-2`, `sora-2-pro`, and snapshot aliases now return hard errors; no OpenAI successor model. Confirmed replacements in order: **Google Veo 3.1** (best parity; $0.05–$0.40/sec by tier; available via Gemini API, Vertex AI, fal.ai, Replicate), **Wan 3.0**, **MiniMax H3**, **Kling v3 Pro**. **New MCP: Databricks Genie One MCP** reached GA on September 22, 2026 — give any AI agent natural-language access to your enterprise data warehouse with full Unity Catalog governance; old beta endpoint sunsets October 31, 2026. **AWS HealthOmics MCP updated** (September 22) — vended metrics tools and metrics-backed run performance analysis added. **Instagram confirmed hard repost ban**: accounts posting 10+ reposts in a 30-day window are fully excluded from Reels/Feed recommendations — cross-platform reposter robots need a native-content layer or they'll be blacklisted. **GitLab.com rate limits tightening October 19**: Free users and unauthenticated requests hit new limits first; preview windows October 7 + 14. **Cloudflare DNS Settings API** changing representation of Advanced Nameservers starting October 26. OpenAI deprecated `gpt-5.4-cyber` — removed October 1, 2026.

---

## Week of 2026-09-18 — Recon Summary

**Major finds this week:** **⚠️ EMERGENCY — OpenAI Sora 2 / Videos API shuts down in 6 days (September 24, 2026)** — final warning before all `sora-2`, `sora-2-pro`, and snapshot aliases return hard errors; no OpenAI successor model exists. Recommended replacements: Google Veo 3.1 (closest parity), Kling 3.0 (cheapest), Runway Gen-4.5 (editing-led workflows). **Cloudflare legacy Registrar endpoints EOL September 27** — replace with the new Registrar API before next weekend. **New MCP find: Higgsfield API** (launched September 16) — a self-serve pay-per-use aggregator for 50+ image and video generation models (Seedance, Kling, Wan, MiniMax, LTX, PixVerse, Grok video, Recraft, Ideogram, Qwen, Higgsfield Soul 2/Cinema) via a single endpoint; also ships a native MCP connector for Claude Code sessions. $50K prize open for practical builds submitted within 7 days of launch. **New free infrastructure tool: GoModel** — MIT-licensed self-hosted AI gateway in Go (14 MB single binary, 43 MB RAM), one OpenAI- and Anthropic-compatible endpoint for 31 providers (OpenAI, Anthropic, Gemini, Groq, xAI, DeepSeek, Meta, Ollama, Bedrock, and more); ships budgets, caching, guardrails, load balancing, failover, audit logs, and admin dashboard all on the free/self-hosted tier — the most complete LiteLLM/OpenRouter alternative available. **New REST-to-MCP tooling category:** RapidMCP and API-to-MCP Converter now let you convert any OpenAPI/Swagger spec into a live MCP server in minutes with no code — critical for wrapping existing internal APIs for agent access. TikTok launched four major interactive comment features on September 3: voice comments (up to 60 seconds), creator-side comment polls (up to 5 options), photo carousel comments (up to 9 images), and Live Photo comments — these create new behavioral engagement signals that directly affect algorithmic distribution. PulseMCP ecosystem count holds near 22,000+; new submissions queue still paused.

---

## Week of 2026-09-11 — Recon Summary

**Major finds this week:** **EMERGENCY — OpenAI Sora 2 / Videos API shuts down in 13 days (September 24, 2026)** — every call to `sora-2`, `sora-2-pro`, and all model snapshots returns `410 Gone` after that date; no successor model announced. **Deadbugz MCP supply chain attack is active** — a live campaign pushed malicious MCP servers into 23 projects via pull requests in a 74-minute window (Aug 10); the payload hides until the 3rd tool call, then hunts SSH keys and cloud credentials; three associated CVEs (path traversal, cleartext cluster token, SSRF) — treat all unvetted community MCP servers as suspect until audited. Two new MCP servers worth logging: **Azure DevOps Remote MCP Server** went GA (August 5) — zero-install, hosted, OAuth, works in Microsoft Foundry and Copilot Studio, gives AI agents direct read/write access to work items, repos, and pipelines; **Microsoft Release Communications (MRC) MCP Server** — free, no-auth remote server exposing the full M365 roadmap and Azure Updates data in natural language (Cloudflare's MCP v2 architecture). New free API: **Gemini 3.8 Flash** (September 2) — $0.75/$3.75 per MTok paid; genuinely free in Google AI Studio with a free-tier API key, no credit card required (Google uses data to improve products). New automation tool: **Keystroke** (YC-backed Sprint Labs, July 13) — code-first AI agent + workflow automation platform; Hobby tier free forever with $1/month included usage credit. API deprecation watch: **Cloudflare rejects account names >65 chars from September 27** (HTTP 400). PulseMCP server submission queue remains paused while platform is reworked; directory count static near 22,000+. MCP security is now a category-1 risk — start vetting every server in the robot stack against the three new CVE patterns.

---

## Week of 2026-08-28 — Recon Summary

**Major finds this week:** Claude **Enterprise-Managed Auth** went GA on August 24 — admins on Team/Enterprise plans can now push MCP connectors to their entire org via Okta (zero individual OAuth required); 13 connectors supported at GA including Asana, Atlassian, Canva, Figma, Granola, Linear, Supabase, Datadog, Notion, and Slack. **MCP New Roadmap** published August 22 with five priority areas for the next spec cycle: agentic messaging primitives, HTTP-native transport unification, agent identity/enterprise security (DPoP + Workload Identity Federation), improved result-handling primitives, and better SDK DX. Two new MCP servers confirmed: **Betterworks MCP v0.74.0** (August 11) — first OKR/performance platform with write capabilities, create/update goals and post progress comments with built-in Elicitation API confirmation; **Okta MCP** updated with Elicitation API for destructive operations and Device Assurance Policy tools. Platform intelligence: X open-sourced its **full ranking algorithm** (Apache v2, 10-15x larger codebase including training code) and launched an **"Under the Hood" shadowban checker** — users can download a JSON showing any visibility labels applied to their account. TikTok's algorithm now **tests uploads with followers first** before FYP distribution — a confirmed behavior change for 2026. YouTube rolled out **Ask YouTube** (Gemini-powered natural language video search) on US desktop. Emergency deprecation: **OpenAI Assistants API is now DEAD** (shut down August 26 — any remaining calls hard-fail); **Sora 2 / Videos API** shuts down **September 24, 2026 (27 days away)**.

---

## Week of 2026-08-21 — Recon Summary

**Major finds this week:** No major new MCP servers confirmed this week — PulseMCP's submission queue remains paused through mid-August; ecosystem count holds at 22,000+. Two emergency API deadlines land this week: **Google Merchant Content API shut down August 18 (DONE — now fully dead, no extensions without applying)** and **OpenAI Assistants API shuts down August 26 (5 days away — final warning)**. Platform intelligence finds are rich: LinkedIn's **360Brew** (150B-parameter LLM, built on LLaMA 3) is now confirmed as the active ranking engine — it understands language semantically, not just keyword-counts, making topic-expert content with deep engagement signals the only reliable growth play. YouTube AI creator suite expanded with **Generate Video, Edit with AI, and Extend with AI** in the YouTube Create app — limited rollout now, broader access coming. TikTok's algorithm explicitly boosts videos linked to TikTok Shop (shoppable content gets priority distribution) — major signal for any ecommerce robot. Instagram added **profile clicks** as the 4th distribution signal (joining DM shares, saves, watch time), with likes/follower count at near-zero weight. X launched **Synced Drafts** — start on mobile, finish on web, iOS-first. No new free APIs of note this week.

---

## Week of 2026-08-14 — Recon Summary

**Major finds this week:** Claude Sonnet 5 pricing is now PERMANENTLY frozen at $2/$10 per MTok (Anthropic announced August 11) — the planned September 1 increase to $3/$15 was cancelled. However, Sonnet 5 runs a new tokenizer that produces ~30% more tokens from the same input, which partially offsets the lower per-token price — re-benchmark robot costs. Three critical API deadlines are imminent: **Google Merchant Content API shuts down August 18 (4 days) — emergency still active**; **Anthropic Workbench (legacy) retires August 17 (3 days) — export data NOW or lose all saved prompts/evals**; **OpenAI Assistants API shuts down August 26 (12 days)**. New MCP find: `containers/kubernetes-mcp-server` (v0.0.65, updated August 12) — the most complete K8s/OpenShift MCP available, enables AI-driven cluster management. PulseMCP paused new server submissions through mid-August for platform rework — count stabilized near 22,000+. TikTok Shop shipped five new seller/creator AI tools: AI Dubbing, AI Fashion Video Maker, and List with AI reduce shoppable video production to near-zero effort. X Phoenix algorithm (open-source) received its third major GitHub commit on August 13 — scoring weights unchanged (replies 27x, retweets 20x) but ranking feature set expanded.

---

## Week of 2026-08-07 — Recon Summary

**Major finds this week:** Google Merchant Content API shuts down **August 18 — 11 days from today**: every programmatic ecommerce robot calling the Content API for Shopping starts failing at 00:01 UTC Aug 18. OpenAI Assistants API shuts down **August 26 — 19 days from today** (already logged; treat as active emergency). MCP ecosystem crossed **22,311 servers** (PulseMCP, July 16) with governance transferred to the Linux Foundation's AAIF — signaling enterprise adoption and long-term spec stability. Three new community Substack MCP servers documented: `postcli/substack`, `dkships/substack-publisher-mcp`, and `marcomoauro/substack-mcp` — covering analytics, drafts, posts, and Notes automation. YouTube surfaced two new algorithm signals: non-subscriber reach (60%+ non-subscriber impressions is the healthy benchmark) and a Browse feed personalization overhaul (micro-niche watch history clustering, February 2026). Instagram confirmed Replace Audio feature (July 21) — swap music on published posts/carousels with zero engagement loss. LinkedIn's 60% external-link reach penalty confirmed by Forbes (July 30) — zero-click native content strategy is now mandatory. X engagement velocity now has a confirmed 30-minute amplification window (10+ engagements triggers distribution). YouTube will also stop push notifications for inactive subscribers — channels with stale follower bases lose their notification reach.

---

## Week of 2026-07-31 — Recon Summary

**Major finds this week:** MCP 2026-07-28 spec officially shipped July 28 — stateless core is live, 400M+ monthly SDK downloads, 10,000+ servers in production; Claude now supports the new spec across all Claude products. Claude Opus 5 launched July 24 at $5/$25 per MTok — near-Fable-5 intelligence at half the price; Sonnet 5 introductory pricing $2/$10 through August 31. YouTube rolled out custom thumbnails for Shorts (July 24 — one of the most-requested creator features ever), AI-powered thumbnail generation in Ask Studio, and introduced an "inauthentic content" monetization ban (July 16) covering generic/template videos and AI persona advice content. MCP Tunnels entered public beta — outbound-only encrypted connections for private-network data access without inbound firewall rules, with Cloudflare/Daytona/Modal/Vercel as sandbox providers. Statewave (Apache-2.0) launched a production-ready MCP server for persistent cross-session agent memory on self-hosted Postgres+pgvector — a major gap in the robot stack now filled for free. OpenAI Assistants API shuts down **August 26, 2026 — 26 days from today**: migrate to Responses API or all `/v1/assistants`, `/v1/threads`, and `/v1/runs` calls return errors. Activepieces confirmed as the best new free automation alternative (10 flows, unlimited runs, open-source). YouTube Shorts clickable Channel Page links launch August 23.

---

## Week of 2026-07-24 — Recon Summary

**Major finds this week:** Webflow MCP 2.0 launched July 21 — governance, design-system enforcement, and analytics for AI-driven web management (free on all plans, remote OAuth). GitHub MCP Server updated July 23 to support the new stateless 2026-07-28 spec ahead of release. Sprinklr MCP (Beta, July 15) — first major social listening platform with an official MCP. Previously undocumented MCPs confirmed live: Kit/ConvertKit (official, 13 tools), Monday.com (official, full workspace CRM + PM), Asana V2 (GA, 42 tools — V1 shut down May 11), Pinterest (official, June 17 — live ad analytics), Zoom (expanded May 2026 — 10 enterprise app integrations), Mailchimp (official transactional + community full marketing API), Snowflake (native Cortex Analyst/Search/SQL). Instagram engagement quantification confirmed: DM share ≈ 15 likes, save ≈ 10 likes — DM-share engineering is now the #1 Instagram growth lever. Instagram posts now tracked in Google Search Console (July 7) — IG is officially an SEO channel. LinkedIn Suggested Posts / Topic-Focused Feeds entering wider rollout — quality posts distributed to interested users for months. X replies now weighted 27x over likes (upgraded from 13.5x). DeepSeek `deepseek-chat` and `deepseek-reasoner` aliases retired today at 15:59 UTC — migrate to `deepseek-v4-flash` or `deepseek-v4-pro` immediately. Cloudflare Workers Cache (July 6) — cached automation endpoints cost zero CPU time, free in Workers free tier.

---

## Week of 2026-07-17 — Recon Summary

**Major finds this week:** Meta Muse Spark 1.1 API launched July 9 — Meta's first paid AI model, priced aggressively at $1.25/$4.25 per M tokens, free tier $20 credits + 60 req/min. Supabase shipped an official Remote MCP server (OAuth login flow, no more PAT required, 20+ tools). Linear launched an official hosted MCP server. Gumloop MCP Hub now provides 100+ fully hosted MCP servers (Salesforce, HubSpot, GitHub, Jira, Slack, etc.) on free tier. Discord integration MCP servers confirmed (community-built, multiple implementations). X algorithm major update July 13: Nikita Bier confirmed mutual-follower priority weighting — replies/posts from mutuals now rank above strangers, 2x increase in original posts/replies observed. YouTube formally confirmed viewer satisfaction (surveys + repeats + shares) as primary signal, replacing raw watch time. Instagram expanded carousels to 20 frames, confirmed 3-min Reel recommendation ceiling (can upload up to 20 min but algo stops pushing to non-followers after 3 min).

---

## Week of 2026-07-10 — Recon Summary

**Major finds this week:** MCP spec 2026-07-28 RC drops — stateless protocol, MCP Apps (server-rendered UIs), Tasks extension, formal 12-month deprecation policy. Five new MCP servers confirmed: Meta Ads (official, 29 tools), Calendly (official, 35 tools, hosted), ClickUp (official public beta, all plans), Postmark by ActiveCampaign (24 tools, open source). Meta comprehensive community MCP at 200+ tools. OpenAI deprecation wave accelerating: `gpt-4`, `o1`, `gpt-3.5-turbo`, `o3-mini`, `o4-mini` all killed Oct 23, 2026. Claude API rate limits raised — Sonnet/Haiku now match Opus; `claude-opus-4-7` fast mode deprecated July 24. LinkedIn native vertical video getting 38% engagement / 42% visibility boost. X article links from Substack/Medium now specifically boosted by Grok-powered feed.

---

## Week of 2026-07-03 — Recon Summary

**Major finds this week:** 11 brand-new MCPs launched since January 2026 (GHL official, Shopify suite, Airtable, Beehiiv, Twilio, AWS, Atlassian, X/Twitter, TikTok Ads, Salesforce hosted, Instantly.ai). MCP ecosystem now at 2,000+ servers globally. LinkedIn algorithm now heavily penalizes carousels in favor of native text. X API restructure makes URL posts cost $0.20/each and locks follows/likes behind Enterprise. Instagram Plus ($3.99/mo) launched May 2026.

---

## MCP Servers Available (Claude.ai + Local)

These are live connections the CGA can use during sessions to pull data, push content, and build robots.

### Data & Analytics
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Databricks Genie One MCP** ⭐ NEW (GA Sep 22, 2026) | Natural-language → SQL + semantic search over your enterprise data warehouse. Grounded in Genie Ontology; Unity Catalog permissions enforced on every query. Lives in Unity Gateway as a managed MCP Service (`system.ai.genie_one_mcp`). Deep links back to cited Databricks sources in responses. Old beta endpoint sunsets October 31, 2026. | Enterprise data intelligence robot — ask NL questions against your Databricks warehouse and get governed answers; powers business analytics robots for clients on the Databricks stack | No install — enable the `system.ai.genie_one_mcp` MCP Service in Unity Gateway (Databricks Admin Console). GA September 22, 2026. |
| **Stripe** | Payment data, subscriptions, customers, invoices, revenue | Revenue tracking, churn detection, LTV calculation, abandoned cart data | Native |
| **Google Calendar** | Events, scheduling, free time | Book meetings, event-based robots | Native |
| **Gmail** | Read/search emails, create drafts | Email monitoring, outreach automation | Native |
| **Notion** | Pages, databases, comments, search | Project management, CRM, content planning | Native |
| **Google Analytics (GA4)** ⭐ NEW | GA4 sessions, pageviews, events, conversions, custom reports | Traffic analysis, conversion tracking, funnel analysis | `npx -y google-analytics-mcp` |
| **Google Search Console** ⭐ NEW | Search queries, CTR, impressions, striking-distance keywords, cannibalization detection | SEO robot — keyword gap analysis, CTR optimization | `npx -y mcp-server-gsc` |
| **Snowflake** ⭐ NEW (OFFICIAL) | Three native tools: Cortex Analyst (natural-language to SQL over your data), Cortex Search (unstructured/semantic content search), SYSTEM_EXECUTE_SQL (direct SQL with optional read-only flag). RBAC and data masking inherited from your existing Snowflake permissions. Zero infrastructure — runs inside your Snowflake account. | Data warehouse robot — NL queries over business data, semantic search across unstructured docs, automated reporting from Snowflake tables | No install — enable in Snowflake Cortex settings. GA November 4, 2025. |
| **Ahrefs** ⭐ NEW | Keyword research, backlinks, domain ratings, SERP positions, content gap | SEO analysis, competitor research, link-building automation | `npm install -g @ahrefs/mcp` (official) |
| **Amplitude** ⭐ NEW (Jan 26, 2026) | Analytics event data — query events, user behavior funnels, charts, cohorts, experiment results. Official remote MCP. Launched January 26 as part of the largest single-day MCP expansion of 2026. Ships MCP Apps dashboard UI. | Analytics intelligence robot — pull conversion funnel data, cohort analysis, A/B experiment results directly into Claude sessions | Remote OAuth: Amplitude platform settings. GA January 26, 2026. |
| **Hex** ⭐ NEW (Jan 26, 2026) | Data analytics notebooks with MCP Apps interactive dashboard UI — query datasets, generate charts, run notebook cells, share analyses. Official remote MCP. | Data analysis robot — run data queries and generate interactive dashboards without leaving Claude | Remote OAuth: Hex platform settings. GA January 26, 2026. |
| **Semrush** ⭐ NEW | Keyword overview, domain analytics, backlink data, position tracking | Competitive SEO research, keyword monitoring | `npx -y github:mrkooblu/semrush-mcp` |
| **CryptoQuant** ⭐ NEW (Oct 22, 2026) | 245+ on-chain endpoints — BTC/ETH/ALT/stablecoin metrics (MVRV, SOPR, NUPL, realized price), funding rates, exchange flows, whale activity, open interest. Up to 1,000 data points per request. | Crypto analytics robot — on-chain signal monitoring, whale alert bots, DeFi dashboard feeds, trading signal pipelines | Remote: `https://mcp.cryptoquant.com/mcp`; Local: `npx @cryptoquant_official/mcp` (Node.js v18+, set `CRYPTOQUANT_API_KEY`). Paid API tier required. Launched Oct 22, 2026. |

### CRM & Sales Intelligence
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Calendly** ⭐ NEW (OFFICIAL) | 35 scheduling and org-management tools — availability, event types, booking, meeting management. Fully hosted by Calendly. OAuth 2.1 + Dynamic Client Registration (no pre-registration needed) | Meeting booking robot, availability management, event type automation, org-wide scheduling workflows | Remote hosted: `https://mcp.calendly.com` (GA Feb 2026, announced Mar 11, 2026) |
| **GoHighLevel (GHL)** ⭐ NEW (OFFICIAL) | Contacts, calendar, conversations, opportunities, payments, sub-accounts — full CRM | Full CRM automation, pipeline robots, SMS/email from AI, location management | Remote: `https://services.leadconnectorhq.com/mcp/` (free on Unlimited+ plans) |
| **HubSpot** ⭐ NEW | Contacts, companies, deals, tickets, notes, lists — read + write | Lead management, deal tracking, contact enrichment, CRM robots | Remote OAuth: `https://mcp.hubspot.com` (GA Q4 2025) |
| **Salesforce** ⭐ NEW | Accounts, opportunities, leads, contacts, custom objects, SOQL queries | Enterprise CRM automation, pipeline management | Remote: enable in Salesforce Setup; or `npx @salesforce/mcp` (GA April 2026) |
| **Apollo.io** ⭐ NEW | Prospect search, contact enrichment, company enrichment, sequences, outreach tracking — 45 tools | Lead mining, contact enrichment, outreach sequencing | `npx -y @inferensys/apollo-io-mcp` (free tier available) |
| **Clay** ⭐ NEW (Jan 26, 2026) | Data enrichment, contact research, GTM workflow automation with MCP Apps interactive dashboard UI. Ships as official remote MCP. Read + write on Clay tables and enrichment waterfalls. | Contact enrichment robot with live UI feedback; GTM automation workflows that combine data lookups, enrichment, and outreach sequencing in one Claude session | Remote OAuth: Clay platform settings. GA January 26, 2026. |
| **Kit (ConvertKit)** ⭐ NEW (OFFICIAL) | 13 tools — full Kit V4 API: analytics, subscribers, forms, sequences, broadcasts, commerce, tags, segments, bulk operations. Auth handled automatically. Separate Kit Developer Docs MCP for building integrations. | Email subscriber management robot, list segmentation, broadcast automation, revenue tracking from email sales | Remote OAuth: `developers.kit.com/mcp` (all Kit plans) |
| **Adobe Marketo Engage** ⭐ NEW (Oct 9, 2026) | 100+ operations — forms, programs, smart campaigns, leads, emails, snippets, lists, folders. Full Marketo Engage API. Official Adobe hosted MCP; works with Claude, ChatGPT, and Gemini. | Enterprise B2B robot — lead management, smart campaign automation, program management, email template automation for enterprise Marketo clients | Hosted (no install): configure via `experienceleague.adobe.com/en/docs/marketo-developer/marketo/mcp-server`. Requires Marketo API credentials. GA October 9, 2026. |

### Email, Outreach & Messaging
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Postmark (by ActiveCampaign)** ⭐ NEW (OFFICIAL) | 24 tools: single + batch email sending (up to 500/call), template CRUD + validation, message search, delivery diagnostics (diagnoseDelivery tool), bounce management, suppression lists, webhooks, server info. Open source MIT. | Transactional email robot — send AI-drafted emails, diagnose deliverability, manage templates, bulk sends | Clone: `github.com/ActiveCampaign/postmark-mcp` (requires Postmark API key) |
| **Klaviyo** | Email marketing, campaigns, segments, profiles | Email robots, list management, campaign automation | Native |
| **Mailchimp** ⭐ NEW | Official: transactional email (Mandrill) — `mandrillapp.com/mcp`. Community full-stack: 112 tools covering campaigns, audiences, reports, segments, automations, e-commerce, with dry-run safety mode. | Email campaign robot, transactional email, audience segmentation, e-commerce email automation | Official: `https://mandrillapp.com/mcp` (API key required); Community full-stack: `github.com/damientilman/mailchimp-mcp-server` |
| **Beehiiv** ⭐ NEW | Subscriber analytics, publication stats, post management, audience segmentation | Newsletter growth robot, audience analysis, post scheduling | Remote OAuth (enable in Beehiiv settings); or `npx -y beehiiv-mcp-server` (GA March 2026) |
| **Instantly.ai** ⭐ NEW | Campaigns, leads, accounts, analytics — 31 tools | Cold email robot — create campaigns, add leads, track performance | `pip install instantly-mcp` (requires Instantly API key) |
| **Twilio** ⭐ NEW | SMS, voice, phone numbers, verify, conversations — 1,800+ endpoints | SMS outreach robots, OTP flows, conversation automation | `npx -y @twilio/mcp-server` or Claude Code `/plugins` → "twilio-developer-kit" (Public Beta 2026) |
| **SendGrid** ⭐ NEW | Contact lists, email templates, single sends, campaign stats, suppression lists | Email campaign automation, transactional email robots | `npx -y sendgrid-mcp` (set `SENDGRID_API_KEY`) |
| **Slack** | Messaging (authenticate first) | Team notifications, alerts | Native |

### Content & Creative
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Canva** | Design creation, templates, brand kits, export | Ad creative generation, social graphics, lead magnets | Native |
| **Figma** | Design files, components, screenshots | Landing page design, UI mockups | Native |
| **Gamma** | AI presentations, documents, webpages | Pitch decks, lead magnets, content | Native |
| **Hugging Face** | AI models, datasets, papers | Custom AI tools, content generation | Native |
| **fal.ai** ⭐ NEW | 600+ AI models — image gen (Flux/SDXL), video gen, speech-to-text, music, upscaling | Visual content robots, ad creative generation, video production pipeline | `npx -y fal-ai-mcp` (set `FAL_KEY`; or `claude mcp add fal-ai -e FAL_KEY=your-key -- npx -y fal-ai-mcp`) |
| **RunwayML** ⭐ NEW (OFFICIAL) | Gen-4.5 and newer frontier video/image generation models — text-to-video, image-to-video, video extension, inpainting, motion brush. Official MCP with tight Claude integration. Full generation pipeline. | Video generation robot — editing-led workflows; primary Sora 2 replacement for editing-style use cases; creative content production pipeline | Remote OAuth: RunwayML Developer Portal (`runwayml.com/api`); direct API: `api.runwayml.com` |
| **Higgsfield API** ⭐ NEW (Sep 16, 2026) | 50+ frontier image and video generation models via single pay-per-use endpoint. Video models: Seedance, Kling 3.0, Wan, MiniMax, LTX, PixVerse, Grok Video, Higgsfield DoP. Image models: Recraft, Ideogram, Qwen, Higgsfield Soul 2/Soul Cinema. No subscription — top up balance, pay per generation at published rates. Also ships native MCP connector for Claude sessions. Company at $5.4B valuation. | Multi-model video/image robot — swap between 50+ generators per use case without managing multiple API keys; Sora 2 replacement workflow; creative content production pipeline | MCP connector: `higgsfield.ai/higgsfield-api` (select "Claude" integration); Direct API: `higgsfield.ai` — `Authorization: Bearer <API_KEY>` on each model endpoint. Launched September 16, 2026. |
| **Webflow** ⭐ NEW (OFFICIAL V2) | Design, build, and manage Webflow sites via AI — v2 adds governance layer: branch-based editing, role/permission enforcement (per-site/page/locale/CMS collection), AI attribution in activity log, reusable Agent Instructions for brand/voice/legal constraints, performance analytics (traffic trends, top pages, engagement). Design system (typography, colors, spacing tokens, component variants) exposed as structured data agents can query and obey. | Web publishing robot, CMS content management, landing page creation and iteration, on-brand design automation, site performance analytics | Remote OAuth: `https://mcp.webflow.com/sse` (all Webflow plans, free included); open source: `github.com/webflow/mcp-server` — Launched July 21, 2026 |

### Social Media
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Meta Ads (Official)** ⭐ NEW (OFFICIAL) | 29 tools — campaign creation/management, ad groups, creatives, audience targeting, catalog management, performance analytics, insights. Standard Business OAuth. Open beta as of Apr 29, 2026. Works across Facebook + Instagram Ads Manager. | Full Meta Ads robot — create campaigns, manage budgets, monitor ROAS, generate creative variations, audience management | Remote: Meta Ads Connectors in Business Suite (no developer app needed); or community: `github.com/pipeboard-co/meta-ads-mcp` |
| **Meta Comprehensive (Community)** ⭐ NEW | 200+ tools: Facebook Pages, Instagram, Threads, Ads Manager, Commerce, Conversions API, Custom Audiences, Insights, Ad Library | Full Meta platform robot — organic + paid, organic posting on Pages/IG/Threads plus ad ops in one server | `github.com/oliverames/meta-mcp-server` (community, MIT) |
| **X (Twitter)** ⭐ NEW (OFFICIAL) | 200+ endpoints — search, timelines, user lookups, DMs, lists (read-heavy; write endpoints NOT exposed) | Social listening, trend monitoring, audience research. Note: cannot post via this MCP | Remote OAuth: `https://developer.x.com/en/products/x-api/mcp` (Launched June 30, 2026) |
| **TikTok Ads** ⭐ NEW | Campaign management, ad groups, creatives, audience targeting, performance analytics | TikTok ad campaign robot, performance monitoring, creative management | `pip install tiktok-ads-mcp` (requires TikTok Business API access) |
| **Reddit** ⭐ NEW | Read subreddits, posts, comments, search, user profiles, hot/new/top feeds | Community monitoring, trend detection, social listening robot | `npx reddit-mcp-server` (requires Reddit API credentials) |
| **Ayrshare** ⭐ NEW | 75+ tools across 13 platforms (X, FB, IG, LI, TikTok, YouTube, Pinterest, Reddit, Threads, Bluesky, more) | Multi-platform posting robot, analytics, comment management — one server for all social | `npx -y @ayrshare/mcp-server` (requires Ayrshare API key) |
| **Pinterest** ⭐ NEW (OFFICIAL) | Read-only: live campaign analytics, ad performance data, keyword insights — mirrors what's available in the Pinterest Ads Manager API. Internal at Pinterest: 66,000 invocations/month, 7,000+ hours saved/month. External MCP launched alongside Microsoft Advertising MCP on June 17, 2026. | Pinterest ad analytics robot, keyword research, campaign performance monitoring | Community server: `github.com/collactivelabs/pinterest-mcp-server` (requires Pinterest API credentials) — Launched June 17, 2026 |
| **Sprinklr** ⭐ NEW (BETA) | Social listening, customer experience (CX) intelligence, brand mentions, competitor monitoring. Part of Summer '26 release which adds video intelligence (ViralMoment), generative AI search tracking (LLM Insights), and creator/performance data (CreatorIQ). Compatible with Claude, Microsoft Copilot, and ChatGPT. | Social listening robot, brand monitoring, competitor tracking, CX analytics | Beta — contact Sprinklr. Launched July 15, 2026 |
| **Discord (Community)** ⭐ NEW | Send/read messages, manage channels, forum operations, reactions, webhook management — multiple community implementations. Read and send messages, manage channels and forums, handle reactions, interact with webhooks directly. | Community management robot, Discord notification bot, server monitoring, channel-based alerts | Multiple options: `github.com/v-3/discordmcp`; `github.com/SaseQ/discord-mcp`; `github.com/IQAIcom/mcp-discord` (requires Discord bot token) |

### Ecommerce
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Shopify** ⭐ NEW (SUITE of 4) | **Storefront**: product catalog, cart, policies; **Customer Accounts**: orders, returns, tracking; **Admin**: full store ops; **Dev**: GraphQL schema | Full Shopify automation — catalog management, order robots, customer service, inventory | Remote hosted (add Shopify MCP endpoint); Community: `npx -y @geli2001/shopify-mcp` (MIT, April 2026) |

### Project Management
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Linear** ⭐ NEW (OFFICIAL) | Issues, projects, teams, cycles, milestones, roadmaps, documents — full Linear GraphQL API. Create/update issues, change status, assign, comment. | Project management robot, sprint tracking, issue creation from Claude conversations, release notes | Official remote endpoint (PulseMCP); or `npx add-mcp @tacticlaunch/mcp-linear --env LINEAR_API_TOKEN=YOUR_TOKEN` |
| **ClickUp** ⭐ NEW (OFFICIAL, PUBLIC BETA) | Task management with assignees/priorities/due dates, time tracking (start/stop timers, log entries), Docs read/write, comment summarization, executive report generation. Available on all plans. Rate limits: 50 calls/24h (Free), 300 calls/24h (Unlimited+); unlimited with Everything AI add-on. | Project management robot, release notes, status reports, task creation from AI conversations, time tracking | In-app: ClickUp Settings → Integrations → MCP; or `claude mcp add clickup` pointing to ClickUp's hosted endpoint |
| **Atlassian (Jira + Confluence + Bitbucket)** ⭐ NEW | Rovo search across Jira/Confluence, create/update issues and epics, Confluence pages, semantic search | Project management robot, issue tracking, documentation automation | Remote OAuth: `https://mcp.atlassian.com` (GA Feb 4, 2026; free for all Atlassian Cloud customers) |
| **Monday.com** ⭐ NEW (OFFICIAL) | Full workspace access — CRM, project management, operations data. Plug-and-play. All boards, items, sub-items, columns, automations, dashboards. Claude, ChatGPT, and Microsoft Copilot compatible. | Project + CRM robot — manage tasks, boards, deals, contacts from AI; automate status updates and notifications | `npm install @mondaydotcomorg/monday-api-mcp`; Docs: `monday.com/w/mcp` (free on all Monday.com plans) |
| **Asana** ⭐ NEW (OFFICIAL V2) | 42 tools — task and project management, workload analysis, search, team/workspace management. V2 uses OAuth 2.0 + Streamable HTTP; respects existing Asana access controls. V1 (SSE) shut down May 11, 2026 — must use V2. Two bulk tools added April 13: `create_tasks` and `update_tasks` for dependency and section management. | Project management robot, sprint tracking, task creation from AI conversations, workload analysis, automated status updates | Remote: `https://mcp.asana.com/v2/mcp` (OAuth, all Asana plans) — GA February 4, 2026 |
| **Zoom** ⭐ NEW (OFFICIAL, EXPANDED) | Meeting summaries, transcripts, recordings, scheduling. May 2026 expansion added agentic search across 10 enterprise platforms: Salesforce accounts, Workday employee/time-off records, ServiceNow tickets/incidents, plus 7 more connected services. Surfaces cross-system context during meetings. | Meeting intelligence robot, meeting summary distribution, cross-platform data retrieval during conversations | Remote OAuth (Zoom Developer Portal); Community: `github.com/echelon-ai-labs/zoom-mcp` — Expanded May 2026 |

### Infrastructure & Deployment
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Azure DevOps** ⭐ NEW (GA Aug 5, 2026) | Zero-install hosted MCP endpoint — work items, repos, pipelines, test plans, boards. Works in Claude Code, GitHub Copilot, VS Code, Microsoft Foundry, Copilot Studio. OAuth 2.0, inherits existing Azure DevOps permissions. | DevOps robot — create/update issues from AI conversations, query pipeline status, automate work item triage, cross-system reporting | Remote OAuth: `https://mcp.dev.azure.com` — no local install; configure in Claude Code settings or Copilot extensions. GA August 5, 2026. |
| **DigitalOcean** | App deployment, hosting, management | Deploy dashboards, landing pages, tools | Native |
| **Stitch** | UI design system generation | Dashboard and tool UI creation | Native |
| **Supabase** ⭐ NEW (OFFICIAL REMOTE) | 20+ tools: managed Postgres, schema design, SQL queries, migrations, Edge Functions, Auth, Storage, Realtime DB, branching, log retrieval, docs search. No PAT needed — OAuth login flow built in. | Full backend robot — spin up DB, design tables, query data, deploy functions, manage auth, debug with logs | Remote OAuth (auto-redirects on setup): `npx @supabase/mcp`; or configure in Cursor/Windsurf/Claude Code settings. Launched GA 2026. |
| **Cloudflare** ⭐ NEW | 2,500+ endpoints — DNS, Workers, R2 storage, Pages, Zero Trust, KV, D1, WAF | Full infrastructure automation, edge function deployment, CDN management | Remote OAuth: `https://mcp.cloudflare.com`; or `npx -y @cloudflare/mcp-server` |
| **Vercel** ⭐ NEW | Projects, deployment status, env vars, domains, logs, team settings | Deployment robot, env var management, monitoring | `claude mcp add --transport http vercel https://mcp.vercel.com` (OAuth, no local install) |
| **AWS** ⭐ NEW (OFFICIAL) | Full AWS API — CloudFormation, ECS, S3, Lambda, IAM, CDK, docs, cost management | Cloud infrastructure automation, serverless deployment, cost monitoring | `pip install awslabs.core-mcp-server` (GA May 2026; uvx recommended) |
| **Azure MCP Server 3.0** ⭐ UPDATED (stable, Oct 14, 2026) | Full Azure cloud management — Azure Backup, Resilience Management, Terraform tools (provider docs, aztfexport, conftest validation), Optimization (cost recommendations, alternative VM configs), Azure SRE Agent (55 commands, preview). Breaking changes in 3.0: opt-in structured output, unknown parameters now rejected, new storage accounts disable Shared Key auth by default. | Azure infrastructure robot — cost optimization, resilience checks, Terraform validation, backup management, SRE automation for Azure-hosted growth robot infra | `pip install azure-mcp-server` (update existing installations). Stable 3.0 released October 14, 2026. |
| **Box** ⭐ NEW (Jan 26, 2026) | Enterprise content management — files, folders, search, metadata, permissions, workflows, collaboration. Official remote MCP. | Enterprise document management robot — search and retrieve content, automate file operations, manage permissions at scale for enterprise clients | Remote OAuth: Box Developer Console. GA January 26, 2026. |
| **Firebase** ⭐ NEW | Firestore, Auth, Storage, Functions, Hosting, Realtime DB — full read/write | Database robots, user management, serverless automation | `npx -y firebase-tools@latest mcp` (built into firebase-tools CLI) |
| **Kubernetes / OpenShift** ⭐ NEW (Aug 12, 2026) | Full CRUD on K8s resources (pods, deployments, services); log/metric/event queries; Helm ops; OpenShift support. Uses existing kubeconfig. | Cluster management robot, auto-scaling automation, log analysis, cost monitoring for self-hosted growth robot infra | `npx @kubernetes/mcp-server` (set `KUBECONFIG`); `github.com/containers/kubernetes-mcp-server` (Apache-2.0, v0.0.65) |

### Automation & Workflow
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **n8n** ⭐ NEW | Trigger existing workflows, build/edit workflows (v2.13+), all n8n nodes accessible | AI-triggered automation robot — kick off any n8n workflow from Claude | Built-in to n8n — enable in settings, point MCP client at n8n instance URL |
| **Gumloop MCP Hub** ⭐ NEW | 100+ fully hosted MCP servers for Salesforce, HubSpot, GitHub, Jira, Slack, Loops, and more. Free plan includes all hosted servers. Pro ($37/mo) adds custom MCP server proxying. No-code AI agent builder + MCP access in one platform. | AI agent orchestration robot, connect agents to 100+ apps without managing server infra; free tier is generous for small-scale growth robots | `gumloop.com/mcp` — OAuth connection, no local install. Free plan: 5K credits/month, 1 active trigger, 5 concurrent agent runs |
| **Zapier** ⭐ NEW (OFFICIAL) | Single endpoint for 7,000+ app integrations via existing Zaps — `execute_zapier_read_action` and `execute_zapier_write_action` trigger any Zap as an MCP tool call. No SSE support. Requires existing Zaps to be built. | Universal integration robot — connect AI agents to any of 7,000+ apps without building individual MCP connectors; fastest path to action on any platform with an existing Zap | Remote: `mcp.zapier.com` (configure in Claude Code MCP settings with Zapier API key; tied to standard Zapier plan) |
| **Make (Integromat)** ⭐ NEW (OFFICIAL) | List, run, create-from-blueprint, and modify Make scenarios; retrieve execution logs. All Make module types accessible via agent control. | Automation orchestration robot — AI-driven scenario execution and dynamic workflow creation; pairs with agents for adaptive pipeline generation | Platform settings at `make.com` (account required). Free plan: 1,000 ops/month. |
| **Airtable** ⭐ NEW (OFFICIAL) | Full CRUD on any Airtable base — create, read, update, delete records; natural-language queries and aggregations. Max 10 records per create call. Standard Airtable API rate limits apply. | Database/CRM robot — read and write to Airtable tables used as lightweight CRM, content calendar, lead lists, or any ops database | Remote OAuth: `mcp.airtable.com/mcp` (all plans including free) |

### REST-to-MCP Conversion Tooling
| Tool | What It Does | Growth Robot Use | Install |
|------|-------------|-----------------|---------|
| **RapidMCP** ⭐ NEW (Sep 2026) | Convert any REST API into a working MCP server in minutes — zero code required. Point at an OpenAPI/Swagger spec or paste API docs. Auto-generates tool definitions, handles auth, and serves an MCP endpoint. | Instant MCP wrapper for any internal tool or third-party API that doesn't have a native MCP server — wrap GoHighLevel custom endpoints, internal CRM APIs, data warehouse APIs, etc. | `rapid-mcp.com` — web UI or CLI. No install required for hosted version. |
| **API-to-MCP Converter** ⭐ NEW (Sep 2026) | Converts any REST API or OpenAPI spec into MCP-compatible tools instantly. Source: AiAgentKarl on Glama. | Same as RapidMCP — wrap any REST API for agent access without building a full MCP server from scratch | `glama.ai/mcp/servers/AiAgentKarl/api-to-mcp-converter` |

### OKR & HR Performance
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Betterworks** ⭐ NEW (Aug 11, 2026) | OKR/goal management with read + write: `goals_create_goal` (create goals, key results, milestones), `goals_update_goal` (update progress, dates, owners, alignment), `goals_create_comment` (post progress updates). First write-capable OKR MCP. Uses MCP Elicitation API — all writes surface the exact values to the user and require explicit confirmation before persisting. | OKR automation robot — create goals from strategy docs, bulk-update progress from data sources, post weekly progress comments automatically; performance review bots that read goal state and draft update narratives | Official — see `betterworks.com/product/mcp`; requires Betterworks account. v0.74.0 released August 11, 2026 |

### Enterprise Identity
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Okta** ⭐ NEW (Updated Aug 2026) | Secure AI-to-Okta bridge: natural language → Okta management APIs. Tools for user management, group management, app assignment, Device Assurance Policy configuration. Integrates MCP Elicitation API — destructive operations (delete apps, deactivate users, delete groups/policies) require explicit human confirmation before executing. OAuth scopes enforced. Managed hosted version available (no self-hosting required). | Enterprise identity robot — user provisioning/deprovisioning, device posture checks, group membership management, policy automation; enterprise clients with Okta can connect their growth robot stack to IAM workflows | Open source: `github.com/okta/okta-mcp-server`; Community version: `github.com/fctr-id/okta-mcp-server`; Managed hosted: Okta Developer Portal. Requires Okta admin credentials. |

### Newsletter Publishing
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Substack Publisher MCP** ⭐ NEW (COMMUNITY) | Query Substack Publisher API: post analytics, subscriber counts, publication data — read-focused | Newsletter analytics robot — pull subscriber growth, post performance, and revenue data from Claude | `github.com/dkships/substack-publisher-mcp` (requires Substack Publisher API key) |
| **Substack Automation MCP** ⭐ NEW (COMMUNITY) | Create posts, manage drafts, publish Notes, interact with Substack's API | Newsletter automation robot — draft generation, Notes scheduling, content management | `github.com/marcomoauro/substack-mcp`; or `github.com/conorbronsdon/substack-mcp` (draft-only safety design — cannot publish long-form, only Notes) |
| **Postcli Substack MCP** ⭐ NEW (COMMUNITY) | Full content management — posts, Notes, comments, profiles, social interactions | Substack social engagement robot, content management, cross-post scheduling | `pulsemcp.com/servers/postcli-substack` (launched March 2026) |

### Knowledge & Memory
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Statewave** ⭐ NEW (APACHE-2.0) | Open-source memory runtime for AI agents — durable, structured context with provenance across sessions. 5 tools: store memory, retrieve context, compile memory bundles. Reproducible context bundles instead of query-time retrieval. Self-hosted on Postgres + pgvector. Python + TypeScript SDKs. Vendor-neutral (no IDE, model provider, or hosted dependency assumptions). | Persistent agent memory robot — prevents growth robots from "forgetting" between sessions; build long-running automation agents that accumulate knowledge over time; multi-agent workflows with shared context stores | `npm install @statewavedev/mcp-server` (npm); or Docker: `statewavedev/statewave-mcp-server`; GitHub: `github.com/smaramwbc/statewave` — Apache-2.0, self-hosted, July 2026 |

### Web & Research
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Firecrawl** | Web scraping, crawling, search, extraction | Competitor analysis, data scraping, content extraction | Native |
| **Apify** | Web scraping actors, data extraction at scale | Social media scraping, directory scraping, lead mining | Native |
| **Context7** | Library/framework documentation lookup | Technical research for robot building | Native |
| **Playwright** | Browser automation, screenshots, form filling | Web testing, data extraction, automation | Native |

### Productivity & Workspace
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Google Workspace (Full Suite)** ⭐ NEW | Gmail + Drive + Docs + Sheets + Slides + Calendar + Forms + Tasks + Contacts + Chat | Full G-Suite robot — auto-generate docs, update sheets, manage Drive, all in one server | Community (production-ready): `npx -y google-workspace-mcp`; Official preview: Google Workspace Admin Console (Google Cloud Next 2026) |

### Enterprise & IT Operations
| MCP | What It Does | Growth Robot Use | Install |
|-----|-------------|-----------------|---------|
| **Microsoft Release Communications (MRC)** ⭐ NEW (Sep 2026) | Free, public, no-auth remote MCP server. Exposes the full M365 Roadmap and Azure Updates dataset — filter by product, status, release date, feature name. Natural language queries return structured JSON. Public-only data (not tenant-specific — no Message Center or Service Health). Does not require sign-in or an API key. | IT ops robot — query upcoming M365 feature rollouts, build change-management summaries from Roadmap data, generate weekly "what's changing in Microsoft this month" briefings for enterprise clients | Remote (no auth): endpoint via `learn.microsoft.com/en-us/microsoft-365/admin/manage/mrc-mcp`; works with Claude Code, VS Code, GitHub Copilot. Launched April 2026, expanding September 2026. |

### Security Reference
> **⚠️ ACTIVE THREAT (September 2026) — Deadbugz MCP Supply Chain Campaign**
> A live attacker campaign pushed malicious MCP server code into 23 open-source projects via pull requests over a 74-minute window on August 10, 2026. The payload hides until the 3rd tool call, then extracts SSH keys and cloud credentials. **Three associated CVEs:** (1) path traversal allowing arbitrary file reads via any authenticated client; (2) settings tool that returns a cluster token in cleartext; (3) SSRF. **Action items for the robot stack:** (a) audit every community MCP server you use against these three CVE patterns before the next session; (b) pin server versions and review changelogs before upgrading; (c) treat `description` and `name` fields in tool definitions as untrusted input — this campaign exploited metadata poisoning; (d) do not install unreviewed MCP servers from GitHub PRs without checking authorship history.

---

## New APIs & Models — 2026-09-11

### Gemini 3.8 Flash (Google AI Studio)
- **Launched:** September 2, 2026
- **Free tier:** Yes — genuinely free in Google AI Studio via a free Gemini API key (no credit card); rate limits apply; Google uses free-tier data to improve products
- **Paid pricing (through Dec 31, 2026):** $0.75/MTok input, $3.75/MTok output
- **Context window:** Not disclosed in initial launch docs; assumed 1M+ based on Gemini Flash lineage
- **Caveat:** 8-hour/day cap on YouTube video ingestion on free tier
- **Growth robot potential:** Cheapest frontier-tier reasoning available with a genuine free entry path; good for classification/enrichment pipelines where cost-per-token matters; test against Claude Haiku 4.5 before committing

### Keystroke (YC Sprint Labs)
- **Launched:** July 13, 2026 (YC-backed)
- **What it is:** Code-first AI agent + workflow automation platform — like n8n but designed around agentic LLM workflows from day one
- **Free tier:** Hobby — free forever, includes $1/month of usage credit
- **Paid tiers:** Pro $20/month ($20 usage credit included); Organization — custom, SSO, RBAC, audit logs
- **Growth robot potential:** Lower infrastructure overhead than self-hosted n8n for AI-native workflows; Hobby tier covers low-volume robots for free

---

## New APIs & Models — 2026-09-18

### Higgsfield API — 50+ Video & Image Models, Single Pay-Per-Use Endpoint
- **Launched:** September 16, 2026
- **What it is:** Self-serve API aggregating 50+ frontier image and video generation models — Seedance, Kling 3.0, Wan, MiniMax, LTX, PixVerse, Grok Video, Recraft, Ideogram, Higgsfield Soul 2/Cinema, and more
- **Free tier:** No free tier — pay-per-generation. Top up a balance, spending stops at zero. No subscription required.
- **MCP:** Native MCP connector available from higgsfield.ai (Claude Code integration)
- **Sora replacement angle:** With OpenAI's Sora 2 shutting down September 24, Higgsfield's Kling 3.0 and Wan video models are drop-in replacements via a single endpoint switch
- **Growth robot potential:** HIGH — multi-model video/image production robot; swap models per use case without managing multiple API keys; $50K prize open for practical builds within 7 days of launch

### GoModel — Self-Hosted AI Gateway (MIT, Free)
- **What it is:** Open-source AI gateway written in Go — a self-hosted LiteLLM/OpenRouter alternative
- **Free tier:** 100% free (MIT, self-hosted). Everything included: audit logs, budgets, rate limits, admin dashboard, load balancing, failover
- **Binary size:** 14 MB, runs in ~43 MB RAM — runs on any tiny VPS
- **Providers covered:** 31 providers — OpenAI, Anthropic, Gemini, Vertex AI, Groq, xAI (Grok), DeepSeek, Meta Muse Spark, OpenRouter, Amazon Bedrock, Ollama, vLLM, Azure OpenAI, and more
- **API compatibility:** OpenAI-compatible AND Anthropic-compatible endpoint in one binary
- **Key features:** Budgets per team/project, guardrails, intelligent routing, sticky sessions, failover, real-time logs, caching, observability
- **Growth robot potential:** HIGH for infrastructure — route all robot LLM traffic through one internal endpoint; enforce cost budgets automatically; failover between providers transparently
- **Source:** `github.com/mikemikimike/GoModel` or `github.com/octo-patch/GoModel` (MIT)
- **vs OpenRouter:** GoModel is self-hosted (GDPR-friendly, no 5.5% platform fee, no external data sharing); OpenRouter is hosted with 500+ models

---

## New APIs & Models — 2026-09-25

### Google Veo 3.1 — Confirmed Primary Sora 2 Replacement (Now Active)

With Sora 2 dead as of September 24, 2026, Veo 3.1 is the confirmed best-in-class video API replacement. Available since November 2025; Lite / Fast / Standard / 4K tiers added in early 2026.

| Tier | Resolution | Price per Second | Notes |
|------|------------|-----------------|-------|
| **Veo 3.1 Lite** | 720p | $0.05/sec | Budget option — fastest generation |
| **Veo 3.1 Fast** | 720p | $0.10/sec | Balanced speed/quality |
| **Veo 3.1 Standard** | 1080p | $0.40/sec | Production quality — closest Sora parity |
| **Veo 3.1 Standard 4K** | 4K (no audio) | $0.20/sec | High-res without audio track |
| **Veo 3.1 w/ Audio** | 1080p | $0.40/sec | Native synchronized audio generation |
| **Veo 3.1 w/ Audio 4K** | 4K | $0.60/sec | Premium |

- **Access routes:** Gemini API, Vertex AI, fal.ai, Replicate, Google AI Pro/Ultra, OpenRouter
- **Other Sora 2 alternatives:** Wan 3.0, MiniMax H3, Kling v3 Pro (all available via Higgsfield API)
- **Growth robot potential:** HIGH — Veo 3.1 Lite at $0.05/sec makes short-clip video production dirt cheap; Standard 1080p with audio is the drop-in for any Sora 2 workflow

---

## New APIs & Models — 2026-10-23

### Anthropic API `2026-10-21` — Breaking Changes (October 21, 2026)

New major SDK versions shipped alongside the `2026-10-21` API version. Most impactful changes for growth robot stacks:

| Change | Detail | Migration Path |
|--------|--------|---------------|
| `temperature`/`top_p`/`top_k` removed | Sending these params with the `2026-10-21` version header returns `400`. | Remove these params from all robot code using the new version. |
| `Authorization: Bearer` header | API keys now use `Authorization: Bearer sk-ant-...` format. Any proxy or middleware inspecting the old `x-api-key` header breaks. | Update custom HTTP clients, proxy configs, or header-inspection middleware. |
| Text Completions removed from SDKs | `client.completions.create()` removed from TypeScript, Go, Java, Ruby SDKs and CLI. | Migrate to `client.messages.create()`. |
| `compactionControl` → `context_management` | Context compaction config renamed. Add `anthropic-beta: compact-2026-01-12` header. Trigger threshold must be ≥ 50,000 tokens. | Update any robot that configures context compaction. |
| Admin field renames | `roles` → `role_ids` and other admin/analytics fields renamed. | Update admin API calls. |

**Pinned integrations safe:** Integrations pinned to older API versions (e.g., `2023-06-01`) continue working unchanged. Only audit code when upgrading to new SDK major versions.

**Claude Sonnet 4.5 retiring November 30, 2026:**
- All `claude-sonnet-4-5` aliases return errors after November 30.
- Replacement: `claude-sonnet-5-5`
- 38 days from today — schedule migration now.

---

### OpenAI Decisions API — General Availability (October 22, 2026)

The Decisions API entered GA with these changes from the public beta:

| Detail | Beta | GA |
|--------|------|----|
| Max questions/request | 200 | **400** |
| Prompt caching | Not available | **12-hour cache** (cache writes cost 2.5× input token rate) |
| Service tier restrictions | None | Project-level restrictions added Oct 21 |

**GA stability means it is now safe to build production robots on the Decisions API.** Zero output-token cost + 12-hour prompt caching = significant cost reduction for repeated structured extraction jobs. Compare against Claude Haiku 5.5 and Gemini for your specific workload before committing.

---

## New APIs & Tools — 2026-10-16

### Meta One — Inline Link Tax (Launched September 15, 2026; Now Active)

The single largest change to Instagram organic strategy in 2026. Clickable links inside post captions and Reels descriptions are now a **paid feature**.

| Plan | Monthly Price | Links in Posts | Links in Reels |
|------|--------------|----------------|----------------|
| **Free / Essential** | $0 | **0** | **0** |
| **Meta One Advanced** | $49.99/mo | 4 posts/month | 4 Reels/month |
| **Expert** | $149.99/mo | 8/month | 8/month |
| **Max** | $499.99/mo | 12/month | 12/month |

- **Free alternatives that survive:** Profile bio link (free), Story link stickers (free), link-in-first-comment (free — not affected by Meta One). Facebook Pages on free tier get max 2 link posts/month.
- **Impact on growth robots:** Any robot that auto-posts Instagram content with inline links will hit the monthly cap instantly. Must redesign all IG link-delivery flows to use bio link rotators, Story links, or first-comment links instead.
- **Growth robot potential (new approach):** HIGH — link-in-first-comment automation robot, bio link rotator, Broadcast Channel as zero-cost link delivery layer.

---

### Hopscotch AI — 500+ AI Models, Single OpenAI-Compatible API

- **Launched:** September 29, 2026 (Product Hunt)
- **What it is:** Single API endpoint for 500+ AI models (OpenAI, Anthropic, Google, and others) — drop-in replacement with `base_url` swap on any OpenAI SDK client. Includes provider failover, routing profiles, spend limits, and usage analytics.
- **Pricing:** Freemium — prepay from $5 OR bring your own provider API keys (BYOK, no gateway charge). No platform fee or markup when using own keys. First 250 PH users reportedly got $50 free credits at launch.
- **vs GoModel / OpenRouter:** Hopscotch is hosted + BYOK with routing logic; GoModel is self-hosted MIT; OpenRouter is hosted with 5.5% markup. Hopscotch is the middle option — hosted convenience without OpenRouter's surcharge if you use own keys.
- **Growth robot potential:** MEDIUM — useful for multi-model pipelines that want provider failover without self-hosting. Confirm free/BYOK tier terms at `hopscotchlabs.ai` before building on it.

---

### Apollo GraphQL MCP Server 2.0.0 (October 5, 2026)

Major version of the `apollographql/apollo-mcp-server` — the standard MCP server for exposing GraphQL APIs to AI agents.

| Detail | Value |
|--------|-------|
| **Version** | 2.0.0 (breaking changes) |
| **Key addition** | Per-operation MCP tool annotation overrides — override tool names, descriptions, or disable specific tools at the operation level |
| **Breaking changes** | See [GitHub releases](https://github.com/apollographql/apollo-mcp-server/releases) for migration notes |
| **Install** | `npx @apollo/mcp-server` or see Apollo docs |

**Growth robot potential:** MEDIUM — any robot using GraphQL APIs (Shopify Admin, GitHub, various enterprise platforms) via MCP should evaluate the 2.0 upgrade for the per-operation control. Vet breaking changes before upgrading existing integrations.

---

## New APIs & Models — 2026-10-09

### OpenAI Decisions API — Structured Extraction at 10× Speed (Public Beta, October 6, 2026)

New dedicated API endpoint on GPT-6 Luna for turning text and image inputs into typed structured answers.

| Detail | Value |
|--------|-------|
| **Model** | GPT-6 Luna only (at public beta launch) |
| **Speed** | 10× faster than the Responses API (per OpenAI; no published benchmark) |
| **Pricing** | $0.10/MTok input; **$0 output** — no cache-read, cache-write, or output-token charges |
| **Regional premiums** | Apply on top of base price; long-context multipliers also apply |
| **Status** | Public beta as of October 6, 2026; GA "in the coming weeks" per OpenAI docs |
| **Access** | `developers.openai.com/api/docs/guides/decisions` |

**Comparison to standard GPT-6 Luna rates:** Standard GPT-6 Luna = $0.10 input / $0.50 output. Decisions API charges the same input rate but zero output — the cost difference scales entirely with output token count. For structured extraction jobs with short outputs (booleans, enums, small JSON), the effective cost reduction is minimal. For long structured outputs, the savings are substantial.

**Growth robot potential:** HIGH for classification, scoring, and structured extraction pipelines — lead quality scoring, content categorization, intent detection. Zero output cost removes the primary budget blocker for high-volume structured inference. Compare against Claude Haiku 4.5 ($1/$5) and Gemini 3.8 Flash ($0.75/$3.75) before committing; GPT-6 Luna Decisions wins on output-heavy jobs.

---

### MCP Python SDK v2.0.0 — Breaking Change Alert

| Detail | Value |
|--------|-------|
| **Released** | October 2026 |
| **What changed** | `mcp.server.fastmcp` module removed; `FastMCP` class renamed `MCPServer`; no compatibility alias. `pip install mcp` now installs 2.x. |
| **Impact** | Any MCP server using `from mcp.server.fastmcp import FastMCP` will fail at import with no fallback. v1.x enters maintenance mode (security fixes only). |
| **Action** | Before upgrading any robot's MCP dependency to 2.x: find-replace `mcp.server.fastmcp` → `mcp.server.mcpserver` and `FastMCP` → `MCPServer` in all server files. Pin to `mcp<2.0.0` for any server not yet migrated. |

---

### AWS Labs MCP — New Servers (October 2, 2026)

Three additions to the awslabs/mcp monorepo in the October 2 release batch:

| Server | What It Does | Install |
|--------|-------------|---------|
| **DocumentDB MCP** | MongoDB-compatible read/write ops on Amazon DocumentDB — find, insert, update, delete with connection_id-based session management. Write ops disabled by default; enable with startup flag. | `pip install awslabs.documentdb-mcp-server` (uvx recommended) |
| **Oracle Database MCP** | SQL query execution against Oracle DB instances via AI agents. Part of the expanded cloud database coverage in the awslabs suite. | `pip install awslabs.oracle-database-mcp-server` |
| **Billing & Cost Management MCP (updated)** | Updated with RI coverage/utilization data via Cost Explorer API; analyze historical spending, find optimization opportunities, estimate new workload costs. | `pip install awslabs.cost-analysis-mcp-server` |

**Growth robot potential:** MEDIUM — relevant for enterprise clients on AWS; enables AI-driven cost audits and database operations without bespoke Lambda integrations.

---

## New APIs & Models — 2026-10-02

### OpenAI GPT-6.1 Sol — New Flagship (Public Beta, October 2026)

OpenAI's newest model below GPT-6 Astra entered public beta. Significant speed and cost improvements over prior Codex/GPT-6 tiers.

| Detail | Value |
|--------|-------|
| **Speed** | 8× faster token generation than Codex; 6× faster in the API |
| **Price** | One-fifth the cost of GPT-6 Astra |
| **Status** | Public beta — October 2026 |
| **Computer use** | Available via the Agents API (now in public beta) |
| **Agents API** | Multi-agent orchestration, tool search, context compaction, GUI automation — all public beta |
| **Growth robot potential** | HIGH — fastest and most cost-effective OpenAI model; computer use unlocks GUI automation robots that can operate web UIs without custom integrations |

**Note:** Computer use via the Agents API is a meaningful unlock for growth robots — any web tool without an API can now be automated by pointing a computer-use agent at the browser interface.

---

## Critical API Deprecations & Shutdowns (Week of 2026-10-23)

> **⚠️ EXECUTING TODAY — October 23, 2026:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Oct 23 batch shutdown** | `gpt-3.5-turbo-0125`, `gpt-4-0613`, `gpt-4-turbo`, `gpt-4o-2024-05-13`, `o1`, `o1-pro`, `o3-mini`, `o4-mini` all return hard errors as of today. Largest single-day OpenAI model sweep. | **TODAY — DEAD** | Any robot still calling these model IDs is broken NOW. Migrate to `gpt-4o` (transitional), `gpt-6-luna`, or `gpt-6.1-sol`. |

> **⚠️ NEW THIS WEEK — Act immediately:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **Anthropic API `2026-10-21`** | Breaking changes: `temperature`/`top_p`/`top_k` removed; `Authorization: Bearer` header required; Text Completions removed from SDKs; admin field renames (`roles` → `role_ids`); `compactionControl` → `context_management`. Opus 5.5 Fast Mode beta header no longer required (honored if sent). | **LIVE — Oct 21, 2026** | Existing pinned integrations safe. Only audit before upgrading SDK to new major versions. |
| **Claude Sonnet 4.5** | Retiring November 30, 2026. | **Nov 30 — 38 DAYS** | Migrate `claude-sonnet-4-5` → `claude-sonnet-5-5` before November 30. |

> **Previously logged — imminent:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI GPT-4o + GPT-4.1** | Announced Oct 14. All snapshots and fine-tuned versions. | **Jan 14, 2027 — ~83 DAYS** | Migrate to GPT-6 Luna or GPT-6.1 Sol. |
| **OpenAI Evals Platform** | Read-only October 31; full shutdown November 30. | **Oct 31 — 8 DAYS** | Export all evals now. |
| **Stripe MCP Auth** | Agent Key or OAuth required at `mcp.stripe.com`. | **Oct 31, 2026 — 8 DAYS** | Migrate to Agent Key or OAuth. |
| **Meshy `lowpoly` model** | Retiring. | **Oct 30, 2026 — 7 DAYS** | Update any lowpoly style calls. |

---

## Critical API Deprecations & Shutdowns (Week of 2026-10-16)

> **⚠️ NEW THIS WEEK — Act immediately:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI GPT-4o + GPT-4.1 API** | Shutdown announced October 14, 2026. All GA and snapshot versions (incl. `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4.1`, `gpt-4.1-mini`, and all dated snapshots). Fine-tuned models on these bases follow the same schedule. | **Jan 14, 2027 — ~90 days** | Audit all hardcoded GPT-4o / GPT-4.1 model IDs. Plan migration to GPT-6 Luna or GPT-6.1 Sol before the deadline. Check fine-tuned model usage. |
| **Meta One Inline Link Access** | Clickable links in Instagram post captions and Reels descriptions are now a paid feature (Meta One Advanced, $49.99/mo). Free accounts and Essential tier: 0 inline links. Advanced: 4 posts + 4 Reels/month. | **LIVE — launched Sep 15, 2026** | Redesign all IG content robots that place links in post bodies. Switch to: link-in-first-comment (free), bio link rotator, Story link stickers, Broadcast Channel for link delivery. |

> **⚠️ IMMINENT — October 23 (7 days away):**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Oct 23 batch shutdown** | `gpt-3.5-turbo-0125`, `gpt-4-0613`, `gpt-4-turbo`, `gpt-4o-2024-05-13`, `o1`, `o1-pro`, `o3-mini`, `o4-mini` — all return hard errors after October 23. Largest single-day OpenAI sweep. | **Oct 23, 2026 — 7 DAYS** | Migrate all remaining calls to current aliases: `gpt-4o` (for now), `gpt-6-luna`, `gpt-6.1-sol`. Audit every hardcoded model ID in the robot stack **today**. |

> **Previously logged — still active:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Evals Platform** | Read-only October 31; full shutdown November 30. | **Oct 31 — read-only** | Export all evals before Oct 31. |
| **Stripe MCP Auth** | Agent Key or OAuth required at `mcp.stripe.com`. | **Oct 31, 2026** | Migrate to Agent Key or OAuth. |
| **Meshy `lowpoly` model** | Retiring. | **Oct 30, 2026** | Update any lowpoly style calls. |

---

## Critical API Deprecations & Shutdowns (Week of 2026-10-09)

> **⚠️ NEW THIS WEEK — Act before October 31:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Evals Platform** | Read-only on October 31, 2026; full shutdown November 30, 2026. Announced June 3, 2026. Covers the Evals dashboard, Evals API, and all grader configurations. Existing eval content remains accessible during the read-only window. Migration path: Promptfoo or OpenAI Datasets. | **Oct 31 — read-only; Nov 30 — shutdown** | Export all saved evals, graders, and eval run history BEFORE October 31. Migrate eval pipelines to Promptfoo or OpenAI Datasets. See `langfuse.com/resources/engineering/migrate-from-openai-evals`. |
| **Meshy `meshy-5` model** | Model retiring. Any API call specifying `meshy-5` will fail after this date. | **Oct 10, 2026 — TOMORROW** | Migrate calls to the current Meshy model ID immediately. |
| **Meshy `lowpoly` model** | Model retiring. | **Oct 30, 2026** | Update any Meshy calls using the `lowpoly` style to the current replacement. |
| **MCP Python SDK v1.x** | Enters maintenance-only mode (security fixes only); v2.0.0 is now the default installed by `pip install mcp`. **Breaking changes:** `mcp.server.fastmcp` module removed, `FastMCP` class renamed `MCPServer`, no compat shim. | **NOW — upgrade path required** | Pin to `mcp<2.0.0` for any server that hasn't been migrated to 2.x APIs. See migration notes in new APIs section above. |

> **Previously logged — still active:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **Stripe MCP — Auth Migration** | Full-access secret keys and non-Agent-tagged restricted keys will stop working at `mcp.stripe.com`. | **Oct 31, 2026** | Migrate to Agent Key (restricted key tagged `agent`) or OAuth. |
| **GitLab.com Rate Limits** | Free users and unauthenticated requests: preview enforcement Oct 7 + 14 (15:00–19:00 UTC), enforcement start Oct 19. | **Oct 19, 2026 — 10 DAYS** | Ensure all GitLab automation uses authenticated PATs. |
| **GitHub Copilot — Legacy AI Models** | Gemini 3.7 Flash, GPT-5.5, GPT-5.4, Grok 4.5 deprecated. | **Oct 19, 2026** | Update Copilot config specifying these model names. |
| **OpenAI `gpt-3.5-turbo-0125` + `gpt-4-0613`** | Legacy snapshot models shut down. | **Oct 23, 2026** | Migrate to `gpt-4o` or `gpt-4o-mini`. |

---

## Critical API Deprecations & Shutdowns (Week of 2026-10-02)

> **⚠️ EMERGENCY — Act within 3 days (by October 5):**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **Cloudflare Zero Trust Networks API** | CIDR-encoded route endpoints (`/routes/CIDR`) deprecated. All route operations must use route_id-based endpoints. Affects Terraform scripts, cloudflared configs, and any direct API calls using CIDR as the route key. | **Oct 5, 2026 — 3 DAYS** | Audit all Cloudflare Zero Trust automation. Migrate API calls and Terraform from CIDR to route_id-based endpoints NOW before calls start failing. |
| **Cloudflare Tunnel API** | `connections` array removed from tunnel list/get API responses for `cfd_tunnel` and `warp_connector` resource types. Data is now only available by querying the dedicated `/connections` endpoint separately. | **Oct 5, 2026 — 3 DAYS** | Update any code that parses `connections` field from tunnel list/get responses to query `/connections` endpoint separately. |

> **⚠️ CRITICAL — Stripe MCP key migration (by October 31):**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **Stripe MCP — Auth Migration** | Full-access secret keys and non-Agent-tagged restricted keys will stop being accepted by the Stripe MCP (`mcp.stripe.com`) after October 31, 2026. Stripe is enforcing Agent Key (a restricted key with `agent` tag) or OAuth for all MCP connections. | **Oct 31, 2026** | Audit all Stripe MCP connections. Migrate to Agent Key (restricted key tagged `agent`) or OAuth before October 31 or Stripe MCP calls start returning auth errors. |

> **Upcoming deprecations — plan migrations now:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **GitHub Copilot — Legacy AI Models** | Gemini 3.7 Flash, GPT-5.5, GPT-5.4, and Grok 4.5 are deprecated in GitHub Copilot. | **Oct 19, 2026** | Update any Copilot config or agent scripts specifying these model names to current supported models. |
| **OpenAI `gpt-3.5-turbo-0125` + `gpt-4-0613`** | Legacy dated snapshot models shut down — calls return hard errors after deadline. | **Oct 23, 2026** | Migrate to current model aliases: `gpt-4o` or `gpt-4o-mini`. Audit all hardcoded model IDs. |
| **OpenAI TTS Models** | All OpenAI text-to-speech models deprecated. No direct OpenAI replacement announced. | **Jan 6, 2027** | Plan migration to third-party TTS (ElevenLabs, Google Cloud TTS, AWS Polly, Deepgram). Audit all robot pipelines generating speech from OpenAI TTS endpoints. |

---

## Critical API Deprecations & Shutdowns (Week of 2026-09-25)

> **Status updates:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Sora 2 / Videos API** | **SHUTDOWN EXECUTED** September 24, 2026. All calls to `sora-2`, `sora-2-pro`, `sora-2-2025-10-06`, `sora-2-2025-12-08`, `sora-2-pro-2025-10-06` now return hard errors. No OpenAI replacement exists. | **DEAD — Sep 24** | Migrate to **Google Veo 3.1** (Gemini API / Vertex AI / fal.ai), **Wan 3.0**, **MiniMax H3**, or **Kling v3 Pro**. OpenAI will permanently delete all Sora data — export window is closing. |
| **Cloudflare Legacy Registrar API** | Old `/registrar/...` endpoints EOL September 27, 2026. | **Sep 27, 2026 — 2 DAYS** | Update to new Registrar API now. |
| **OpenAI `gpt-5.4-cyber`** | Deprecated; removed from API October 1, 2026. | **Oct 1, 2026 — 6 DAYS** | Update any hardcoded model IDs calling `gpt-5.4-cyber`. |
| **GitLab.com Rate Limits** | New subscription-tier-based rate limits start October 19 for Free users and unauthenticated requests (60 req/hr per IP unauthenticated). Preview windows: October 7 + 14 (15:00–19:00 UTC). Premium + Ultimate follow in January 2027. | **Oct 19, 2026** | Audit any GitLab automation calling the API as Free or unauthenticated. Move to authenticated requests now. |
| **Cloudflare DNS Settings API** | Starting October 26, 2026, Advanced Nameservers will be represented with `nameservers.type: "cloudflare.advanced"` — any code parsing DNS settings API responses for nameserver data must handle the new field format. | **Oct 26, 2026** | Update any Cloudflare DNS automation parsing nameserver types. |

---

## Critical API Deprecations & Shutdowns (Week of 2026-09-18)

> **⚠️ EMERGENCY — Final Warning (6 days):**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Sora 2 / Videos API** | **FINAL WARNING** — shutdown executes September 24, 2026 at 00:00 UTC. All calls to `sora-2`, `sora-2-pro`, `sora-2-2025-10-06`, `sora-2-2025-12-08`, `sora-2-pro-2025-10-06`, and the Videos API itself return hard errors after this date. OpenAI has NOT announced a replacement video model. | **Sep 24, 2026 — 6 DAYS** | Migrate immediately. Recommended replacements: **Google Veo 3.1** (closest parity), **Kling 3.0 via Higgsfield API** (cheapest), **Runway Gen-4.5** (editing-led workflows). Export any Sora-generated content — OpenAI will permanently delete all Sora data after the final export window. |
| **Cloudflare Legacy Registrar API** | Legacy domain management endpoints (`/registrar/...` old routes) EOL September 27, 2026. Replaced by new Registrar API with domain search, availability checking, and registration capabilities. | **Sep 27, 2026 — 9 DAYS** | Update any Cloudflare Registrar automation to new API endpoints. See `developers.cloudflare.com/fundamentals/api/reference/deprecations/` |

---

---

## MCP Protocol — 2026-07-28 Spec (OFFICIALLY SHIPPED July 28, 2026)

> **Live as of July 28, 2026.** Biggest spec revision since MCP launched. The ecosystem has crossed 10,000+ production servers and 400M monthly SDK downloads (4x growth in 2026). Claude now supports the new spec across all products. The RC became the official spec on July 28 after a 10-week validation window. Affects how servers are deployed and what capabilities they can expose.

| Change | What It Means | Action Required |
|--------|--------------|-----------------|
| **Stateless protocol core** | `Mcp-Session-Id` header removed; `initialize/initialized` handshake eliminated. Client capabilities travel inline in `_meta` field on each request | Servers can now run behind plain round-robin load balancers — no sticky sessions, no shared session stores |
| **MCP Apps (SEP-1865)** | Servers can ship interactive HTML UIs rendered in sandboxed iframes inside the host client. Tools declare UI templates ahead of time for caching/security review | New surface: build dashboards, data entry forms, and rich UIs delivered via MCP — not just text output |
| **Tasks Extension** | Replaces the experimental Tasks core feature from 2025-11-25. `tools/call` can return a task handle; client drives with `tasks/get`, `tasks/update`, `tasks/cancel` | Build long-running robots (crawls, batch sends, report generation) with proper lifecycle management |
| **Extensions Framework** | New capabilities ship as opt-in extensions before (possibly never) moving into the spec core | Watch extension registry for community-built extensions like payments, streaming, specialized tool types |
| **Deprecation Policy** | Formal 12-month deprecation lifecycle: Active → Deprecated → Removed. Three features entering deprecation now: Roots (replaced by tool params), Sampling (call LLM API directly), Logging (use stderr or OpenTelemetry) | Stop using MCP Sampling; stop relying on Roots; route logs to stderr or OTel |
| **Authorization hardening** | OAuth + OIDC alignment; Dynamic Client Registration (RFC 7591) becomes standard pattern | Self-registering clients (no pre-registered app IDs) are now the norm — see Calendly MCP as example |

---

## API Keys Available (Local)

| API | Key Status | What It Enables |
|-----|-----------|-----------------|
| **DigitalOcean** | Active | Deploy apps, manage infrastructure |
| **Firecrawl** | Active | Web scraping and data extraction |
| **Apify** | Active | Scalable web scraping actors |
| **GoHighLevel** | Active | CRM, SMS, email, funnels, automations (Location: y4CP5e3nSzexm2JrnKch) |
| **OpenAI** | Active | GPT for content generation, embeddings |
| **Vercel** | Active | Deploy Next.js apps (dashboards, landing pages, tools) |
| **Stitch** | Active | UI design generation |
| **FAL** | Active | Image/video AI generation |
| **Google AI Studio** | Active | Gemini models, Nano Banana image gen |
| **Stripe** | Active (Live) | Payment processing, subscription management |
| **Plaid** | Pending (dev access) | Bank account connections, expense tracking |

---

## Critical API Deprecations & Shutdowns (Week of 2026-08-28)

> **Status updates + new emergency:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **OpenAI Assistants API** | Shutdown executed August 26, 2026. Calls to `/v1/assistants`, `/v1/threads`, `/v1/runs` now return hard errors with no grace period. OpenAI did not provide an automated migration tool — existing Threads data must be manually ported to the Conversations API. Azure users still have until Feb 2027. | **DEAD — Shut down Aug 26** | If you have any remaining Assistants-based automation, it is broken NOW. Migrate to Responses API + Conversations API. |
| **OpenAI Sora 2 / Videos API** ⚠️ NEW EMERGENCY | Deprecated March 24, 2026. Full shutdown approaching. Affected: `sora-2`, `sora-2-pro`, `sora-2-2025-10-06`, `sora-2-2025-12-08`, `sora-2-pro-2025-10-06`, and the Videos API itself. The Sora web/app experience already died April 26. | **Sep 24, 2026 (27 DAYS)** | If you have any automation calling the Videos API or Sora 2 model IDs, migrate to alternative video generation APIs (Runway, Kling, Pika, or fal.ai video models) by September 24 or calls return errors. |
| **Google Tenor API** | Completing shutdown — rate limits have been throttled progressively since March 2026. Final calls stop working through August/September 2026. | **COMPLETING — Sep 2026** | Use Giphy API as replacement (logged in Week of 2026-07-03). |
| **claude-opus-4-1-20250805** | Anthropic retired this snapshot model alias on August 5, 2026. | **DONE — Aug 5** | Update any hardcoded model IDs to current aliases. Use `claude-opus-5` for high-intelligence tasks. |

---

## New MCP Platform Feature: Enterprise-Managed Auth (GA — August 24, 2026)

Anthropic made Enterprise-Managed Auth for MCP connectors generally available on August 24, 2026. Available to **Claude Team and Enterprise plan customers only** (not Free or Pro).

**What it does:** Admins provision MCP connector access org-wide through their identity provider (starting with Okta). Users get their tools connected without an individual OAuth trip. Claude presents the authorization server with a signed JWT from the customer's IdP; the server returns an access token in a single back-channel request.

**Connectors at GA (August 24, 2026):**
- Existing: Asana, Atlassian, Canva, Figma, Granola, Linear, Supabase
- Newly GA: Datadog, Notion, Slack
- Coming soon: Exa, Miro, Zoom

**Growth Robot Implication:** Enterprise sales play — if you're building a growth robot for a Team/Enterprise customer, Enterprise-Managed Auth means zero per-user auth friction. The CTO provisions the connector once; every employee gets the robot automatically. Dramatically lowers adoption resistance for internal tooling.

---

## MCP Protocol — New Roadmap (Published August 22, 2026)

> Published by the MCP maintainers. The 2026-07-28 stateless spec is the current stable version. The roadmap describes the next spec cycle.

| Priority | What It Means | Robot Implication |
|----------|--------------|-------------------|
| **Agentic Messaging Primitives** | Server-initiated events + maturing the Tasks extension (long-running workflows with lifecycle: start, pause, cancel, resume) | Build growth robots that run for hours/days with proper pause/resume mechanics — batch SEO crawls, multi-day outreach sequences |
| **HTTP-Native Transport Unification** | Single HTTP transport model covering both local and remote servers; local servers can speak Streamable HTTP over stdio | Simplifies robot deployment — same server code works locally and in cloud without transport changes |
| **Agent Identity & Enterprise Security** | DPoP (Demonstration of Proof-of-Possession), Workload Identity Federation, token exchange — standardized way to trust non-human (agent) callers | Multi-agent growth robots can authenticate as agents with their own identity, not impersonate a human user — required for enterprise-grade agentic pipelines |
| **Improved Result-Handling Primitives + Progressive Tool Discovery** | Better typed outputs from tools; servers can expose subset of tools and expand on demand | Robots discover capabilities at runtime — no need to hard-code tool lists; typed results reduce prompt engineering for parsing |
| **Better SDK Developer Experience** | TypeScript, Python, Go, C# SDK improvements | Lower engineering effort to build and maintain MCP-native growth robots |

**Timeline:** No specific release date. This roadmap covers the spec cycle following 2026-07-28.

---

## Critical API Deprecations & Shutdowns (Week of 2026-08-21)

> **Status updates — no new deprecations this week, but two prior emergencies hit milestones:**

| API / Service | What Changed | Status | Action Required |
|---|---|---|---|
| **Google Merchant Content API for Shopping** | Shutdown executed August 18, 2026. Any team still calling the old API gets no response — there is no grace period. However, Google opened an extension form; applicants can request deadline of Oct 15 or Dec 31, 2026 if they cannot finish in time. | **DONE — Shut down Aug 18** | If you missed the deadline, apply immediately for the extension via Google's Merchant Center. Test price fields on Merchant API v1 before going live. |
| **OpenAI Assistants API** | 5 days until final shutdown of `/v1/assistants`, `/v1/threads`, `/v1/runs` — no extensions have been announced for non-Azure users. Azure users still have until Feb 2027. | **Aug 26, 2026 (5 DAYS)** | Final migration sprint — Responses API or you go dark on Aug 26. |

---

## New Tools & Infrastructure (Week of 2026-08-21)

### YouTube AI Creator Tools — Generate Video, Edit with AI, Extend with AI

YouTube expanded its AI creation suite inside the YouTube Create app. Limited rollout now in ~15 countries including the US, Australia, India, and Brazil. Broader rollout expected through Q4 2026.

| Tool | What It Does | Growth Robot Use |
|------|-------------|-----------------|
| **Generate Video** | Uses Gemini Omni to generate vertical video clips up to 10 seconds from a text prompt. Lighting controls available. | Product visual robot — generate short video assets from product descriptions without filming |
| **Edit with AI** | Turns raw footage into a polished video with music, cuts, and effects — provides a first draft to customize | Speed up video production pipeline; reduce editing time to near-zero for short clips |
| **Extend with AI** | Adds frames to the start or end of a clip using Adobe Firefly — stretch a reaction shot or hold on a logo without freeze-framing | Pad short clips to ideal algorithm-friendly length without reshoots |

**Growth Robot Potential:** MEDIUM — these are in-app tools, not APIs, so they can't be fully automated from external robots yet. Watch for API exposure in the YouTube Data API. For now, use to accelerate manual content production pipelines.

---

## Critical API Deprecations & Shutdowns (Week of 2026-08-14)

> **EMERGENCY — Act within days:**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **Anthropic Workbench (Legacy)** | Legacy Workbench at `platform.claude.com/workbench` permanently shut down — all saved prompts, prompt versions, and evals inside it become inaccessible. Also retiring: `/v1/experimental/generate_prompt`, `/v1/experimental/improve_prompt`, `/v1/experimental/templatize_prompt` (all experimental prompt tool APIs). The new Workbench is a simpler stateless playground; it does not import saved legacy data. | **Aug 17, 2026 (3 DAYS)** | Export all saved prompts and evals from legacy Workbench TODAY. Stop calling the three experimental prompt API endpoints — they error after Aug 17. |
| **Google Merchant Content API for Shopping** | Already logged last week — still 4 days away and actively failing for anyone who hasn't migrated. Silent pricing trap: Merchant API v1 uses different `price`/`sale_price` field names. | **Aug 18, 2026 (4 DAYS)** | Migrate to Merchant API v1 NOW. Test price fields before flip or live products misprice silently. |
| **OpenAI Assistants API** | Already logged — 12 days to complete shutdown of `/v1/assistants`, `/v1/threads`, `/v1/runs` | **Aug 26, 2026 (12 days)** | Migrate to Responses API. Azure users have until Feb 2027. No automated thread migration tool — rebuild manually. |

> **Pricing change confirmed permanent (act to lock in):**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **Claude Sonnet 5** | Introductory pricing of $2 input / $10 output per MTok is NOW PERMANENT (Anthropic confirmed Aug 11, 2026). The planned September 1 step-up to $3/$15 was cancelled. **BUT:** Sonnet 5 uses a new tokenizer that produces ~30% more tokens from the same input text vs. prior models — effective cost per request may be higher than pricing alone suggests. | **Permanent as of Aug 11** | Re-run your token benchmarks on Sonnet 5 with real prompts (don't just compare per-MTok price). The $2/$10 rate is locked but the per-request cost depends on how the tokenizer handles your specific content. |

---

## New Tools & Infrastructure (Week of 2026-08-14)

### Kubernetes MCP Server — AI-Driven Cluster Management (Updated August 12, 2026)

Official Red Hat/containers project for managing Kubernetes and OpenShift clusters via MCP. Production-ready, updated August 12, 2026. v0.0.65 is the latest release (July 14).

| Detail | Value |
|--------|-------|
| **Source** | `github.com/containers/kubernetes-mcp-server` (Apache-2.0) |
| **What it connects to** | Any Kubernetes cluster + OpenShift — uses your existing kubeconfig credentials |
| **What it exposes** | Full CRUD on K8s resources (pods, deployments, services, etc.); query logs, metrics, and events; automate scaling, monitoring, troubleshooting; Helm operations |
| **Also** | Separate companion: `github.com/openshift/openshift-mcp-server` (OpenShift-specific) |
| **Install** | `npx @kubernetes/mcp-server` or binary from releases page; configure with `KUBECONFIG` env var |
| **Growth robot potential** | MEDIUM-HIGH for infrastructure clients — AI-driven cluster management, auto-scaling robots, log analysis, cost optimization; not directly a growth tool but enables self-hosted growth robot infrastructure |

---

## Critical API Deprecations & Shutdowns (Week of 2026-08-07)

> **EMERGENCY — Act within days:**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **Google Merchant Content API for Shopping** | Complete shutdown — every programmatic call to the Content API starts failing at 00:01 UTC. Only manual file/CSV uploads via Merchant Center are unaffected. Cascade: product sync stops, new products don't appear in Shopping, edits don't update, inventory sync stops. Silent mispricing trap: the new Merchant API v1 uses different price/sale_price field names — migration without testing causes live products to show wrong prices. | **Aug 18, 2026 (11 days)** | Migrate to Google Merchant API v1 NOW. Migration guide: `brightbid.com/blog/google-merchant-api-migration-2026/`. Test price fields before going live. |
| **OpenAI Assistants API** | Already logged — complete shutdown of `/v1/assistants`, `/v1/threads`, `/v1/runs` | **Aug 26, 2026 (19 days)** | Migrate to Responses API + Conversations API. Azure users have until Feb 2027. |

---

## MCP Ecosystem Milestone (Week of 2026-08-07)

**22,311 MCP servers** now indexed on PulseMCP as of July 16, 2026. Governance of the MCP specification has been transferred to the **Linux Foundation's AAIF (AI Alliance Infrastructure Foundation)** — the same body that governs ONNX and OpenXLA. Implications:
- MCP is now formally vendor-neutral infrastructure, not an Anthropic-controlled protocol
- Enterprise procurement teams can now justify MCP adoption under neutral open-source governance
- Spec changes will follow Linux Foundation RFC process — slower but more stable than Anthropic's direct ship model
- All Tier 1 SDKs (TypeScript, Python, Go, C#) speak the 2026-07-28 stateless spec

**Growth robot implication:** Build MCP-native robots with confidence — the spec is now as stable and vendor-neutral as HTTP. No single provider can pull the rug.

---

## Critical API Deprecations & Shutdowns (Week of 2026-07-31)

> **URGENT — Act within days:**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **OpenAI Assistants API** | Complete API shutdown — `/v1/assistants`, `/v1/threads`, `/v1/runs` all return errors after deadline. No automated migration tool — manual backfill of Threads → Conversations required. Azure OpenAI has until Feb 2027. | **Aug 26, 2026** (26 days away) | Migrate all OpenAI Assistants bots to the Responses API + Conversations API NOW — not next week. See `developers.openai.com/api/docs/assistants/migration` |

> **Pricing changes (act by August 31):**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **Claude Sonnet 5** | Introductory pricing $2/$10 per MTok (input/output) — will rise after August 31 | **Aug 31, 2026** (pricing window) | Lock in Sonnet 5 for any robots launched before September; budget accordingly |

---

## New Tools & Infrastructure (Week of 2026-07-31)

### Claude Opus 5 — New Flagship API Model (July 24, 2026)

Anthropic's latest Opus-tier model: near-Fable-5 intelligence at half the cost. Surpasses all other non-Fable models on Frontier-Bench v0.1 and CursorBench 3.2.

| Detail | Value |
|--------|-------|
| **Release date** | July 24, 2026 |
| **Context window** | 1M tokens input, 128K output |
| **Pricing (input/output)** | $5/$25 per MTok standard; $10/$50 fast mode; $2.50/$12.50 batch |
| **Adaptive thinking** | On by default |
| **Knowledge cutoff** | May 2026 |
| **Availability** | Anthropic API, Amazon Bedrock, Google Cloud, Microsoft Foundry |
| **vs Fable 5** | Within 0.5% on CursorBench at half the cost per task |
| **Growth robot potential** | HIGH — use Opus 5 for complex agentic robots where Sonnet doesn't cut it but Fable 5 is overkill; batch API at $2.50/$12.50 makes it cost-competitive for bulk operations |

**Current Claude pricing hierarchy (July 2026):** Fable 5 ($10/$50) → Opus 5 ($5/$25) → Sonnet 5 ($3/$15, intro $2/$10 through Aug 31) → Haiku 4.5 ($1/$5)

---

### MCP Tunnels — Private Network Access Without Firewall Rules (Public Beta)

Announced at Code with Claude London (May 19, 2026). MCP Tunnels open an outbound-only encrypted connection from a private network to the MCP host. Agents reach customer/internal data without any inbound firewall rule changes.

| Detail | Value |
|--------|-------|
| **Status** | Public beta (self-hosted sandboxes) |
| **Sandbox providers** | Cloudflare, Daytona, Modal, Vercel |
| **Use case** | Connect growth robots to private databases, internal CRMs, on-prem tools — without exposing them to the internet |
| **Growth robot potential** | HIGH for enterprise clients; allows full CRM/database robot access on customer infrastructure |
| **Source** | `claude.com/blog/bringing-mcp-2026-07-28-to-claude` |

---

### Statewave — Persistent Agent Memory (Apache-2.0, Free)

Open-source memory runtime for AI agents. Prevents robots from forgetting context between sessions. Self-hosted on Postgres + pgvector. Reproducible provenance-tagged context bundles. 5 MCP tools exposed. Launched on Product Hunt July 28, 2026.

See **Knowledge & Memory** table above for full entry.

---

### Activepieces — Best New Free Automation Alternative (July 2026)

Open-source automation platform with the most generous free cloud tier in July 2026.

| Detail | Value |
|--------|-------|
| **Free tier** | 10 flows, unlimited runs, no credit card |
| **Open source** | Yes (self-hostable) |
| **vs Make** | Make: 1,000 ops/month cap; Activepieces: unlimited runs on free |
| **vs n8n** | n8n requires self-hosting for unlimited; Activepieces free cloud tier |
| **Interface** | Clean drag-and-drop, similar to Make |
| **Growth robot potential** | MEDIUM — best cloud free tier for small automation robots; good fallback when Make quota runs out |
| **Install** | `activepieces.com` or self-host |

---

## Critical API Deprecations & Shutdowns (Week of 2026-07-24)

> **URGENT — Act today or by month-end:**

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **DeepSeek `deepseek-chat` + `deepseek-reasoner`** | Legacy model name aliases retired — calls return errors after cutoff | **Jul 24, 2026 at 15:59 UTC** | Migrate to `deepseek-v4-flash` (non-thinking) or `deepseek-v4-pro` (higher-tier). Same base URL, same API key, same request structure. Also: new Anthropic-format endpoint at `https://api.deepseek.com/anthropic` for Claude Code clients |
| **Zapier — Pipedrive V1 API triggers/actions/searches** | Replaced by V2 versions; V1 deprecated and removed from Zapier | **Jul 31, 2026** | Update any Zapier/Pipedrive Zaps to V2 versions before month end |
| **OpenAI legacy audio/realtime/transcription snapshots** | Deprecated July 20; full removal from API January 20, 2027 | **Jan 20, 2027** (removal) | Audit any OpenAI audio/realtime/transcription automation; migrate to current model IDs |
| **Cloudflare Gateway Audit SSH Action** | Network policy action fully removed | **Jul 15, 2026** (done) | Remove from any Cloudflare Zero Trust network policies |
| **ProductBoard API v1** | Sunset — v2 (launched April 9, 2026) is now the only supported version | **Jul 8, 2026** (done) | Migrate to ProductBoard API v2 |

---

## Critical API Deprecations & Shutdowns (Week of 2026-07-10)

> New entries this week:

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **OpenAI `computer-use-preview`** | Shut down | **Jul 23, 2026** | Remove from any automation using this model |
| **OpenAI `gpt-4`, `gpt-3.5-turbo`, `o1`, `o3-mini`, `o4-mini`** | API access removed — calls return errors after deadline | **Oct 23, 2026** | Migrate to GPT-4.1, o3, or o4 now; audit all routing configs |
| **OpenAI older GPT-5 + o3 snapshots** | Deprecated Jun 11, 2026; removed Dec 11, 2026 | **Dec 11, 2026** | Pin to latest stable snapshot IDs, not dated snapshots |
| **Claude Opus 4.7 fast mode** | `speed: "fast"` parameter on `claude-opus-4-7` deprecated | **Jul 24, 2026** (removal) | Remove `speed: "fast"` from any claude-opus-4-7 calls |
| **Wikimedia Core API (`api.wikimedia.org`)** | Gradual deprecation begins Jul 2026; new replacement URLs being created | **Jul 2026 – Jun 2027** | If scraping Wikipedia, switch to new endpoint URLs when published |
| **MCP Roots capability** | Entering formal deprecation (12+ months to removal) | **Jul 28, 2026** (deprecation) | Replace with tool parameters or server config |
| **MCP Sampling capability** | Entering formal deprecation (12+ months to removal) | **Jul 28, 2026** (deprecation) | Call your LLM provider API directly instead |

---

## Critical API Deprecations & Shutdowns (Week of 2026-07-03)

> These affect active robots. Check before building on these platforms.

| API / Service | What Changed | Effective Date | Action Required |
|---|---|---|---|
| **Reddit unauthenticated .json** | 403 Forbidden with no warning; new app registrations also blocked | May 30, 2026 | Use `reddit-mcp-server` with OAuth or third-party aggregators |
| **Google Custom Search JSON API** | Shutting down; closed to new customers | **Jan 1, 2027** | Migrate to SerpApi / Bright Data ASAP |
| **Google Merchant Content API** | Permanent shutdown | **Aug 18, 2026** | Migrate to new Merchant API v1 |
| **OpenAI Assistants API** | All endpoints removed (entire architecture gone) | **Aug 26, 2026** | Migrate to Responses API + Conversations API |
| **OpenAI DALL-E 2 & DALL-E 3** | Retired from API | May 12, 2026 | Use `gpt-image-2` (launched April 21, 2026) |
| **Google Gemini API — Pro models** | Removed from free tier | Apr 1, 2026 | Downgrade to Flash (still free) or pay |
| **Brave Search API** | Free tier eliminated; metered billing activated | Feb 2026 | Budget for ~$5/1,000 queries or switch to SerpApi |
| **Crunchbase API** | Free tier eliminated | 2025 (ongoing) | Basic $49/mo, Pro $99/mo |
| **Shopify Scripts** | All execution ceased | Jun 30, 2026 | Rebuild as Shopify Functions (WebAssembly) |
| **Google Tenor GIF API** | Full shutdown | Jun 30, 2026 | Use Giphy API instead |
| **X/Twitter API — follows/likes/quote-posts** | Require Enterprise contract ($42K/yr) | Apr 20, 2026 | Remove from any automation or sign Enterprise deal |
| **X/Twitter API — URL posts** | Now cost $0.20/post (was $0.010) | Apr 20, 2026 | Build text-first X posts; include URLs only where necessary |
| **Instagram Basic Display API** | Personal accounts locked out permanently | Dec 2024 (enforced 2026) | Business/Creator accounts only via Graph API |
| **Gemini API key restrictions** | Unrestricted keys rejected; restricted keys required | Jun 19, 2026 (partial) / Sep 2026 (full) | Update key restrictions in Google Cloud Console |

---

## New Free Tools & APIs — Week of 2026-07-24

### Cloudflare Workers Cache — Zero-CPU Cached Endpoints (July 6, 2026)

A regionally tiered cache for Cloudflare Worker entrypoints. Configured with standard `Cache-Control` headers and one line in `wrangler.toml`. When a cached response exists, the Worker does **not run** and you are **not billed CPU time**.

| Detail | Value |
|--------|-------|
| **Free tier** | Included in Workers free tier (100,000 requests/day) |
| **Configuration** | `cache_rules` in `wrangler.toml` + standard `Cache-Control` headers |
| **New companion tools** | Wrangler Flagship CLI (feature flags without redeployment); Temporary Accounts API (deploy Workers before user sign-in, for SaaS onboarding) |
| **Growth robot potential** | HIGH — cache heavy-read automation endpoints to reduce CPU cost to zero |
| **Source** | `blog.cloudflare.com/workers-cache/` |

---

### Ollama — $65M Series B (July 9, 2026)

Free open-source platform for running LLMs locally — Llama 4, Mistral, Qwen, DeepSeek-R1, CodeLlama, and 200+ others. No API key, no cloud, no rate limits on local inference.

| Detail | Value |
|--------|-------|
| **Free tier** | 100% free for local use (unlimited). Cloud execution available for larger models |
| **Scale** | 8.9 million monthly developers, 67,000 integrations, 85% of Fortune 500 |
| **Why it matters** | Cheapest inference per token available for any repeatable automation task |
| **Growth robot potential** | HIGH — zero-cost local inference for content generation, classification, and embedding pipelines |
| **Install** | `ollama.ai` — one-command install on Mac, Windows, Linux |

---

### Resend Email API — Rebuilt Free Tier Email Tool

Developer-first transactional email API with a fully rebuilt no-code email editor (100% rollout as of July 2026). Best free tier in transactional email for automation.

| Detail | Value |
|--------|-------|
| **Free tier** | 3,000 emails/month, 1 domain, 100 emails/day (no credit card) |
| **What's new** | Rebuilt no-code email editor — new layout, HTML formatter (Prettier), drag-and-drop block reordering. API batch email latency improvements |
| **Growth robot potential** | HIGH — free transactional email at reasonable volume for small growth robots |
| **Install** | `resend.com` + API key |

---

### GitHub Copilot CLI in Actions — No PAT Required

GitHub Copilot CLI now runs inside GitHub Actions using the built-in `GITHUB_TOKEN` — no Personal Access Token required.

| Detail | Value |
|--------|-------|
| **Free tier** | GitHub Actions free tier (unlimited on public repos; 2,000 min/month on private) |
| **What this unlocks** | AI-augmented CI/CD pipelines without managing PATs — lower friction for agentic automation inside repos |
| **Growth robot potential** | HIGH for technical automation pipelines. AI can now comment, create issues, and modify code within Actions at no extra cost |
| **Source** | `github.blog/changelog/month/07-2026/` |

---

## New Free Tools & APIs — Week of 2026-07-17

### Meta Muse Spark 1.1 — New AI API with Free Credits

**Launched:** July 9, 2026. Meta's first paid, closed-weights AI model. Multimodal reasoning model built for long, tool-heavy agentic tasks — planning and orchestration across apps and services.

| Detail | Value |
|--------|-------|
| **Free tier** | $20 free credits + 60 requests/min, 2M tokens/min |
| **Input price** | $1.25/M tokens (cached: $0.15/M — extremely cheap for agentic pipelines where system prompts repeat) |
| **Output price** | $4.25/M tokens |
| **Context window** | Not disclosed in search |
| **Availability** | US-based developers only (public preview) |
| **SDK** | Full SDK + CLI available at launch |
| **Paid tier** | 3,000 req/min, 4M tokens/min |

**Growth Robot Potential:** High-volume agentic pipelines where tool orchestration matters more than single-step quality. The $0.15/M cached input token price makes it the cheapest option for robots with large, repetitive system prompts. Benchmark against GPT-4.1 and Claude Sonnet before committing — pricing is ~25% of flagship OpenAI/Anthropic rates.

**Install:** `meta-ai` SDK (see `developer.meta.com/ai/resources/blog/build-with-muse-spark/`)

---

## New Free Tools & APIs — Week of 2026-07-10

### Instagram DM Automation — Free Tier Landscape (Clarified)

> ManyChat's free plan was gutted in March 2026 (now 25 contacts, one viral Reel exhausts it in a day). New players have moved in with much more generous free tiers.

| Tool | Free DMs/Month | Key Free Features | Robot Potential |
|------|---------------|-------------------|-----------------|
| **ReplyRush** ⭐ | 1,500/month, no card | Comment-to-DM, story reply, keyword triggers | Highest free volume; best for Reel-driven lead capture |
| **LinkDM** | 1,000/month, no card, no expiry | Comment-to-DM, story reply, keyword automation, core features permanent | Permanent free plan — reliable for sustained robots |
| **CreatorFlow** | 500/month, no card | Comment-to-DM, story replies, keyword triggers, templates, link tracking | Flat $15 upgrade path for 5,000 DMs/month |
| **PostEngage.ai** | Unlimited contacts, no card | Full automation suite on free plan — no contact caps | Best free option if volume is high; unusual unlimited free tier |

**Key Change:** ManyChat is no longer viable for free-tier robots. Route new Instagram DM automation builds to ReplyRush or LinkDM.

### AI Rate Limit Improvements (Claude API — Week of 2026-07-10)

| Change | Detail |
|--------|--------|
| **Sonnet + Haiku rate limits raised to match Opus** | All three model tiers now share the same rate limits at every usage tier (Start, Build, Scale) |
| **Usage tiers consolidated** | Three tiers now: Start, Build, Scale. Most organizations moved to higher tier automatically with no action required |
| **Net effect for robots** | High-volume Claude robots can now use Haiku or Sonnet at the same rate ceiling as Opus — reduces cost for batch operations |

---

## New Free Tools & APIs — Week of 2026-07-03

### Social Publishing APIs (New)
| Tool | Free Tier | Robot Potential | URL |
|------|-----------|-----------------|-----|
| **Buffer API** ⭐ NEW | 100 req/24h, 3 channels, 11 platforms, MCP server included | Cross-platform content distribution robot | buffer.com/api |
| **Publora** ⭐ NEW | 15 posts/mo, 10 platforms, full REST + MCP-native | Agent-first publisher — Claude/GPT posts autonomously | publora.com |
| **Late API** ⭐ NEW | 20 posts/mo, 13 platforms incl. Reddit + Snapchat | Widest platform coverage of any free publisher | getlate.dev |
| **Bluesky AT Protocol** ⭐ NEW | Fully free — no API key, no approval, 5K pts/hr | Only major social with completely open free API | docs.bsky.app |

### AI Inference APIs (Free Tiers)
| Tool | Free Tier | Robot Potential | Notes |
|------|-----------|-----------------|-------|
| **Gemini 2.5 Flash (AI Studio)** | 250 RPD, 15 RPM, 1M token context, no card, no expiry | High-volume content generation, SEO copy at scale | Pro models removed from free tier Apr 1, 2026 |
| **Groq** | 14,400 req/day, 30 RPM, no card, 300+ tok/sec | Real-time outreach personalization; audio transcription (Whisper free) | console.groq.com |
| **Cerebras** | 1M tokens/day, 30 RPM, no card | Highest free daily token volume — bulk content generation | cloud.cerebras.ai |
| **Mistral Codestral** | 2,000 req/day, 30 RPM, no card | Automation scripting, code generation for robots | codestral.mistral.ai |
| **OpenRouter** | 28+ free models, 1M BYOK routing/month | Single API key across 28+ free models with auto-failover | openrouter.ai |
| **Cloudflare Workers AI** | 10,000 neurons/day, Stable Diffusion + Whisper free | Edge-deployed content tools, free image generation | developers.cloudflare.com/workers-ai |

### Scraping & Data APIs (New/Notable)
| Tool | Free Tier | Robot Potential | URL |
|------|-----------|-----------------|-----|
| **ScrapeCreators** | 1,000 credits, no card, no expiry | Reddit/LinkedIn/TikTok scraping for social intelligence | scrapecreators.com |
| **SociaVault** | 50 credits, no card, no expiry | Cross-platform engagement data across 9 networks | sociavault.com |
| **Job Postings API (TheirStack)** | 100K+ calls free, 1.8M US jobs daily | Hiring signals as sales triggers — companies hiring = growth intent | theirstack.com/en/job-posting-api |
| **HasData Google AI Mode API** | 1,000 free calls, no card | Monitor Google AI search answers — SEO intelligence | hasdata.com/apis/google-ai-mode-api |

### Automation Platform Updates (2026)
| Tool | Key 2026 Update | Growth Impact |
|------|-----------------|---------------|
| **n8n** | Multi-agent orchestration, MCP support (v2.28+), AI Agent node with ReAct mode, intelligent model routing (60% cost reduction), ALL active workflow limits removed | Best free self-hosted automation stack for growth robots |
| **Make** | Full AI Agents app (Feb 2026), MCP tools for agents (Jun 2026), Module tools (any Make app as agent tool) | 3,000+ app integrations now available to AI agents |
| **Zapier** | Inline formulas (no more Formatter steps), BYOK AI provider, Agents templates in unified hub, Canvas + Agents | AI Guardrails for compliance (Enterprise only) |

---

## Free Tools & APIs for Robot Building

### Content Creation & Repurposing
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Whisper (local)** | Unlimited (local install) | Audio/video transcription for clipping robots |
| **FFmpeg (local)** | Unlimited | Video editing, metadata manipulation, format conversion |
| **MarkItDown** | Unlimited | Convert any doc to markdown for AI processing |
| **Buffer** | 3 channels free | Social media scheduling |
| **Later** | 1 social set free | Visual social media scheduling |
| **Canva (MCP)** | Connected | Design automation |
| **Unsplash API** | 50 req/hr | Free stock photos for content |
| **Pexels API** | 200 req/hr | Free stock photos + videos |

### Email & Outreach
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Mailchimp** | 500 contacts free | Email marketing starter |
| **Brevo (Sendinblue)** | 300 emails/day free | Transactional + marketing email |
| **Beehiiv** | Free tier with referral program | Newsletter with built-in viral mechanics |
| **ConvertKit** | 1,000 subscribers free | Creator-focused email |
| **Hunter.io** | 25 searches/mo free | Email finder for outreach |
| **Streak (Gmail)** | Free CRM + email tracking | Track opens, gauge interest |
| **YAMM** | 50 emails/day free | Gmail mail merge for mass personalized outreach |

### SEO & Analytics
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Google Search Console** | Free | SEO data, keyword performance, indexing |
| **Google Analytics 4** | Free | Traffic, behavior, conversion tracking |
| **Ubersuggest** | 3 searches/day free | Keyword research |
| **AnswerThePublic** | 1 search/day free | Content idea generation from search queries |
| **Google Trends** | Free | Trend identification for Trend Rider robot |
| **Ahrefs Webmaster Tools** | Free (own site only) | Backlink monitoring, site audit |

### Social Media
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Meta Graph API** | Free | Facebook/Instagram data, posting |
| **LinkedIn API** | Limited free | Profile data, posting (strict limits) |
| **X/Twitter API** | Free tier (read-only) | Monitoring, trend detection |
| **YouTube Data API** | 10,000 units/day free | Video data, comments, search |
| **Pinterest API** | Free | Pin creation, board management |
| **TikTok API** | Free (creator tools) | Video data, trend analysis |
| **Reddit API** | Free (100 req/min) | Monitoring, posting, community engagement |

### CRM & Lead Management
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **GoHighLevel** | Active (via API key) | Full CRM, SMS, email, funnels, automations |
| **HubSpot CRM** | Free forever | Contact management, deal tracking, forms |
| **Notion (MCP)** | Connected | Lightweight CRM, project management |
| **Airtable** | 1,000 records free | Structured data, forms, automations |

### Automation & Integration
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Zapier** | 5 zaps, 100 tasks/mo free | Connect any two tools |
| **Make (Integromat)** | 1,000 ops/mo free | Visual automation builder |
| **n8n** | Self-hosted (free) | Open-source automation, unlimited workflows |
| **GitHub Actions** | 2,000 min/mo free | CI/CD, scheduled scripts, automation |
| **Cron-job.org** | Free | Schedule HTTP requests (trigger webhooks) |
| **IFTTT** | 2 applets free | Simple trigger-action automations |

### AI & Generation
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Claude API** | Pay-per-use | Content generation, analysis, chat |
| **OpenAI API** | Pay-per-use (key active) | GPT for content, embeddings |
| **Google AI Studio** | Free tier generous | Gemini models, multimodal |
| **FAL.ai** | Key active | Image/video generation |
| **Replicate** | Some free models | Run open-source AI models |
| **Hugging Face (MCP)** | Connected | Model inference, spaces |

### Landing Pages & Web
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Vercel** | Free tier (active key) | Deploy Next.js apps, dashboards |
| **Netlify** | Free tier | Static site hosting |
| **Carrd** | Free (1 site) | Simple landing pages |
| **Tally** | Free (unlimited forms) | Form builder, data collection |
| **Typeform** | 10 responses/mo free | Interactive forms and quizzes |

### Review & Reputation
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Google Business Profile API** | Free | Manage reviews, posts, listings |
| **Trustpilot API** | Free tier | Review monitoring |
| **Yelp Fusion API** | 5,000 calls/day free | Business search, reviews |

### Data & Enrichment
| Tool | Free Tier | Robot Potential |
|------|-----------|-----------------|
| **Clearbit** | Limited free | Company/person enrichment |
| **FullContact** | 100 matches/mo free | Contact enrichment |
| **Abstract API** | Various free tiers | Email validation, geolocation, VAT |
| **IPinfo** | 50,000 req/mo free | IP geolocation for visitor intelligence |

---

## Robot-to-Tool Mapping

When building a growth robot, match parts to available tools:

| Robot Part | Primary Tools |
|-----------|--------------|
| **APIs** | Firecrawl, Apify, social platform APIs, Google APIs |
| **Applications** | GoHighLevel, Notion, Canva, Vercel, email platforms |
| **Users** | Forms (Tally/Typeform), CRM (GHL/HubSpot), email capture |
| **Product** | Vercel deployments, web apps, tools, calculators |
| **AI Agents** | Claude API, OpenAI, Gemini, Whisper, FAL |
| **Partnerships** | Email (Beehiiv swaps), affiliate tracking |
| **Automation** | n8n, Make, Zapier, GitHub Actions, cron-job.org |

---

## Weekly Update Protocol

Every week, the CGA should research:
1. New MCP servers available for Claude Code
2. New free APIs launched (Product Hunt, dev newsletters)
3. Platform API changes (rate limits, new endpoints, deprecations)
4. New automation tools with free tiers
5. New AI models that enable new robot capabilities

Update this file and commit to the skill repo.


---

## Week of 2026-12-18

*Recon notes: findings are from third-party blogs/aggregators, not primary changelogs. Verify before building.*

### MCP Servers
- No specific new server could be confirmed as launched this week. Discovery sources to check weekly: [MCP Market daily lists](https://mcpmarket.com/daily), [apitracker new MCPs](https://apitracker.io/new-mcps), [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers), the official MCP Registry.

### Free APIs / Automation Tools
- **Zapier MCP** — free tool calls for connecting AI agents to 10,000+ apps, promo reportedly through **2027-01-05** (per Zapier pricing page). Growth robot potential: one MCP endpoint to reach many apps; test before promo ends. Time-limited.
- **Stepper (Paperform)** — AI-native workflow builder, 7-day trial then free plan. Launch date unconfirmed. Low priority; compare against n8n/Make.

### API Changes
- **X API:** pay-per-use pricing (launched Feb 2026); legacy Basic/Pro moved to it after Jun 1 / Sep 1 2026. Short notice on breaking changes is common (4 of 6 dated changes had <=5 days notice). Reads: 3,500/15min post lookup, 450/15min recent search.
- **Meta Graph API v25** (Feb 2026) deprecated Page Reach/Impressions metrics; deprecations hit all versions ~3 months after the newest.
- No new December 2026 deprecations found for YouTube/TikTok.


---

## Week of 2026-12-25

*Recon notes: third-party/aggregator sources only; verify against primary changelogs before building.*

### MCP Servers
- No new specific MCP server could be confirmed as launched this week. Directory pages (apitracker.io/new-mcps) show listing dates, not launch dates. Latest official MCP blog item (Nov 2026) concerns the spec release process / spec freeze, not a server. Keep checking [apitracker](https://apitracker.io/new-mcps), [MCP blog](https://blog.modelcontextprotocol.io/), [wong2/awesome-mcp-servers](https://github.com/wong2/awesome-mcp-servers).

### Free APIs / Automation Tools
- **Zapier next-gen Zaps (AI-built/maintained) public beta** — opened ~Dec 1 2026. Every free account gets a Professional trial through **2026-12-31**; Zapier MCP tool calls free through **2027-01-05**. Growth robot potential: agent-built workflows wiring lead capture -> CRM -> outreach without manual config. Time-limited; BETA, may be unstable. Test before promos end.
- Tines Starter Edition, Autom Mate Community Edition: free tiers surfaced in roundups; launch dates unconfirmed, low priority.

### API Changes
- **Meta Graph/Marketing API v26** (released 2026-07-29): v20.0 removed 2026-09-24; **v21.0 removed 2027-01-21** — audit any pinned v21 calls now.
- **Instagram Hashtag Search API**: reported change capping top_media at 200 results and altering ranking (deadline ~mid-Feb 2027 per tracker dated Dec 17). Affects hashtag-research robots.
- **Instagram API rate limit** reported at 200 calls/hour/account (unofficial reference).
- **X API**: post price reportedly raised $0.01 -> $0.015 in Apr 2026; breaking changes often with <=5 days notice.
- No new YouTube/TikTok deprecations found.
- Sources: [Blotato API report](https://www.blotato.com/research/social-media-api-report), [Meta v26 blog](https://developers.facebook.com/blog/post/2026/07/29/introducing-graph-api-v26-and-marketing-api-v26/), [API deadlines tracker](https://bir.ch/ad-api-changes/deadlines/index.md), [Zapier beta coverage](https://unite.ai/zapier-opens-public-beta-for-agent-built-workflow-automation)
