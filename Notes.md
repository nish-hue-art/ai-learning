# AI Learning Notes: Ollama, LangChain, LangGraph

> Personal notes while learning AI, GenAI, RAG, and Agentic AI.

---

# AI Application Architecture

```text
User
 ↓
Application (Python / FastAPI / Streamlit)
 ↓
LangChain or LangGraph
 ↓
LLM (Ollama / OpenAI / Gemini / Claude)
 ↓
Response
```

---

# Local vs Cloud Models

## Local Models

Run directly on your machine using Ollama.

Examples:

- Phi-3 Mini
- Qwen 2.5
- Gemma
- Llama 3.2
- Mistral

Advantages:

- No API cost
- Data stays local
- Good for learning
- Works offline

Requirements:

- RAM
- CPU
- Optional GPU

### My Setup

```text
Windows
 ↓
WSL
 ↓
Ollama
 ↓
Local LLMs
```

---

## Cloud Models

Providers:

- OpenAI
- Google Gemini
- Anthropic Claude
- OpenRouter

Advantages:

- Better performance
- Larger models
- No local hardware constraints

Disadvantages:

- API costs
- Internet required

---

# Ollama

Ollama's responsibility is simple:

```text
Run LLMs locally
```

Examples:

```bash
ollama run phi3
ollama run qwen2.5
ollama run llama3.2
```

Think of Ollama as:

```text
Docker for LLMs
```

---

# LangChain

## What is LangChain?

LangChain is an orchestration framework that connects:

- LLMs
- PDFs
- Databases
- APIs
- Search tools
- Vector databases
- Embeddings

LangChain provides the building blocks for AI applications.

---

## Mental Model

```text
LangChain = Pipeline
```

Typical flow:

```text
A → B → C → D
```

Usually predictable and linear.

---

## Chatbot Example

```text
User
 ↓
LLM
 ↓
Response
```

Good fit for LangChain.

---

## RAG Example

```text
User Question
 ↓
Retrieve Documents
 ↓
LLM
 ↓
Answer
```

Good fit for LangChain.

---

## SQL Chat Example

```text
User Question
 ↓
Generate SQL
 ↓
Database
 ↓
LLM
 ↓
Answer
```

Good fit for LangChain.

---

# RAG (Retrieval-Augmented Generation)

RAG is one of the most important GenAI patterns.

Instead of relying only on model knowledge:

```text
Question
 ↓
Search Documents
 ↓
Provide Context
 ↓
LLM
 ↓
Answer
```

Examples:

- Company Knowledge Bot
- PDF Chatbot
- Legal Assistant
- Policy Search Assistant
- Research Assistant

---

# Embeddings

Purpose:

```text
Convert text into vectors (numbers)
```

This enables:

- Similarity Search
- Semantic Search
- Document Retrieval

Example:

```text
"What is Kubernetes?"
```

Can match:

```text
"Kubernetes is a container orchestration platform."
```

Even though wording is different.

---

# Vector Databases

Store embeddings for retrieval.

Popular options:

- ChromaDB
- FAISS
- Pinecone
- Weaviate
- Qdrant

Used heavily in RAG systems.

---

# LangGraph

## What is LangGraph?

LangGraph is a framework for building:

- Agentic AI
- Multi-step workflows
- Multi-agent systems
- State-aware applications

---

## Mental Model

```text
LangGraph = Workflow Engine
```

Flow is not always linear.

---

## Visual Example

```text
User
 ↓
Decision
 ├─ Path A
 ├─ Path B
 └─ Path C
 ↓
Loop / Retry
 ↓
Final Answer
```

---

## Why LangGraph Exists

Some applications require decision-making:

```text
Should I search documents?
Should I query a database?
Should I call a tool?
Should I ask another agent?
Should I retry?
```

LangGraph handles these workflows.

---

# LangChain vs LangGraph

## LangChain

Best for:

- Simple Chatbots
- RAG Applications
- PDF Chatbots
- Search Applications
- SQL Assistants

Mental model:

```text
Pipeline
```

Flow:

```text
User
 ↓
Tool
 ↓
LLM
 ↓
Answer
```

---

## LangGraph

Best for:

- AI Agents
- Research Agents
- Coding Agents
- Travel Agents
- Enterprise Copilots
- Multi-Agent Systems

Mental model:

```text
Workflow
```

Flow:

```text
User
 ↓
Planner
 ↓
Decision
 ↓
Tool Selection
 ↓
Verification
 ↓
Retry if Needed
 ↓
Answer
```

---

# Simple Rule

If the workflow is:

```text
A → B → C → D
```

Use:

```text
LangChain
```

If the workflow is:

```text
A
 ↓
Decision
 ├─ B
 ├─ C
 └─ D
 ↓
Retry
 ↓
Answer
```

Use:

```text
LangGraph
```

---

# Learning Roadmap

## Phase 1: Foundations

- Python
- Jupyter Notebook
- Google Colab
- Prompt Engineering

---

## Phase 2: Local LLMs

- Ollama
- Phi-3
- Qwen
- Gemma
- Llama

---

## Phase 3: LangChain

- ChatOllama
- Prompt Templates
- Chains
- Output Parsers

---

## Phase 4: RAG

- Embeddings
- ChromaDB
- FAISS
- Document Chunking
- Retrieval

Project:

```text
PDF Chatbot
```

---

## Phase 5: Agentic AI

- LangGraph
- Tool Calling
- Memory
- Planning
- Multi-Agent Systems

Projects:

```text
Research Agent
Coding Agent
Task Planner
Personal AI Assistant
```

---

# Current Focus

Do NOT jump into agents immediately.

Master this first:

```text
Ollama
 ↓
LangChain
 ↓
Embeddings
 ↓
ChromaDB
 ↓
RAG
 ↓
PDF Chatbot
```

Once comfortable, move to:

```text
LangGraph
 ↓
Agents
 ↓
Multi-Agent Systems
```

---

# Golden Rule

LangChain teaches:

```text
How to connect an LLM to the world.
```

LangGraph teaches:

```text
How to make that connected LLM think and act through a workflow.
```
