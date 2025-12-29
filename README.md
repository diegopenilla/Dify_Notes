# Dify: The LLM Operating System

> *From prototype to production in hours, not weeks.*

Dify represents a paradigm shift in how we build LLM applications. Rather than wrestling with fragmented toolchains (gluing together LangChain, vector databases, observability tools, and deployment pipelines), Dify consolidates the entire LLM application lifecycle into a unified, visual platform.

The name itself hints at its philosophy: **"Define + Modify + AI"**, an iterative approach where AI applications evolve through continuous refinement rather than rigid upfront design.


## Capabilities at a Glance

| Capability | What It Solves | Key Differentiator |
|------------|----------------|-------------------|
| **Visual Workflow Builder** | Complex multi-step AI pipelines | Drag-and-drop canvas with branching logic, loops, and parallel execution |
| **Prompt IDE** | Prompt development & testing | Side-by-side model comparison, version control, A/B testing |
| **RAG Pipeline** | Knowledge-grounded responses | Full document lifecycle: ingest → chunk → embed → retrieve → rerank |
| **Agent Framework** | Autonomous task execution | 50+ built-in tools, ReAct & Function Calling patterns |
| **LLMOps Dashboard** | Production monitoring | Token costs, latency percentiles, quality annotations |
| **Model Abstraction** | Vendor lock-in | Unified interface for GPT, Claude, Llama, Mistral, local models |
| **Backend-as-a-Service** | Integration complexity | RESTful APIs for every feature, webhook support |
| **Self-Hosting** | Data sovereignty | Docker Compose deployment, air-gapped support |


## The Anatomy of a Dify Application

### Workflow Orchestration: Beyond Simple Chains

Most LLM frameworks think in terms of linear chains. Dify thinks in terms of **directed acyclic graphs (DAGs)**. This distinction matters when your application needs to:

- **Branch conditionally**: Route queries to different models based on classification
- **Execute in parallel**: Query multiple knowledge bases simultaneously  
- **Loop with state**: Iterate until a quality threshold is met
- **Handle failures**: Gracefully degrade when a model times out

The visual canvas isn't just a convenience, it's a debugger. You can inspect intermediate states, replay specific nodes, and identify bottlenecks without adding print statements.

```text
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Input     │────▶│  Classifier  │────▶│  Router     │
└─────────────┘     └──────────────┘     └──────┬──────┘
                                                │
                    ┌───────────────────────────┼───────────────────────────┐
                    ▼                           ▼                           ▼
            ┌───────────────┐           ┌───────────────┐           ┌───────────────┐
            │  RAG Branch   │           │  Agent Branch │           │  Direct LLM   │
            └───────┬───────┘           └───────┬───────┘           └───────┬───────┘
                    │                           │                           │
                    └───────────────────────────┴───────────────────────────┘
                                                │
                                        ┌───────▼───────┐
                                        │   Aggregator  │
                                        └───────────────┘
```

### The Prompt IDE: Engineering, Not Guessing

Prompt engineering has historically felt like alchemy. Dify introduces scientific rigor:

**Version Control**: Every prompt edit creates a snapshot. Roll back instantly when a "small tweak" breaks production.

**Side-by-Side Comparison**: Test the same input across GPT-4, Claude, and Llama simultaneously. See latency, token counts, and outputs in a unified view.

**Variable Injection**: Define `{{user_context}}`, `{{language}}`, or custom variables. The IDE validates your templates before deployment.

**Few-Shot Management**: Store and organize example pairs. The platform handles formatting for different model conventions.

The goal is to make prompts **auditable artifacts**, not magic incantations buried in application code.


## RAG: The Knowledge Layer

Retrieval-Augmented Generation separates Dify from simpler chatbot builders. The platform handles the entire pipeline:

### Document Ingestion

- **Formats**: PDF, DOCX, HTML, Markdown, TXT, CSV, XLSX
- **Chunking strategies**: Fixed-size, semantic boundaries, recursive splitting
- **Metadata extraction**: Preserve titles, authors, timestamps for filtered retrieval

### Embedding & Storage

- **Model flexibility**: OpenAI embeddings, Cohere, open-source alternatives
- **Vector stores**: Built-in Weaviate/Qdrant support, or bring your own
- **Hybrid search**: Combine dense vectors with BM25 keyword matching

### Retrieval & Reranking

- **Multi-query expansion**: Generate variant queries to improve recall
- **Cross-encoder reranking**: Reorder results using a more powerful model
- **Citation tracking**: Map generated text back to source documents

The sophistication here rivals standalone RAG frameworks like LlamaIndex, but it's integrated directly into the workflow canvas.


## Agents: Autonomous Problem Solvers

Dify's agent system implements two reasoning patterns:

### ReAct (Reasoning + Acting)

The agent explicitly thinks through problems:

```text
Thought: I need to find the current stock price for AAPL
Action: stock_lookup("AAPL")
Observation: $185.92
Thought: Now I should calculate the percentage change from yesterday
Action: calculate(185.92 - 184.50) / 184.50 * 100
Observation: 0.77%
Answer: Apple stock is up 0.77% today at $185.92
```

### Function Calling

Native tool use via structured outputs. Cleaner, faster, but less transparent reasoning.

### Built-in Tool Arsenal

Over 50 pre-built integrations:

- **Search**: Google, Bing, DuckDuckGo, Wikipedia
- **Generation**: DALL·E, Stable Diffusion, Midjourney
- **Computation**: WolframAlpha, code execution sandbox
- **Data**: Web scraping, API calls, database queries

Custom tools are defined via OpenAPI specs. Bring your own endpoints with minimal configuration.


## LLMOps: Production-Grade Observability

Deploying an LLM app is easy. Keeping it reliable is hard. Dify's observability layer tracks:

| Metric | Why It Matters |
|--------|----------------|
| **Token consumption** | API costs can spike unexpectedly with verbose outputs |
| **Latency percentiles** | p50 is fine; p99 reveals timeouts affecting real users |
| **Quality annotations** | Human feedback creates training data for fine-tuning |
| **Conversation traces** | Debug multi-turn failures by replaying exact state |
| **A/B experiment results** | Quantify prompt changes against baseline performance |

Integration with **LangSmith** and **Langfuse** extends these capabilities for teams already invested in those ecosystems.


## The Model Abstraction Layer

Vendor lock-in is the hidden tax of LLM development. Dify's model abstraction means:

```python
# Conceptually, your workflow doesn't care about the provider
response = model.generate(
    prompt=template,
    model="gpt-4"  # or "claude-3-opus" or "llama-3-70b" or "local/mistral"
)
```

Supported providers include:

- **Commercial**: OpenAI, Anthropic, Google (Gemini), Cohere, Mistral AI
- **Self-hosted**: Ollama, LocalAI, vLLM, text-generation-inference
- **Custom**: Any OpenAI-compatible API endpoint

Switching models is a configuration change, not a code rewrite.


## Architecture: How It Fits Together

```text
┌────────────────────────────────────────────────────────────────┐
│                         Dify Platform                          │
├────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Web App    │  │  Studio UI   │  │   Admin Console      │  │
│  │  (Next.js)   │  │  (React)     │  │   (Permissions)      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                     │              │
│  ┌──────▼─────────────────▼─────────────────────▼───────────┐  │
│  │                    API Gateway (Flask)                    │  │
│  └──────────────────────────┬───────────────────────────────┘  │
│                             │                                  │
│  ┌──────────────────────────▼───────────────────────────────┐  │
│  │                    Core Services                          │  │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐  │  │
│  │  │  Workflow   │ │    RAG      │ │      Agents         │  │  │
│  │  │   Engine    │ │   Engine    │ │      Engine         │  │  │
│  │  └─────────────┘ └─────────────┘ └─────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
│                             │                                  │
│  ┌──────────────────────────▼───────────────────────────────┐  │
│  │  PostgreSQL │ Redis │ Celery │ Vector DB │ Object Storage │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```


## Getting Started

### Quickstart with Docker Compose

```bash
# Clone the repository
git clone https://github.com/langgenius/dify.git
cd dify/docker

# Configure environment
cp .env.example .env

# Launch (requires Docker 20.10+)
docker compose up -d

# Access at http://localhost/install
```

**Minimum requirements**: 2 CPU cores, 4GB RAM

### Cloud Option

[Dify.ai](https://dify.ai) offers a managed cloud version with a generous free tier for experimentation.


## When to Use Dify

**Good fit:**

- Rapid prototyping of LLM applications
- Teams with mixed technical backgrounds
- Production systems needing observability
- Multi-model comparison workflows
- Knowledge-intensive applications (RAG)

**Consider alternatives if:**

- You need maximum control over every abstraction (use LangChain/LlamaIndex directly)
- Your use case is a single API call with no orchestration
- You're building training pipelines (different tooling domain)


## The Bigger Picture

Dify occupies a unique position: **more opinionated than frameworks, more flexible than no-code tools**. It acknowledges that LLM applications are inherently experimental. They need rapid iteration, human-in-the-loop refinement, and production observability from day one.

The platform's trajectory points toward a future where building with LLMs is as straightforward as building CRUD apps, complete with visual tooling, version control, and deployment pipelines, without sacrificing the power needed for sophisticated applications.



**[GitHub](https://github.com/langgenius/dify)** · **[Documentation](https://docs.dify.ai)** · **[Community Discord](https://discord.gg/dify)**

*Open source under Apache 2.0*

