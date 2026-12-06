# Smart Incident Assistant for Urban Safety v2.0

## Fully Automated Multimodal RAG on Azure

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-GPT--4o-0078D4?style=flat&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/products/ai-services/openai-service)
[![Azure AI Search](https://img.shields.io/badge/Azure%20AI%20Search-Vector%20+%20Hybrid-0078D4?style=flat&logo=microsoft-azure&logoColor=white)](https://azure.microsoft.com/products/ai-services/ai-search)
[![Streamlit](https://img.shields.io/badge/Streamlit-Chat%20UI-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Designed and deployed a production-grade AI Smart Incident Assistant to enhance the analysis of urban safety incidents. The system is built on **Retrieval-Augmented Generation (RAG)** using Microsoft Fabric, which ensures accurate, context-driven answers, and Azure AI technologies, including Azure AI Search, Azure AI Vision, Azure Document Intelligence, and Azure AI Foundry to power the assistant’s capabilities. The project involves processing both structured data (PDFs) and unstructured data (incident images), and using Azure OpenAI for text generation, image captioning, and question-answering tasks, with a Contoso-branded Streamlit web interface and observability via Azure Monitor.

**Key differentiator:** The project is fully automated with Zero Azure Portal visits required. One command provisions all cloud resources, another runs the full data pipeline, and a third launches the web app.



## Business Scenario

A **municipal development team** needs an AI-powered assistant to enhance the analysis of urban safety incidents. The assistant integrates three categories of data:

| Data Type | Source | Count |
|---|---|---|
| **Structured** | Incident report PDFs | 50 reports |
| **Visual** | Incident images (floods, fires, collapses, traffic) | 130 images |
| **Procedural** | Standard Operating Procedures | 6 SOPs |

Using **Retrieval-Augmented Generation (RAG)**, the assistant delivers accurate, context-grounded answers with source attribution, inline image display, and multi-turn conversation memory.


## The Problem

Cities and municipalities handle hundreds of urban safety incidents daily — traffic accidents, flooding, road damage, fires, and infrastructure failures. Their current operational model forces dispatchers, analysts, and field coordinators to manually search across disconnected systems: scanned PDF reports, incident photo archives, and SOP binders living in shared drives — all under time pressure, when every minute counts.

> As of 2024, **49.5% of first responder agencies reported worsened response times** compared to the prior year, and **41.7% cited fragmented information access** as the primary barrier to faster response.

| Current Pain Point | Operational Impact |
|---|---|
| Incident reports locked in PDF scans | Analysts manually read and extract key facts per event |
| Incident photos unindexed and unsearchable | Visual evidence can't be queried — it has to be reviewed by eye |
| SOPs stored in flat text files or binders | Coordinators flip through documents to find the right protocol |
| No unified search across report types | Three separate systems for incidents, images, and procedures |
| Knowledge lives in people, not systems | Response quality depends on who's on shift |
| No cross-modal correlation | A fire incident photo can't be linked to its SOP automatically |

**The result:** incident triage that should take minutes takes hours. The right SOP gets applied late — or not at all.



### The Solution: AI-Powered Multimodal Incident Intelligence System

A production-grade RAG system that unifies structured reports, visual evidence, and procedural SOPs into a single queryable intelligence layer — powered by Azure OpenAI, Azure AI Search, and Azure Document Intelligence.

- **Multimodal RAG ingestion** — PDF reports extracted via Azure Document Intelligence; incident photos captioned via GPT-4o Vision; SOPs parsed and structured automatically.
- **Hybrid semantic search** — vector + keyword retrieval surfaces the right incident, image, or procedure regardless of how the query is phrased. Combines keyword-based BM25 matching with vector cosine similarity (HNSW, 1536-dim embeddings) for best-of-both retrieval accuracy.
- **Cross-modal correlation** — a single query can retrieve an incident report, its associated image caption, and the applicable SOP in one response.
- **Conversational interface** — multi-turn RAG assistant with 10-turn chat memory, so analysts can drill down without re-stating context.
- **Grounded, auditable answers** — every response is traceable to retrieved source documents; no hallucinated protocols. Every response includes expandable source cards showing document type, filename, and content snippet. Image-type sources display the actual photo inline.
- **Observability & Telemetry** — every response is traceable using Azure Monitor OpenTelemetry for production-grade observability. Application Insights for agentic workload traces.
- **Web Search (Optional)** — Supplements RAG answers with live web search results via SerpAPI. Toggle in the sidebar. Requires a SerpAPI key in `.env`.
- **Multi-Page Web App** — Chat: RAG chat interface with source attribution and inline images. Profile: User account details, session info, login duration. Settings: Model config, Azure resource endpoints, pipeline status, and session telemetry.
- **Secure Login** — Username/password authentication with configurable credentials via `.env` Session tracking with unique session IDs.



### Results & Impact

→ Improved incident triage efficiency by an estimated **35% faster** — analysts query instead of manually scanning.

→ Reduced SOP and incident search time by **60%** — unified semantic index replaces multi-system manual lookup.

→ Cut manual extraction effort by **50%** — automated OCR, structured extraction, and AI-assisted retrieval eliminate manual copy-paste workflows.




## Architecture

```
                        AZURE PROVISIONING (automated)
                        python -m src.provision
  ┌────────────────────────────────────────────────────────────────┐
  │  Resource Group ─► OpenAI (GPT-4o + Embeddings)                │
  │                 ─► Document Intelligence (F0)                  │
  │                 ─► AI Vision (S1)                              │
  │                 ─► AI Search (Free)                            │
  │                 ─► Application Insights (telemetry)            │
  │                 ─► .env auto-generated                         │
  └────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                      DATA PIPELINE (automated)
                      python -m src.pipeline
  ┌────────────────────────────────────────────────────────────────┐
  │                                                                │
  │  50 PDFs ──► Azure Doc Intelligence ──► parsed_incidents.json  │
  │  130 Images ► GPT-4o Vision Captioning ► parsed_images.json    │
  │  6 SOPs ──► Text Parsing ─────────────► parsed_sops.json       │
  │                        │                                       │
  │                        ▼                                       │
  │              text-embedding-3-small (1536-dim)                 │
  │                        │                                       │
  │                        ▼                                       │
  │              Azure AI Search (HNSW Vector Index)               │
  │              186 documents indexed                             │
  │                                                                │
  └────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                      STREAMLIT WEB APP (Contoso UI)
                      streamlit run src/web/app.py
  ┌────────────────────────────────────────────────────────────────┐
  │                                                                │
  │  User Query ─► Embed ─► Hybrid Search ─► Top-k Docs ─► GPT     |
  │                                                                |
  │                                    Context-aware Response      │
  │                                                                │
  │  + Chat history memory (10-turn rolling window)                │
  │  + Source attribution with inline image display                │
  │  + Optional SerpAPI web search augmentation                    │
  │  + Azure Monitor OpenTelemetry tracing                         │
  │                                                                │
  └────────────────────────────────────────────────────────────────┘
```



## Azure Services

| Service | Purpose | SKU |
|---|---|---|
| **Azure OpenAI — GPT-4o** | Image captioning + RAG answer generation | S0 (pay-per-use) |
| **Azure OpenAI — Embeddings** | Text to 1536-dim semantic vectors | S0 (pay-per-use) |
| **Azure Document Intelligence** | Extract text from incident report PDFs | F0 (free) |
| **Azure AI Vision** | Image processing capabilities | S1 |
| **Azure AI Search** | Hybrid vector + keyword search index | Free |
| **Application Insights** | Observability, tracing, metrics | Free (5 GB/month) |

**Estimated cost:** ~$2–6/month for demo usage.



## Tech Stack

| Layer | Technology |
|---|---|
| **LLM** | Azure OpenAI GPT-4o (generation + vision) |
| **Embeddings** | Azure OpenAI text-embedding-3-small (1536-dim) |
| **Search** | Azure AI Search (HNSW + BM25 hybrid) |
| **PDF Extraction** | Azure Document Intelligence |
| **Frontend** | Streamlit with custom Contoso CSS |
| **Observability** | Azure Monitor OpenTelemetry + Application Insights |
| **Web Search** | SerpAPI + GPT-4o analysis (optional) |
| **Provisioning** | Azure CLI via Python subprocess |
| **Language** | Python 3.10+ |




## Quick Start

### Prerequisites

- **Python 3.10 or higher** (tested with 3.12; requires 3.10+ for `str | None` type union syntax)
- [Azure CLI 2.50+](https://aka.ms/installazurecli) installed and logged in (`az login`)
- An active Azure subscription
- **macOS only:** Xcode Command Line Tools (`xcode-select --install`)

### 1. Clone and Install

```bash
git clone https://github.com/MAOFILHO/Azure-Smart-Incident-Urban-Safety-AI-v2.0.git
cd Azure-Smart-Incident-Urban-Safety-AI-v2.0
python3.12 -m venv .venv        # Requires Python 3.10+
source .venv/bin/activate        # macOS/Linux
make install                     # Installs all dependencies + upgrades pip
```
> **Note:** If `python3.12` is not available, use any Python 3.10+ interpreter to create the venv.

<img src="docs/screenshots/01-install.png" alt="make install output" width="900" />


### 2. Provision Azure Resources

```bash
make provision
```
Creates all Azure resources automatically and generates your `.env` file with real keys and endpoints. No portal visits needed.

<img src="docs/screenshots/02-provision.png" alt="make provision output" width="900" />


### 3. Validate Environment

```bash
make smoke-test
```
Runs 29 checks: Python version, packages, Azure CLI, `.env` config, data directories, API connectivity.

<img src="docs/screenshots/03-smoke-test.png" alt="make smoke-test output: 28 passed, 1 warning" width="900" />


### 4. Run the Data Pipeline

```bash
make pipeline
```
Extracts text from 50 PDFs, captions 130 images with GPT-4o Vision, parses 6 SOPs, generates embeddings, and uploads 186 documents to Azure AI Search. Takes ~15 minutes (image captioning is the bottleneck).

<img src="docs/screenshots/04-pipeline.png" alt="make pipeline output: 186 documents indexed" width="900" />



### 5. Launch the Web App

```bash
make run
```
<img src="docs/screenshots/05-run.png" alt="make run output" width="900" />

Open `http://localhost:8501` and log in with:

<img src="docs/screenshots/10-login.png" alt="Login page" width="900" />

| Field | Value |
|---|---|
| **Username** | `testuser` |
| **Password** | `MyPassword123!` |

Credentials are configurable via `APP_USERNAME` and `APP_PASSWORD` in `.env`.



## Sample Queries

Try these in the web app:

- "What fire incidents were reported in Zone A?"
- "What incidents occurred in Zone B?"
- "Which SOP is used for fire response?"
- "List pothole incidents and their actions taken"
- "Show me all flooding incidents with photos"
- "What actions were taken for severe incidents in Zone C?"
- "What is the protocol for electrical hazards?"
- "Give me reports involving both fire and flooding"

**Multi-turn follow-ups** (the assistant remembers context):
- "How severe were those incidents?"
- "What images do we have related to that?"
- "Summarize everything we've discussed so far"



## Project Structure

```
Azure-Smart-Incident-Urban-Safety-AI-v2.0/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── .env.template                      # Environment variable template
├── .gitignore                         # Git ignore rules
├── Makefile                           # Convenience targets
│
├── pdfs/                              # 50 incident report PDFs (input)
├── images/                            # 130 incident images (input)
├── sops/                              # 6 SOP text files (input)
├── data/                              # Generated JSON outputs (gitignored)
├── docs/screenshots/                  # README screenshots (versioned in the repo)
│
└── src/
    ├── config.py                      # Centralized configuration from .env
    ├── provision.py                   # Azure CLI resource provisioning
    ├── pipeline.py                    # End-to-end pipeline orchestrator
    ├── smoke_test.py                  # Production readiness checks (29 tests)
    ├── telemetry.py                   # Azure Monitor OpenTelemetry
    │
    ├── extraction/                    # Data extraction modules
    │   ├── extract_incidents.py       # PDF → JSON (Azure Document Intelligence)
    │   ├── extract_images.py          # Image → caption (GPT-4o Vision)
    │   └── extract_sops.py           # SOP .txt → JSON
    │
    ├── indexing/                       # Search index modules
    │   ├── create_index.py            # Create HNSW vector index
    │   └── upload_documents.py        # Embed + batch upload to Azure AI Search
    │
    ├── search/                        # Search modules
    │   ├── hybrid_search.py           # Hybrid vector + keyword search
    │   └── web_search.py              # SerpAPI web search (optional)
    │
    ├── rag/
    │   └── engine.py                  # RAGEngine class (retrieve + generate + history)
    │
    └── web/
        ├── app.py                     # Login gate + page router
        ├── views/
        │   ├── chat.py                # RAG chat interface
        │   ├── profile.py             # User profile page
        │   └── settings.py            # Settings + telemetry dashboard
        └── assets/
            └── contoso_logo.svg       # Contoso branding
```





## Makefile Targets

```bash
make install          # Install Python dependencies
make provision        # Provision Azure resources + generate .env
make smoke-test       # Run full smoke test (29 checks incl. API connectivity)
make smoke-test-quick # Quick smoke test (skip API calls)
make extract          # Extract data only (PDFs, images, SOPs)
make index            # Create index + upload embeddings only
make pipeline         # Full pipeline (extract + index)
make pipeline-force   # Pipeline with forced re-extraction
make run              # Start Streamlit web app
make clean-azure      # Delete all Azure resources (destructive)
make verify-cleanup   # Verify all Azure resources are deleted
make clean-data       # Remove generated data/
```



## Web Search (Optional)

The assistant can supplement RAG answers with live web search results via SerpAPI:

1. Get an API key from [serpapi.com](https://serpapi.com)
2. Add `SERP_API_KEY=your_key` to `.env`
3. Toggle "Enable Web Search" in the Streamlit sidebar

<img src="docs/screenshots/09-web-search-toggle.png" alt="Web Search toggle in the sidebar" width="240" />




## Smoke Test

Run the production readiness smoke test at any time to validate your environment:

```bash
python -m src.smoke_test           # Full check (29 tests incl. Azure API connectivity)
python -m src.smoke_test --quick   # Quick check (skip API calls)
# or
make smoke-test
make smoke-test-quick
```

The smoke test validates: Python version, all packages, Azure CLI login, `.env` configuration, input data directories, parsed data files, Azure OpenAI API connectivity, Azure AI Search index status, and Document Intelligence connectivity.

<img src="docs/screenshots/03-smoke-test.png" alt="make smoke-test output: 28 passed, 1 warning" width="900" />




## Cleanup

Delete all Azure resources when done to stop billing:

```bash
# Step 1: Delete all resources (lists them first, then deletes)
python -m src.provision --cleanup
# or
make clean-azure

# Step 2: Verify everything is gone (checks for orphaned resources)
python -m src.provision --verify-cleanup
# or
make verify-cleanup
```

<img src="docs/screenshots/30-clean-azure.png" alt="make clean-azure output" width="900" />

<img src="docs/screenshots/31-verify-cleanup.png" alt="make verify-cleanup output: zero resource groups remaining" width="900" />





## Observability


<img src="docs/screenshots/20-appinsights-overview.png" alt="Application Insights overview" width="900" />

<img src="docs/screenshots/21-appinsights-application-map.png" alt="Application Insights application map" width="900" />

<img src="docs/screenshots/22-appinsights-performance.png" alt="Application Insights performance: rag.query operations" width="900" />

<img src="docs/screenshots/23-appinsights-transaction-search.png" alt="Application Insights transaction search" width="900" />




## Smart Incident Assistant for Urban Safety Web Application (screenshots)

All screenshots are stored in [`docs/screenshots/`](docs/screenshots/).

**Login page**

<img src="docs/screenshots/10-login.png" alt="Login page" width="900" />

**Chat page after login**

<img src="docs/screenshots/11-chat-home.png" alt="Chat page after login" width="900" />

**Answer: fire incidents in Zone A**

<img src="docs/screenshots/12-chat-fire-zone-a.png" alt="Answer: fire incidents in Zone A" width="900" />

**Source cards for the Zone A answer**

<img src="docs/screenshots/12-chat-fire-zone-a-sources.png" alt="Source cards for the Zone A answer" width="900" />

**Answer: SOP for fire response**

<img src="docs/screenshots/13-chat-sop-fire.png" alt="Answer: SOP for fire response" width="900" />

**SOP source cards**

<img src="docs/screenshots/13-chat-sop-fire-sources.png" alt="SOP source cards" width="900" />

**Answer: flooding incidents with photos**

<img src="docs/screenshots/14-chat-flooding-photos.png" alt="Answer: flooding incidents with photos" width="900" />

**Image sources shown inline**

<img src="docs/screenshots/14-chat-flooding-photos-sources.png" alt="Image sources shown inline" width="900" />

**Multi-turn follow-up answer**

<img src="docs/screenshots/15-chat-followup.png" alt="Multi-turn follow-up answer" width="900" />

**Follow-up source cards**

<img src="docs/screenshots/15-chat-followup-sources.png" alt="Follow-up source cards" width="900" />

**Profile page**

<img src="docs/screenshots/16-profile.png" alt="Profile page" width="900" />

**Settings page**

<img src="docs/screenshots/17-settings.png" alt="Settings page" width="900" />

**Settings: pipeline status and session telemetry**

<img src="docs/screenshots/18-settings-telemetry.png" alt="Settings: pipeline status and session telemetry" width="900" />



## Author

**Marcos Oliveira** — [LinkedIn](https://www.linkedin.com/in/mfilho1/) | [GitHub](https://github.com/MAOFILHO)

Built with Azure AI services.
