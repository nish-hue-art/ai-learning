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

---

# Development Environment Setup

## Current Setup

```text
Windows 11
 ↓
WSL Ubuntu
 ↓
VS Code
 ↓
GitHub Copilot
 ↓
Ollama
 ↓
Local LLMs
```

This setup is sufficient for learning:

- Local LLMs
- LangChain
- RAG
- ChromaDB
- LangGraph
- Agentic AI

No cloud costs required initially.

---

# VS Code + WSL Best Practice

Recommended architecture:

```text
Windows
│
├── VS Code
│   └── Remote WSL Extension
│
└── Ubuntu (WSL)
    ├── Python
    ├── Ollama
    ├── Git
    ├── Docker
    └── AI Projects
```

Open projects from WSL:

```bash
cd ~/project-folder
code .
```

This launches VS Code connected directly to WSL.

Advantages:

- Linux tools
- Linux Python
- Linux Docker
- Windows UI
- Full VS Code extension support

---

# AI Coding Assistants

## Cursor

### Pros

- Excellent repository understanding
- Strong multi-file editing
- Agent mode
- Good for learning unfamiliar codebases
- Built on VS Code

### Cons

- Can generate incorrect code
- Can over-engineer solutions
- Easy to become dependent on it
- Token/usage limits
- May not be allowed in some enterprises
- Agent mode can make unexpected changes

---

# Enterprise Reality

Many organizations allow:

✅ VS Code

✅ GitHub Copilot

✅ IntelliJ IDEA

✅ Visual Studio

✅ Git

But may restrict:

❌ Cursor

❌ Windsurf

❌ Cline

❌ Roo Code

because source code may leave the organization.

---

# Recommended Enterprise-Friendly Stack

```text
VS Code
 ↓
GitHub Copilot
 ↓
Python
 ↓
Ollama
 ↓
LangChain
 ↓
ChromaDB
 ↓
Docker
 ↓
Git
```

Reason:

These tools are common across most organizations and skills transfer easily.

---

# Cursor Alternatives

## GitHub Copilot

Best enterprise option.

Pros:

- Widely adopted
- Strong VS Code integration
- Enterprise support
- Good for DevOps and AI development

---

## Continue.dev

Best free/local option.

Architecture:

```text
VS Code
 ↓
Continue
 ↓
Ollama
 ↓
Local Model
```

Pros:

- Open source
- Local-first
- Works with Ollama
- No API costs

---

## Cline / Roo Code

Best for agent-style coding workflows.

Useful later when building:

- LangGraph agents
- Research agents
- Autonomous workflows

---

# Ollama Notes

## View Installed Models

```bash
ollama list
```

Example:

```text
NAME
phi3
qwen2.5
llama3.2
```

---

## Run a Model

```bash
ollama run phi3
```

or

```bash
ollama run qwen2.5
```

Ollama loads the selected model into memory.

---

## Switch Models

Simply run another model:

```bash
ollama run qwen2.5
```

Ollama automatically loads the requested model.

No reinstallation required.

---

## Exit Model Chat

```bash
Ctrl + D
```

or

```text
/bye
```

---

## Check Running Models

```bash
ollama ps
```

Shows models currently loaded in memory.

---

## Delete a Model

```bash
ollama rm phi3
```

or

```bash
ollama rm qwen2.5
```

Delete specific versions:

```bash
ollama rm qwen2.5:3b
```

---

## Model Lifecycle

```text
Install Ollama
      ↓
Pull Model
      ↓
Run Model
      ↓
Chat With Model
      ↓
Test Model
      ↓
Delete Model (optional)
```

---

# Learning Progress

## Stage 1: Local LLM Foundations

Completed:

- [x] Installed Ollama
- [x] Pulled a model
- [x] Ran a model
- [x] Interacted with model
- [x] Deleted a model
- [x] Verified local inference works

---

## Stage 2: LangChain Fundamentals

Next Tasks:

- [ ] Install LangChain
- [ ] Install langchain-ollama
- [ ] Connect Python to Ollama
- [ ] Send prompts from Python
- [ ] Learn Prompt Templates

---

## Stage 3: RAG

Upcoming Topics:

- [ ] Embeddings
- [ ] Vector Databases
- [ ] ChromaDB
- [ ] Document Chunking
- [ ] Retrieval
- [ ] PDF Chatbot

---

## Stage 4: Agents

Future Topics:

- [ ] LangGraph
- [ ] Tool Calling
- [ ] Memory
- [ ] Planning
- [ ] Multi-Agent Systems

---

# Immediate Next Goal

Create first Python application using:

```text
Python
 ↓
LangChain
 ↓
Ollama
 ↓
Local LLM
```

Example target:

```text
Ask Question
 ↓
Ollama Model
 ↓
Receive Response
```

This is the transition from:

```text
Using AI
```

to:

```text
Building AI Applications
```

---

# Career-Oriented Learning Path

```text
Ollama
 ↓
LangChain
 ↓
Prompt Engineering
 ↓
Embeddings
 ↓
ChromaDB
 ↓
RAG
 ↓
PDF Chatbot
 ↓
LangGraph
 ↓
Agents
 ↓
Multi-Agent Systems
```

Focus on mastering RAG before moving into Agentic AI.

Most production AI applications today are RAG-based systems rather than fully autonomous agents.

---

# Key Takeaway

LangChain teaches:

```text
How to connect an LLM to the world.
```

LangGraph teaches:

```text
How to make that connected LLM think and act through a workflow.
```

Ollama teaches:

```text
How to run LLMs locally.
```

RAG teaches:

```text
How to make LLMs use your data.
```

Together, they form the foundation of modern AI application development.
```
