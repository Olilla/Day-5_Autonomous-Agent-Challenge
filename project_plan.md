# Autonomous Agent Project Plan
## Competitive Intelligence Q&A Agent for Product Marketing

---

## 1. Use Case

### Problem Statement
PMMs spend way too much time manually visiting competitor websites, reading pricing pages, feature lists, and blog posts just to stay on top of what's out there. It's slow, inconsistent, and impossible to scale when you're tracking multiple competitors across multiple markets.

This agent fixes that: it scrapes publicly available competitor web pages, indexes their content, and answers natural-language questions about competitor positioning, pricing, features, and messaging -- in seconds, with a link to the source.

### Target Users
- Product Marketing Managers
- Competitive Intelligence analysts
- Product Managers preparing for launches or win/loss reviews
- Sales enablement teams needing up-to-date battlecards

### Success Criteria
- The agent correctly answers PMM-relevant questions (e.g., "How does Competitor X position their enterprise tier?") using content scraped from real competitor URLs
- Answers include source attribution so everything is verifiable
- The agent handles a knowledge base of at least 5 competitor domains
- Response time under 10 seconds per query

### Current Manual Process
1. PMM identifies competitors to track
2. Manually visits each competitor's website (pricing, features, about, blog)
3. Takes notes or copies content into a shared doc or spreadsheet
4. Synthesizes findings and shares with team
5. Repeats the whole thing whenever something changes -- no automation, no memory

---

## 2. Technology Stack

### Selected Technologies

| Layer | Technology | Reason |
|---|---|---|
| Core LLM | OpenAI GPT-4o-mini | Cost-efficient, strong instruction-following, widely available |
| Web scraping | LangChain WebBaseLoader + BeautifulSoup | Native LangChain integration, handles public HTML pages, no auth needed |
| Text splitting | LangChain RecursiveCharacterTextSplitter | Preserves semantic coherence across chunks |
| Embeddings | OpenAI text-embedding-3-small | Low cost, high quality, integrates natively with LangChain |
| Vector database | Pinecone | Cloud-based, already available, production-ready |
| Web search | Tavily | Designed for AI agents, clean structured results, generous free tier |
| Agent framework | LangChain (tool-calling agent) | Well-documented, flexible, sufficient for single-retriever MVP |
| Orchestration | None for MVP (manual trigger) | Keeps complexity low; n8n scheduling added in Step 2 |
| PMM output layer | Claude.ai Project with PMA skills | Structures retrieved data into PMM-grade outputs (Step 2) |
| Interface | Jupyter Notebook | Lowest friction for MVP demo and iteration |

### Justification

**Why not LangGraph for MVP?**
LangGraph is the right choice when the agent needs to make branching decisions across multiple tools or data sources. For this MVP the flow is linear (query -> retrieve -> answer), so a standard LangChain tool-calling agent is sufficient and faster to build. LangGraph comes in for Step 2 when we add multi-source reasoning across CI, UX, and market research.

**Why not n8n for MVP?**
n8n shines for scheduled workflows and business system integrations. For a planning lab with no live deployment it adds unnecessary setup complexity. It is planned for Step 2 for automated re-scraping on a weekly schedule and for routing data to the Claude Project.

**Why Pinecone over ChromaDB?**
Pinecone is already available and production-ready. ChromaDB is a solid free alternative but there is no reason to downgrade when Pinecone is already in hand.

**Why Tavily for web search?**
Tavily is purpose-built for AI agents -- it returns clean, structured results that LLMs can process directly without noise. It has a generous free tier (1000 searches/month) and integrates natively with LangChain.

**Why a Claude.ai Project for PMM output?**
The Product Marketing Alliance skill pack and related PMM frameworks are designed to run inside Claude Projects. Rather than rebuilding those frameworks from scratch, the Step 2 architecture routes retrieved data to a Claude Project loaded with PMM skills, which then generates structured outputs like battlecards, positioning briefs, and executive summaries. This avoids Anthropic API costs while leveraging Claude Pro (already available).

### Alternatives Considered

- **ChromaDB** instead of Pinecone: also viable and free, but Pinecone is already available and production-ready -- no reason to downgrade
- **Playwright** instead of WebBaseLoader: better for JavaScript-heavy pages but overkill for most competitor marketing sites

---

## 3. MVP Scope

### MVP Features

- Accept a list of competitor URLs as input (hardcoded or from a simple config file)
- Scrape and index content from those URLs using LangChain WebBaseLoader
- Store embeddings in Pinecone
- Answer natural-language PMM questions via a tool-calling agent with RAG retrieval
- Web search via Tavily for market trends, benchmarks, and recent news not in the knowledge base
- Return answers with source URL attribution
- Support re-indexing when the URL list is updated

### Out of Scope (Step 2+)

| Feature | When |
|---|---|
| Automated re-scraping on a schedule (n8n) | Step 2 |
| Multi-source synthesis (CI + UX research + market data) | Step 2 |
| Claude Project integration for structured PMM outputs | Step 2 |
| HubSpot integration -- read deals and accounts to enrich CI data | Step 2 |
| Structured report/battlecard generation | Step 2 |
| Slack or email delivery of insights | Step 2 |
| Web UI (beyond Jupyter) | Step 2 |
| Multi-language support | Step 3 |
| CRM write integration | Step 3 |
| Authentication and multi-user support | Step 3 |

### Success Metrics

- Agent returns a relevant, source-attributed answer to at least 8 out of 10 test PMM questions
- Web search correctly supplements knowledge base gaps with market trends and benchmarks
- Setup time from scratch under 30 minutes
- Knowledge base can be updated by editing a URL list -- no code changes needed
- Demo-ready for a 5-minute interview walkthrough

---

## 4. Risk Assessment

| Risk | Probability | Impact | Mitigation Strategy |
|---|---|---|---|
| Competitor sites block scraping (bot detection, CAPTCHAs) | Medium | High | Use respectful scraping (delays, user-agent headers); fall back to manually saved HTML for blocked sites; Tavily web search as fallback for blocked content |
| LLM hallucination -- agent answers confidently from wrong chunks | Medium | High | Implement source attribution so answers are verifiable; add a "I don't know" fallback prompt instruction; test with known ground truth Q&A pairs |
| High OpenAI API costs from excessive token usage | Low | Medium | Use GPT-4o-mini (not GPT-4o); cache embeddings in Pinecone so re-indexing only triggers on URL list changes; set max_tokens limits |
| Scraped content is noisy (nav bars, footers, cookie banners) | High | Medium | Apply content cleaning during chunking; use WebBaseLoader's tag filtering to extract main content only |
| Tavily free tier limits hit during heavy testing | Low | Low | 1000 searches/month is sufficient for development; cache common queries |
| Claude Project context window limits in Step 2 | Medium | Medium | Structure n8n payloads to send only the most relevant retrieved data, not raw full documents |
| HubSpot data quality issues in Step 2 | Medium | Medium | Start with read-only access; validate data structure before building queries |
| MVP scope creep during build | Medium | Medium | Strictly follow the feature list above; defer all Step 2 features even if they seem easy to add |

---

## 5. Implementation Plan

### Phase 1 (Current): CI Agent MVP -- Done

**What was built:**
- Web scraping pipeline with LangChain WebBaseLoader + BeautifulSoup
- RAG pipeline with Pinecone and OpenAI embeddings
- Tool-calling agent with dual tools: RAG retrieval + Tavily web search
- Source attribution on all answers
- Tested with PMM-relevant queries on market trends and benchmarks

**Tech validated:**
- LangChain 1.2.17 tool-calling pattern
- Pinecone vector storage
- Tavily integration with LangChain
- OpenAI GPT-4o-mini as core LLM

---

### Phase 2 (This Week): Claude Project + PMM Skills Setup

**Tasks:**
- Create a Claude.ai Project as the PMM output brain
- Upload PMA skill pack (competitive-intelligence, messaging-positioning, customer-research, go-to-market, pricing-packaging, context)
- Upload alirezarezvani/claude-skills marketing skills
- Upload GTM-Strategist skills
- Define output templates: battlecard, positioning brief, executive summary, win/loss analysis
- Test Claude Project manually with sample CI data to validate output quality

**Milestone:** Claude Project produces structured PMM-grade outputs from raw CI data

---

### Phase 3 (Next Week): Multi-Source Research + Report Agent

**Tasks:**
- Expand data sources: G2, Trustpilot, industry reports, HubSpot deals (read-only)
- Build LangGraph multi-agent architecture with specialized sub-agents per source
- Build n8n workflow to orchestrate data retrieval and route to Claude Project
- Claude Project generates report based on retrieved data and PMM skills framework
- Output format determined by the data and PMM skills -- battlecard, positioning brief, or executive summary as appropriate
- Test end-to-end pipeline

**Milestone:** Full pipeline from data retrieval to structured PMM report, delivered automatically

---

### Estimated Timeline

| Phase | Status | Time |
|---|---|---|
| Phase 1: CI Agent MVP | Done | ~8 hours |
| Phase 2: Claude Project setup | This week | ~2 hours |
| Phase 3: Multi-source report agent | Next week | ~15 hours |

---

## 6. Resources Needed

### Team
- Solo developer (PMM with AI tools training)

### Tools and Services
- Python 3.13 + Jupyter (done)
- OpenAI API key (done)
- Pinecone API key (available)
- Tavily API key (done, free tier)
- Claude.ai Pro (available -- needed for Claude Project)
- n8n (Step 2 -- local install or n8n.io free tier)
- HubSpot free tier (Step 2)

### Budget
- OpenAI API: ~$1-2 total for development and testing
- All other tools: free or already available

---

## 7. Full Architecture Vision