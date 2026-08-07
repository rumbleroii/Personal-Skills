# Why LangChain + LangGraph (not a home-grown LLMClient)

## Short answer

We **do not** build a full LLM client from scratch.  
We use **LangChain** (models, tools, parsers, retrievers) and **LangGraph** (stateful multi-step / agent workflows), and only add a **thin factory/port** around them for settings, testing, and worker boundaries.

```text
Handler → LangGraph workflow → LangChain chat model / tools
                ↑
     ChatModelFactory (env, timeouts, fakes)
                ↑
         Provider SDK (via LC integrations)
```

## What people mean by “LLMClient”

| Approach | Reality |
|---|---|
| Raw `httpx` to OpenAI | You re-implement retries, streaming, tool schemas, token accounting |
| One custom `LLMClient` class | Becomes a worse, smaller LangChain |
| **LC/LG + thin factory** | Reuse ecosystem; keep app boundaries clean |

## Why LangChain

- Provider integrations (`ChatOpenAI`, Anthropic, etc.) already maintained  
- Tool calling, messages, output parsers, retrievers  
- Easy structured output into Pydantic  
- Huge examples/ecosystem for document AI  

## Why LangGraph

Simple one-shot `prompt | model | parser` can be a LC chain.  
Use **LangGraph** when you have:

- multiple steps (parse → extract → validate → repair)  
- branches (needs more context / failed validation)  
- tools (search DB, fetch S3 excerpt, write draft artifact)  
- durable, explicit state for a job run  

That matches **document / customer-data AI jobs** better than a single opaque “agent” call.

## Why still wrap with a port/factory?

LangChain is the engine; the port is the **steering wheel**:

1. **Tests** — inject a fake `BaseChatModel` without hitting the network  
2. **Config** — one place for model name, temperature, timeout, API key  
3. **Guardrails** — forbid constructing models inside the API process  
4. **Swap** — change OpenAI → Anthropic without rewriting graphs  
5. **Observability** — bind callbacks/tracing centrally  

This is **not** rewriting LangChain. It’s ~one factory module.

## When *not* to use LC/LG

- Tiny, single completion with no tools and you already standardized on one provider SDK **and** accept vendor lock-in in handlers  
- Extreme latency budget where LC abstractions are proven overhead (rare for MVP batch jobs)

For this skill’s MVP→prod path: **default LC + LG**.

## Anti-patterns

- Importing `ChatOpenAI` inside FastAPI routers  
- Rebuilding tool-calling JSON protocol by hand  
- Passing entire PDF bytes through the graph state/queue  
- Logging full prompts that contain customer secrets/PII  
- Unbounded autonomous agents with write-tools in prod without human/job limits  

## Practical policy

| Need | Use |
|---|---|
| One-step summarize/classify | LangChain runnable sequence |
| Multi-step extract + validate + tools | **LangGraph** |
| Provider access | LC chat model via factory |
| Side effects (S3/DB) | Your ports, exposed as LC tools |
