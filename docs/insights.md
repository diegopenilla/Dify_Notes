# GenAI PoC Tooling Insights

> Decision framework: Dify vs LangGraph vs n8n for validation work.

---

## Platform vs Library

| Tool | Type | Use Case |
|------|------|----------|
| **Dify** | Platform (shareable sandbox) | Validation PoCs |
| **LangGraph** | Library (code you import) | Production implementations |
| **n8n** | Automation platform | Integration-heavy workflows |

**Key insight**: LangGraph is a workflow library. Dify is a shareable sandbox.

To share a LangGraph PoC, you'd build: auth, database, UI, API, hosting.  
Dify gives you all of this out of the box.

---

## Deliverable Flow

```
Dify (validate fast)
   ↓
TSD (platform-agnostic spec)
   ├── Dify DSL (working reference)
   ├── LangGraph code (blueprint)
   └── Golden dataset (verification)
   ↓
MVP team (picks their path)
```

---

## Separation of Concerns

| Layer | Focus | Own Infra? |
|-------|-------|------------|
| **PoC** | Does this work? | No—validate fast |
| **TSD** | What should it do? | No—platform-agnostic |
| **MVP** | How to build it? | Yes—team decides |

---

## Dify vs LangGraph

| | Dify | LangGraph |
|--|------|-----------|
| Time to shareable PoC | Hours | Days |
| Stakeholder can test | ✅ Share URL | ❌ Build UI first |
| Visual workflow | ✅ Canvas = demo | ❌ Code only |
| Production control | ⚠️ Platform limits | ✅ Full control |

---

## Remember

> **Validate in Dify. Deliver spec + blueprint. Let MVP team choose their path.**

> **Don't solve infra problems during validation—that's not your layer.**
