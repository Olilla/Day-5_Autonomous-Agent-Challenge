# Competitive Intelligence Q&A Agent
### Autonomous Agent Challenge Lab | Module 3

---

## Overview

An autonomous agent that scrapes publicly available competitor websites, indexes their content using RAG, searches the web for market trends and benchmarks, and answers natural-language product marketing questions with source attribution. Built as the foundation of a larger multi-source PMM intelligence platform.

---

## Repository Contents

| File | Description |
|---|---|
| `project_plan.md` | Full project plan: use case, technology stack, MVP scope, risk assessment, implementation phases, and full architecture vision |
| `lab_summary.md` | Reflection: what I would do differently and biggest open question |
| `ci_agent.ipynb` | Jupyter notebook with the working prototype |
| `README.md` | This file |

---

## What It Does

- Scrapes and indexes competitor websites via RAG (LangChain + Pinecone)
- Searches the web in real time for market trends and benchmarks (Tavily)
- Combines both tools to answer natural-language PMM questions
- Returns source attribution alongside every answer

---

## Technology Stack

| Layer | Technology |
|---|---|
| Core LLM | OpenAI GPT-4o-mini |
| Scraping | LangChain WebBaseLoader + BeautifulSoup |
| Embeddings | OpenAI text-embedding-3-small |
| Vector DB | Pinecone |
| Web search | Tavily |
| Agent framework | LangChain tool-calling agent |
| Interface | Jupyter Notebook |

---

## Setup

pip install langchain langchain-openai langchain-community langchain-tavily langchain-pinecone pinecone-client beautifulsoup4 requests python-dotenv tavily-python

Add your API keys to .env:

OPENAI_API_KEY=your-key-here
TAVILY_API_KEY=your-key-here
PINECONE_API_KEY=your-key-here

Then run ci_agent.ipynb cell by cell.

---

## MVP Scope

**Included:**
- Scrape and index competitor URLs
- RAG retrieval for competitor-specific questions
- Tavily web search for trends, benchmarks, and news
- Source attribution on all answers

**Step 2 (next week):**
- Claude.ai Project with PMA skill pack as PMM output layer
- Additional data sources: G2, Trustpilot, HubSpot deals (read-only)
- LangGraph multi-agent architecture
- n8n orchestration: schedules scraping, routes data to Claude Project
- Structured outputs: battlecards, positioning briefs, executive summaries

---

## Step 2 Architecture

Data Sources              Processing                Output
Competitor sites  -->     LangChain + RAG      -->
G2 / Trustpilot   -->     Tavily search        -->  Claude Project
Industry reports  -->     LangGraph agents     -->  (PMA Skills)   --> Battlecard
HubSpot deals     -->                          -->                 --> Positioning brief
                                |                                  --> Executive summary
                            n8n workflow
                       (scheduling + routing)

---

## Lab Context

Completed as part of an AI tools curriculum covering RAG, LangChain, LangGraph, and n8n. MVP prototype is complete and functional. Step 2 planned for the following week.