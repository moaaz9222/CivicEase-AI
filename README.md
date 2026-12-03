<div align="center">

# 🏛️ CivicEase AI — Multi-Agent Benefits Navigator

**Three-Agent Intake, Policy & Action Workflow with Pydantic Guardrails and Incremental Knowledge-Base Sync**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Pydantic](https://img.shields.io/badge/Pydantic-Guardrails-E92063?style=for-the-badge)](https://docs.pydantic.dev)
[![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-ff6600?style=for-the-badge)](https://trychroma.com)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)

</div>

---

## 🎯 Overview

**CivicEase AI** guides citizens through complex public-benefit eligibility rules across a 50-state knowledge base (`data/civicease_knowledge_base.md`). Rather than relying on unconstrained free-text generation, it chains **three structured Pydantic-validated agents** behind deterministic programmatic fraud/consistency guardrails.

---

## 🏗️ Multi-Agent & Guardrail Pipeline

```mermaid
flowchart LR
    IN[User Case Description] --> A1[1. Intake Agent<br/>Pydantic Schema Extraction]
    A1 -->|Missing Critical Fields| CLARIFY[Return Structured Clarification]
    A1 -->|Complete Profile| GUARD{Programmatic Consistency Check<br/>Income Variance > 30%?}
    GUARD -->|Flagged| REVIEW[HUMAN_REVIEW Escalation]
    GUARD -->|Passed| A2[2. Policy Agent<br/>ChromaDB RAG Eligibility]
    A2 --> A3[3. Action Agent<br/>Step-by-Step Checklist]
```

### Engineering Highlights
- **Structured Intake & Clarification Loop (`agents/intake_agent.py`):** Extracts household size, income, location, and urgency flags strictly into `IntakeProfile` schemas, requesting clarification when required fields are absent.
- **Programmatic Guardrails (`api.py`):** Blocks automated approval and routes to `HUMAN_REVIEW` when income variance triggers deterministic anomaly thresholds.
- **Incremental Knowledge-Base Sync (`core/rag_engine.py`):** Updates ChromaDB embeddings incrementally without rebuilding the entire vector store.

---

## 🚀 Quick Start

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # Set GROQ_API_KEY / OPENAI_API_KEY

# Run FastAPI backend
uvicorn api:app --reload --port 8000

# Or run Streamlit UI
streamlit run ui/app.py
```
