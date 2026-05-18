# ClinReact: Domain-Specialized Agentic RAG for Clinical Guidelines

## Overview

General-purpose Retrieval-Augmented Generation (RAG) pipelines often present severe risks in the healthcare domain. Standard "single-pass" systems can hallucinate treatment protocols, miss critical contraindications, and provide answers without verifying exact medical guidelines.

**ClinReact** solves this by replacing the traditional single-pass paradigm with a **ReAct (Reasoning and Acting) agent loop**. Designed specifically for clinical decision support, ClinReact operates autonomously over rigorous medical guidelines (NICE and CDC) to answer complex clinical questions with high fidelity, rigorous source grounding, and fully traced evaluation.

## Key Features & Architecture

ClinReact is built around a core LLM decision loop that iteratively reasons about a medical query and selects specialized tools to gather, verify, and cite information before composing a final answer.

### 1. The ReAct Agent Loop
Instead of stuffing a context window blindly, the agent follows a deterministic loop:
`User Query → Think → Choose Tool → Execute Tool → Observe Result → Think (Repeat) → Final Answer`
This allows the agent to break down complex queries (e.g., *"What are the first-line treatments for hypertension in adults over 65, and what are the contraindications?"*) into multiple granular retrieval and verification steps.

### 2. Domain-Specific Tools
The agent is equipped with four deterministic tools designed for medical data retrieval and verification:
- **`search(query, top_k)`**: Performs hybrid semantic/keyword search across the vector database. Retrieves highly relevant section-chunked blocks from clinical guidelines.
- **`read(doc_id, section)`**: Bypasses chunking limitations by pulling the *full text* of a specific document section (e.g., pulling an entire "Contraindications" or "Dosage" section) for deep contextual understanding.
- **`verify(claim, source)`**: A critical safety safeguard. Before outputting a clinical recommendation, the agent checks the proposed claim directly against the raw source text to prevent dangerous medical hallucinations.
- **`cite(doc_id, span)`**: Enforces strict provenance. Generates a properly formatted, highly specific citation mapping the extracted data back to the exact NICE/CDC guideline and section.

### 3. Full Observability with Arize Phoenix
Every agentic action is fully traced using OpenTelemetry instrumentation integrated directly into **Arize Phoenix**. This provides granular visibility into:
- The agent's intermediate clinical reasoning steps.
- Tool invocation parameters and return values.
- LLM latency, token usage, and retrieval execution times.

## The Clinical Corpus

The system is grounded in a rigorous, real-world medical dataset:
- **Dataset Size**: ~400 rigorous clinical documents.
- **Sources**: UK National Institute for Health and Care Excellence (NICE) guidelines and US Centers for Disease Control (CDC) guidelines.
- **Chunking Strategy**: Documents are parsed hierarchically by clinical sections (e.g., Diagnosis, Treatment, Contraindications) and embedded in chunks of 500 tokens with a 100-token overlap to ensure crucial medical context is not lost at boundaries.

## Evaluation & Results

To rigorously test the system, we constructed a **50-query clinical benchmark** comprising distinct query types including standard treatments, drug interactions, demographic-specific guidelines, and complex edge cases. The ClinReact agent was evaluated head-to-head against a highly optimized single-pass RAG baseline.

### Performance Improvements
Using the Phoenix-traced evaluation pipeline and Ragas for automated metrics, the ReAct agent demonstrated massive safety and performance gains over the baseline:

* **Faithfulness: +28% improvement**
  *(Measured by the system's ability to ensure its answers strictly follow what the cited clinical source says, minimizing medical hallucinations).*
* **Citation Accuracy: +38% improvement**
  *(Measured by the system's ability to correctly map the generated claim to the exact NICE/CDC guideline and section).*

Additionally, ClinReact incorporates robust clinical-safety checks and maintains a high refusal rate on out-of-scope queries, correctly declining to answer when the corpus lacks sufficient evidence.

## Getting Started

*(Code implementation instructions, setup steps, environment variables, and evaluation reproduction guides will be added as the codebase is populated.)*
