# 🛡️ AEGIS: Multi-Agent Market Intelligence Swarm

AEGIS is a proactive, multi-agent Competitive Intelligence system. It orchestrates a swarm of LLM agents (powered by Gemini 3.1 Flash-Lite) to scrape market data, build causal Knowledge Graphs in Neo4j, and calculate deterministic Wargaming strategies ($C_{pivot}$ scores). 

It features an Autonomous Sentinel that can run in the background, continuously monitoring a product and emailing executive reports via the Model Context Protocol (MCP).

## 🏗️ Architecture
1. **The Sensor:** A FastAPI web scraper that extracts raw e-commerce/market signals.
2. **The Gateway:** A FastAPI router that handles async handoffs and semantic caching.
3. **The Brain (LangGraph):** A 4-agent swarm (Scout, Architect, Strategist, Commander) that reasons over the data.
4. **The Memory (Neo4j):** A Graph Database acting as the system's long-term causal memory.
5. **The Command Center:** A Streamlit dashboard for real-time tactical deployment.

## 🚀 How to Run Locally

### 1. Prerequisites
- Python 3.10+
- A running Neo4j AuraDB instance.
- Copy `.env.example` to `.env` and fill in your API keys (Google, Neo4j, Gmail).
- Install dependencies: `pip install -r requirements.txt`

### 2. Launch the Symphony (Run in separate terminals)

**Terminal 1: Start the Friend's Scraper**
```bash
cd Scrapper
uvicorn api:app --host 127.0.0.1 --port 8000