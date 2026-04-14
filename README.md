# ⚖️ LegalMind AI - Enterprise-Grade Legal RAG Backend

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-00a393.svg)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_Workflow-ff69b4.svg)
![Pinecone](https://img.shields.io/badge/Pinecone-Vector_Database-black.svg)

An intelligent, scalable, and agentic Retrieval-Augmented Generation (RAG) backend designed to analyze complex legal documents, contracts, and policies. Built with a modular architecture, LegalMind AI doesn't just answer questions—it routes tasks intelligently to specialized AI agents for Summarization, General Q&A, and Risk Auditing with strict JSON guardrails.

## 🚀 Key Features

* **Agentic Routing (LangGraph):** Employs an intelligent routing mechanism to classify user intent and trigger the appropriate AI worker (Query Agent, Risk Agent, or Summary Agent).
* **Cloud Vector Database (Pinecone):** Replaced local storage with Pinecone for high-speed, scalable semantic search.
* **Bring Your Own Vector (BYOV):** Native embedding pipeline using `sentence-transformers` (`all-MiniLM-L6-v2`) and LangChain's `RecursiveCharacterTextSplitter` for semantic clause-chunking.
* **Hallucination Prevention & Guardrails:** Utilizes Pydantic schemas and LangChain's `with_structured_output` to force the LLM to return strictly formatted JSON payloads for the Risk Analyzer.
* **API-First Architecture:** Built on FastAPI with CORS enabled, ready for seamless integration with React/Next.js frontends.

## 🧠 System Architecture

The core intelligence is orchestrated via LangGraph, separating concerns into specialized nodes:

```text
User Request ──> API Gateway (FastAPI) ──> LangGraph Router
                                                │
                                                ├──> [Summarization Agent] ──> Broad Vector Search
                                                ├──> [General Q&A Agent] ──> Semantic Vector Search
                                                └──> [Risk Audit Agent] ──> Targeted Search ──> Pydantic JSON
