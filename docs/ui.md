# Dify UI Guide

## Overview

Dify has two distinct interfaces:
1. **Admin Console** - For workspace members (admins, editors, developers)
2. **Web App** - For end users (external stakeholders, customers)

---

## Admin Console (Studio)

The admin console is where you build, configure, and manage AI applications.

### Main Navigation

| Section | Description |
|---------|-------------|
| **Studio** | Create and manage apps (chatbots, workflows, agents) |
| **Knowledge** | Manage datasets, documents, and knowledge bases for RAG |
| **Plugins** | Install and manage plugins (tools, models, extensions) |
| **Explore** | Browse and install recommended/community apps |

### App Types

| Type | Mode | Description |
|------|------|-------------|
| **Chatbot** | `chat` | Conversational AI with memory |
| **Text Generator** | `completion` | Single input/output generation |
| **Agent** | `agent-chat` | Autonomous agent with tool use |
| **Chatflow** | `advanced-chat` | Visual workflow for chat apps |
| **Workflow** | `workflow` | Visual workflow for automation |

---

## Workflow Editor (Orchestrate)

The visual canvas for building AI pipelines.

### Node Types

| Node | Purpose |
|------|---------|
| **Start** | Entry point, defines input variables |
| **LLM** | Call language models with prompts |
| **Knowledge Retrieval** | Query vector databases (RAG) |
| **Question Classifier** | Route based on intent classification |
| **If/Else** | Conditional branching |
| **Code** | Execute Python/JavaScript |
| **Template Transform** | Jinja2 templating |
| **HTTP Request** | Call external APIs |
| **Variable Assigner** | Assign/transform variables |
| **Tool** | Use plugins/tools |
| **Parameter Extractor** | Extract structured data from LLM output |
| **Iteration** | Loop over arrays |
| **Document Extractor** | Parse uploaded files |
| **Answer** | Output response to user |
| **End** | Workflow termination point |
| **Agent** | Autonomous agent node |
| **Loop** | Conditional loops |

### LLM Node Settings

From your screenshot, the LLM node includes:

| Setting | Description |
|---------|-------------|
| **Model** | Select provider/model (e.g., gpt-4o-mini) |
| **Context** | Set variables for context injection |
| **System** | System prompt defining AI behavior |
| **User** | User message template with variables |
| **Memories** | Built-in conversation memory |
| **Memory** | Enable/disable, set window size |
| **Vision** | Enable image understanding |
| **Reasoning Tag Separation** | Parse `<think>` tags |
| **Output Variables** | Structured output schema |
| **Retry on Failure** | Auto-retry on errors |

---

## App Sidebar Sections

When editing an app, the left sidebar shows:

| Section | Description |
|---------|-------------|
| **Orchestrate** | Workflow canvas / prompt configuration |
| **API Access** | API keys, endpoints, documentation |
| **Logs & Annotations** | View conversations, add training data |
| **Monitoring** | Usage stats, performance metrics |

---

## Publishing & Sharing

### Publish Options

After clicking **Publish**:

| Option | Description |
|--------|-------------|
| **Run App** | Launch the web app in browser |
| **Embed** | Get iframe/script code for websites |
| **Customize** | Fork frontend code for branding |
| **Settings** | Configure app metadata |
| **Access Control** | Set who can access (Enterprise) |

### Access Modes

| Mode | Description |
|------|-------------|
| **Public** | Anyone with the link can access |
| **Specific Groups/Members** | Restricted to selected users |

---

## User Roles & Permissions

### Workspace Roles (Admin Console)

| Role | Permissions |
|------|-------------|
| **Owner** | Full access, billing, delete workspace |
| **Admin** | Manage members, settings, all apps |
| **Editor** | Create/edit apps, datasets |
| **Normal** | View apps, limited editing |
| **Dataset Operator** | Manage datasets only |

### Permission Matrix

| Action | Owner | Admin | Editor | Normal | Dataset Op |
|--------|-------|-------|--------|--------|------------|
| Create apps | ✅ | ✅ | ✅ | ❌ | ❌ |
| Edit apps | ✅ | ✅ | ✅ | ❌ | ❌ |
| Delete apps | ✅ | ✅ | ✅ | ❌ | ❌ |
| Manage datasets | ✅ | ✅ | ✅ | ❌ | ✅ |
| View logs | ✅ | ✅ | ✅ | ✅ | ❌ |
| Manage members | ✅ | ✅ | ❌ | ❌ | ❌ |
| API keys | ✅ | ✅ | ✅ | ❌ | ❌ |
| Billing | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## External User Access (End Users)

External stakeholders interact via:

### 1. Web App Interface

- Simple chat/completion UI
- No admin controls visible
- Custom branding possible
- URL format: `{base_url}/{chat|completion}/{access_token}`

**What end users see:**
- Chat input field
- Conversation history
- File upload (if enabled)
- Suggested questions (if configured)
- App title/description

**What end users DON'T see:**
- Workflow editor
- Prompts/system messages
- Model configuration
- API keys
- Logs & analytics
- Other apps

### 2. API Integration

Developers can call published apps via REST API:

```
POST /v1/chat-messages
POST /v1/completion-messages
POST /v1/workflows/run
```

### 3. Embedded Widget

Chat apps can be embedded in websites:

```html
<!-- iframe -->
<iframe src="{app_url}" />

<!-- Script (bottom-right bubble) -->
<script src="{embed_script_url}"></script>
```

---

## Admin vs End User Comparison

| Feature | Admin (Console) | End User (Web App) |
|---------|-----------------|-------------------|
| Build workflows | ✅ | ❌ |
| Configure prompts | ✅ | ❌ |
| Select models | ✅ | ❌ |
| View logs | ✅ | ❌ |
| API access | ✅ | ❌ |
| Chat with app | ✅ (Preview) | ✅ |
| Upload files | ✅ | ✅ (if enabled) |
| View conversation history | ✅ (all users) | ✅ (own only) |
| Customize appearance | ✅ | ❌ |
| Manage knowledge base | ✅ | ❌ |
| Install plugins | ✅ | ❌ |

---

## Quick Reference

### Accessing Dify

| Interface | URL | Who |
|-----------|-----|-----|
| Admin Console | `http://localhost` | Workspace members |
| Published App | `{base_url}/{mode}/{token}` | End users |
| API | `{api_base_url}/v1/*` | Developers |

### Common Workflows

**For Admins:**
1. Create app → Configure → Test → Publish → Share

**For End Users:**
1. Open shared link → Chat → Done

---

## Summary

- **Admins** use the Studio to build, configure, and manage AI apps
- **Editors** can create and modify apps but not manage workspace settings
- **End users** only see a clean chat interface with no backend controls
- Apps can be shared via direct link, embed code, or API
- Access can be restricted to specific users (Enterprise feature)

