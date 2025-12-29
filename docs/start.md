# Dify Getting Started Cookbook

> From zero to productive in 30 minutes. Assumes docker-compose is already running.

---

## First Access

### 1. Open Dify
Navigate to: **http://localhost** (or your server IP)

### 2. Create Admin Account
On first visit, you'll see the setup screen:
- Enter admin email
- Set password
- This becomes the workspace **Owner**

### 3. Configure Model Provider
Before building anything, you need an LLM:

**Settings → Model Providers → Add**

| Provider | What you need |
|----------|--------------|
| OpenAI | API key from platform.openai.com |
| Azure OpenAI | Endpoint + API key + deployment names |
| Anthropic | API key from console.anthropic.com |
| Local (Ollama) | Ollama running on host, URL: `http://host.docker.internal:11434` |

**Pro tip:** Start with OpenAI for simplicity. Add others later.

---

## Core Concepts

### App Types

| Type | Use For | Has Conversation? |
|------|---------|-------------------|
| **Chatbot** | Conversational AI with memory | ✅ Yes |
| **Agent** | LLM + tools (search, code, APIs) | ✅ Yes |
| **Workflow** | Multi-step automation pipelines | ❌ No |
| **Text Generator** | Single prompt → response | ❌ No |

```
Choose based on your use case:

┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Need conversation history? ──► Chatbot or Agent           │
│                                                             │
│   Need to call external tools? ──► Agent                    │
│                                                             │
│   Complex multi-step logic? ──► Workflow                    │
│                                                             │
│   Simple transform/generate? ──► Text Generator             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Workflow Node Types

| Node | Purpose | When to Use |
|------|---------|-------------|
| **Start** | Entry point, define inputs | Every workflow |
| **End** | Exit point, define outputs | Every workflow |
| **LLM** | Call language model | Core AI tasks |
| **Knowledge Retrieval** | RAG from document base | When you need context |
| **Code** | Python/JavaScript logic | Data transformation |
| **HTTP Request** | Call external APIs | Integrations |
| **If-Else** | Conditional branching | Decision logic |
| **Iteration** | Loop over array items | Batch processing |
| **Tool** | Use built-in/custom tools | External capabilities |
| **Template Transform** | Jinja2 templating | Format strings |
| **Question Classifier** | Route by intent | Multi-path workflows |
| **Parameter Extractor** | Structured output from LLM | Extract specific fields |
| **Variable Aggregator** | Combine multiple values | Merge branches |

---

## Recipe 1: Your First Chatbot (5 min)

### Goal
Create a simple Q&A chatbot with custom instructions.

### Steps

1. **Create App**
   - Click **"Create from Blank"**
   - Select **"Chatbot"**
   - Name it: "My First Chatbot"

2. **Configure Orchestration**
   - In the left panel, you'll see the prompt editor
   - System prompt example:
   ```
   You are a helpful assistant for [Company Name].
   You answer questions about our products and services.
   Be concise and friendly.
   ```

3. **Select Model**
   - Click the model selector
   - Choose: `gpt-4o-mini` (fast and cheap for testing)

4. **Test in Debug**
   - Right panel: Enter a question
   - Click Send
   - See the response

5. **Publish**
   - Click **"Publish"** (top right)
   - Your chatbot is now accessible via API

### Checkpoint
✅ Chatbot responds to questions  
✅ System prompt affects behavior  
✅ Can see conversation in debug panel

---

## Recipe 2: RAG Chatbot with Knowledge Base (15 min)

### Goal
Create a chatbot that answers from your documents.

### Step 1: Create Knowledge Base

1. **Knowledge → Create Knowledge Base**
2. Name: "Product Documentation"
3. Click **"Create"**

### Step 2: Upload Documents

1. In the knowledge base, click **"Add File"**
2. Upload PDF, DOCX, TXT, or Markdown files
3. Configure chunking:
   - **Automatic** (recommended for start)
   - Or **Custom** with chunk size ~500-1000 chars

4. Select indexing method:
   - **High Quality** (vector embeddings - better retrieval)
   - **Economy** (keyword search - faster, cheaper)

5. Click **"Save & Process"**
6. Wait for indexing to complete (status shows in list)

### Step 3: Test Retrieval

1. Go to **"Hit Testing"** tab in knowledge base
2. Enter a question about your documents
3. See which chunks are retrieved
4. Adjust if needed (top-k, score threshold)

### Step 4: Create RAG Chatbot

1. **Create App → Chatbot**
2. In **Context** section, click **"Add"**
3. Select your knowledge base
4. Configure retrieval:
   ```
   Top K: 3
   Score Threshold: 0.5 (adjust based on hit testing)
   ```

5. Update system prompt:
   ```
   You are a helpful assistant.
   Answer questions using ONLY the provided context.
   If the answer isn't in the context, say "I don't have information about that."
   
   Context:
   {{#context#}}
   ```

6. **Test and Publish**

### Checkpoint
✅ Documents indexed in knowledge base  
✅ Hit testing returns relevant chunks  
✅ Chatbot answers from documents  
✅ Says "I don't know" for out-of-scope questions

---

## Recipe 3: First Workflow (15 min)

### Goal
Build a workflow that extracts structured data from text.

### Use Case
Extract company information from unstructured text.

### Step 1: Create Workflow

1. **Create from Blank → Workflow**
2. Name: "Company Info Extractor"

### Step 2: Configure Start Node

1. Click the **Start** node
2. Add input variable:
   - Name: `input_text`
   - Type: `String`
   - Required: ✅

### Step 3: Add LLM Node

1. Drag **LLM** node from left panel
2. Connect Start → LLM
3. Configure:
   - Model: `gpt-4o-mini`
   - System prompt:
   ```
   Extract company information from the provided text.
   Return a JSON object with these fields:
   - company_name: string
   - industry: string
   - founded_year: number or null
   - headquarters: string or null
   - key_products: array of strings
   ```
   - User prompt: Use variable picker to select `input_text` from Start node

### Step 4: Add End Node

1. The End node should already exist
2. Connect LLM → End
3. Add output variable:
   - Name: `extracted_data`
   - Value: Select LLM node's `text` output

### Step 5: Test

1. Click **"Run"** (top right)
2. Enter test input:
   ```
   Acme Corp was founded in 2015 in San Francisco. 
   They make cloud software for enterprise customers.
   Their main products are AcmeDB and AcmeDash.
   ```
3. Check the output

### Step 6: Publish

1. Click **"Publish"**
2. Now accessible via API

### Checkpoint
✅ Workflow runs without errors  
✅ Extracts structured data from text  
✅ Output is valid JSON

---

## Recipe 4: Workflow with Iteration (20 min)

### Goal
Process a list of items with an LLM.

### Use Case
Summarize multiple documents.

### Step 1: Create Workflow

1. **Create from Blank → Workflow**
2. Name: "Batch Summarizer"

### Step 2: Configure Start

Add input:
- Name: `documents`
- Type: `Array[String]`

### Step 3: Add Iteration Node

1. Drag **Iteration** node
2. Connect Start → Iteration
3. Configure:
   - Input: Select `documents` from Start
   - Output variable name: `item` (the current document)

### Step 4: Add LLM Inside Iteration

1. Inside the iteration box, add **LLM** node
2. Configure:
   - System: `Summarize the following document in 2-3 sentences.`
   - User: Select `item` from iteration

### Step 5: Connect Outputs

1. Connect iteration output to **End**
2. End output: Array of summaries

### Step 6: Test

```json
{
  "documents": [
    "Long document 1 text here...",
    "Long document 2 text here...",
    "Long document 3 text here..."
  ]
}
```

### Checkpoint
✅ Iterates over all documents  
✅ Each document gets summarized  
✅ Returns array of summaries

---

## Recipe 5: HTTP API Integration (15 min)

### Goal
Call external APIs from your workflow.

### Step 1: Add HTTP Request Node

1. In any workflow, drag **HTTP Request** node
2. Configure:
   - Method: GET/POST/etc.
   - URL: Your API endpoint
   - Headers: Add Authorization if needed
   - Body: JSON payload (for POST)

### Example: Weather API

```
Method: GET
URL: https://api.weatherapi.com/v1/current.json
Query Params:
  key: YOUR_API_KEY
  q: {{#start.city#}}
```

### Step 2: Parse Response

Use **Code** node after HTTP Request:

```python
def main(http_response: dict) -> dict:
    data = http_response.get('body', {})
    return {
        "temperature": data.get('current', {}).get('temp_c'),
        "condition": data.get('current', {}).get('condition', {}).get('text')
    }
```

### Checkpoint
✅ API call succeeds  
✅ Response parsed correctly  
✅ Data flows to next nodes

---

## Using the API

### Get API Key

1. **App → Access API** (top right of your app)
2. Copy the API key (starts with `app-`)

### Endpoint Reference

| App Type | Endpoint | Method |
|----------|----------|--------|
| Workflow | `/v1/workflows/run` | POST |
| Chat | `/v1/chat-messages` | POST |
| Completion | `/v1/completion-messages` | POST |

### Example: Call Workflow

```bash
curl -X POST 'http://localhost/v1/workflows/run' \
  -H 'Authorization: Bearer app-xxxxxxxxxxxxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "inputs": {
      "input_text": "Your input here"
    },
    "response_mode": "blocking",
    "user": "user-123"
  }'
```

### Response Modes

| Mode | Behavior |
|------|----------|
| `blocking` | Wait for complete response |
| `streaming` | SSE stream of events |

### Example: Chat Message

```bash
curl -X POST 'http://localhost/v1/chat-messages' \
  -H 'Authorization: Bearer app-xxxxxxxxxxxxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "query": "What is your return policy?",
    "inputs": {},
    "response_mode": "blocking",
    "conversation_id": "",
    "user": "user-123"
  }'
```

---

## Observability

### View Logs

**App → Logs tab**
- See all runs with inputs/outputs
- Filter by status (success/failed)
- Click any run to see node-by-node execution

### View Analytics

**App → Monitoring tab**
- Daily messages/conversations
- Token usage and costs
- Response times
- User satisfaction (from feedback)

### Enable External Tracing

**App → Monitoring → Tracing**

Supported providers:
- LangSmith
- Langfuse
- Arize/Phoenix
- Opik
- Weights & Biases (Weave)
- MLflow

---

## Debugging Tips

### 1. Use Debug Mode
- Every app has a debug panel on the right
- Test before publishing
- See intermediate outputs

### 2. Check Node Outputs
- In workflow runs, click any node to see its output
- Useful for finding where things break

### 3. Export Workflow
- **App → Export DSL**
- Saves workflow as YAML
- Can import into another workspace

### 4. Common Issues

| Problem | Solution |
|---------|----------|
| "Model not found" | Check model provider is configured |
| Empty knowledge retrieval | Lower score threshold, check document indexing |
| Workflow timeout | Reduce complexity, check for infinite loops |
| API 401 error | Verify API key, check it's for the right app |

---

## Quick Commands

```bash
# View service logs
docker-compose logs -f api
docker-compose logs -f worker

# Restart specific service
docker-compose restart api

# Check service health
docker-compose ps

# Access database
docker-compose exec db psql -U postgres -d dify

# Access Redis
docker-compose exec redis redis-cli -a difyai123456
```

---

## Next Steps

| Goal | Action |
|------|--------|
| Add team members | Settings → Members → Invite |
| Connect more models | Settings → Model Providers |
| Build agents with tools | Create Agent app, add tools |
| Custom tools | Create via OpenAPI spec |
| Production deployment | Scale workers, add Redis cluster |

---

## Cheat Sheet

### Variable Reference Syntax
```
{{#node_id.variable_name#}}
```

### System Variables (in workflows)
```
{{#sys.query#}}           - User input (chatflows)
{{#sys.files#}}           - Uploaded files
{{#sys.conversation_id#}} - Current conversation
{{#sys.user_id#}}         - Current user ID
```

### Jinja2 in Templates
```jinja
{% for item in items %}
- {{ item.name }}: {{ item.value }}
{% endfor %}

{% if condition %}
Show this
{% else %}
Show that
{% endif %}
```

### Code Node (Python)
```python
def main(arg1: str, arg2: int) -> dict:
    # Your logic here
    return {
        "result": "value",
        "count": 42
    }
```

---

*Dify documentation: https://docs.dify.ai*

