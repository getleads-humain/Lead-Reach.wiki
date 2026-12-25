# System Architecture

This document outlines the technical design, execution flow, and resilience engineering powering the **Lead-Reach** autonomous prospecting platform. The system separates user-facing presentation from backend execution and multi-channel data gathering to guarantee high throughput and fault tolerance. For a broader product overview, refer to the official [Lead-Reach Documentation](https://getleads-humain.github.io/Lead-Reach/ "LeadReach AI documentation").

---

## 1. High-Level Layered Design

The platform enforces strict boundaries across five operational tiers so that frontend views never communicate directly with external scraping utilities or web APIs:

[ Presentation Tier ]  ──► Browser dashboards, campaign views, and analytics
│
▼
[ Service Gateway ]    ──► REST endpoints handling CRUD, chat, and execution triggers
│
▼
[ Orchestration Core ] ──► Task queues, dependency graphs, and 8 specialist agents
│
▼
[ Channel Bridge ]     ──► Unified CLI/HTTP wrapper normalizing 17+ data sources
│
▼
[ External Web ]       ──► Search engines, social networks, code hosts, and feeds

* **Presentation Tier:** Built with Next.js App Router, React, and Tailwind CSS to render campaign controls, lead tables, and draft review queues [0.1.1421].
* **Service Gateway:** Exposes structured API routes for managing campaigns, updating lead records, and dispatching agent runs [0.1.1421].
* **Orchestration Core:** Coordinates task scheduling, state transitions, and structured LLM extraction across specialized workers [0.1.1421].
* **Channel Bridge:** Abstracts external data retrieval behind standardized return envelopes, handling timeouts and retries [0.1.1421].
* **External Web:** Encompasses more than 17 public networks, search indexes, and syndication feeds [0.1.1421].

---

## 2. Multi-Agent Orchestration & Execution Lifecycle

Rather than relying on a single monolithic prompt, the execution engine coordinates **8 specialized workers** through a directed workflow [0.1.1421]:

1. **Planning & Decomposition:** A master coordinator (*Atlas*) parses plain-text targeting goals into a dependency graph of sub-tasks [0.1.1421].
2. **Parallel Discovery:** A finder (*Scout*) queries multiple web channels simultaneously to extract raw company records and remove duplicates [0.1.1421].
3. **Profile Enrichment:** An augmentation worker (*Augment*) scrapes target domains and social profiles to populate firmographics and decision-maker contacts [0.1.1421].
4. **Market Synthesis:** A research specialist (*Analyst*) reads top search results in full to compile industry trends and background briefs [0.1.1421].
5. **Multi-Dimensional Scoring:** A qualification evaluator (*Judge*) grades prospects across five weighted metrics—fit, buying intent, reachability, strategic value, and data completeness—sorting them into Hot, Warm, or Cold tiers [0.1.1421].
6. **Message Drafting:** A copywriter (*Scribe*) uses gathered company hooks to write tailored outreach drafts awaiting human approval [0.1.1421].
7. **Lifecycle & Reporting:** Two operational workers (*Steward* and *Chronicler*) advance lead stages, schedule follow-ups, and compile campaign analytics [0.1.1421].

### Runtime Execution Sequence

When a user triggers a pipeline run via the API or chat interface, the runtime processes the workload in six phases [0.1.1421]:

1. **Job Creation:** A pending task entry is written to the local SQLite database via Prisma ORM [0.1.1421].
2. **Handler Routing:** The execution engine claims the job and routes it to single-agent, full-pipeline, or coordinator mode [0.1.1421].
3. **Concurrent Fetching:** The active worker invokes bridge functions in parallel across configured channels [0.1.1421].
4. **Structured Parsing:** Raw text and HTML are passed to the LLM SDK to extract validated JSON objects [0.1.1421].
5. **Atomic Persistence:** Extracted records update campaign counters and lead tables incrementally [0.1.1421].
6. **Telemetry Logging:** Completion percentages and channel outcomes are recorded for live UI tracking [0.1.1421].

---

## 3. Channel Bridge & Fallback Routing

The underlying **Agent-Reach** toolkit connects workers to 17+ sources without requiring brittle third-party OAuth setups for core networks [0.1.1421]. Every connector returns a uniform status envelope containing success flags, normalized payloads, and source metadata [0.1.1421].

### Zero-Config vs. Authenticated Channels

* **Instant Access (11+ Channels):** Web page reading via Jina Reader, semantic search via Exa, public LinkedIn and Twitter/X lookups, YouTube transcripts via `yt-dlp`, GitHub repositories via `gh`, RSS feeds, and major Asian platforms (Bilibili, Weibo, V2EX, Xueqiu) work out of the box [0.1.1421].
* **Optional Authenticated Channels (5 Channels):** Deeper access to Reddit, WeChat articles, XiaoHongShu, Douyin, and Xiaoyuzhou podcasts can be enabled by supplying session cookies or transcription keys [0.1.1421].

### Cascading Fallback Chains

To prevent rate limits or API changes from stalling discovery, connectors degrade gracefully through ordered backup providers [0.1.1421]:

* **Professional Profiles:** Primary MCP server (`mcporter`) $\rightarrow$ Semantic index search $\rightarrow$ Direct web reader parsing [0.1.1421].
* **Social Posts:** Dedicated CLI (`bird`) $\rightarrow$ Semantic search $\rightarrow$ Web search fallback [0.1.1421].
* **Community & Video:** Native JSON endpoints or `yt-dlp` $\rightarrow$ Direct markdown page extraction [0.1.1421].

---

## 4. Data Persistence & State Model

All operational state resides locally in **SQLite** managed through **Prisma ORM**, eliminating external database hosting dependencies [0.1.1421]:

* **Campaigns:** Stores target definitions, aggregate lead metrics, and active status [0.1.1421].
* **Leads:** Tracks over 35 attributes per prospect, spanning corporate identity, geography, key contacts, tech stack, five sub-scores, and lifecycle stage (*New* through *Closed* or *Nurture*) [0.1.1421].
* **Outreach:** Holds message subjects, bodies, delivery channels, and draft/sent states [0.1.1421].
* **Agent Tasks:** Maintains execution queues, JSON inputs/outputs, priority levels, and real-time progress [0.1.1421].

---

## 5. Fault Tolerance & Security Controls

The architecture incorporates defense-in-depth safeguards across network, model, and storage layers [0.1.1421]:

* **LLM Output Recovery:** If model responses contain malformed JSON, the parser strips markdown fences, scans for balanced brackets, retries with strict formatting prompts up to twice, and falls back to safe defaults rather than throwing unhandled exceptions [0.1.1421].
* **Pipeline Continuity:** If external searches return empty results, discovery and enrichment agents synthesize baseline estimates from model knowledge, while downstream scorers process unenriched leads directly so queues never deadlock [0.1.1421].
* **Human-in-the-Loop Safety:** Generated emails always save as drafts requiring manual