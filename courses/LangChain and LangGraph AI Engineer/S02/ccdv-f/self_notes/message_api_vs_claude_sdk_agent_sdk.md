Here's how the three line up. The key thing to understand first: the **Messages API** is the raw HTTP endpoint, the **Client SDK** is a thin language wrapper around that endpoint, and the **Agent SDK** is a higher-level library that sits on top and runs the agent loop for you.

| | Messages API | Client SDK | Agent SDK |
|---|---|---|---|
| **What it is** | The raw REST endpoint (`POST /v1/messages`) | Idiomatic language wrapper around the Messages API (`anthropic`, `@anthropic-ai/sdk`) | Higher-level library that packages the full agent loop (`claude-agent-sdk`, `@anthropic-ai/claude-agent-sdk`) |
| **Abstraction level** | Lowest — plain HTTP | Low — one call ≈ one API request | High — one call can run many turns |
| **Who runs the agent loop** | You (hand-written) | You (hand-written) | The SDK, inside your process |
| **Tool use** | You define JSON schemas and execute every tool call yourself | Same, plus helpers (`toolRunner`, schema validation) | Ships with built-in tools (file ops, bash, code search, web) you don't have to implement |
| **How you call it** | `curl` / any HTTP client | `client.messages.create(...)` | `query(prompt=..., options=...)` — streams messages as Claude works |
| **State / sessions / subagents** | You manage conversation state manually | You manage it manually | Managed: sessions, context compaction, subagents, hooks, MCP, permissions |
| **Request shape** | Send messages → get one response, then stop | Send messages → get one response, then stop | Give a goal → it observes, acts, and iterates until done |
| **Languages** | Any (it's HTTP) | Python, TypeScript, C#, Go, Java, PHP, Ruby | Python and TypeScript only |
| **Best when** | You want full control or a non-supported language | You want full control with type safety, retries, streaming handled | You want Claude Code–style autonomous behavior fast |
| **Relationship** | The foundation | Convenience layer over the Messages API | Built on top of the Messages API (calls it underneath) |

A useful mental model: the Messages API / Client SDK is **"a function that returns a value"** — you own orchestration, retries, and when to stop. The Agent SDK is **"a process that runs until a goal is reached"** — it's literally the runtime behind Claude Code, exposed as a library.

Rule of thumb: if your tool surface is small (under ~10 tools) and well understood, the Client SDK gives you full control. If you want an agent that behaves like Claude Code without writing the loop, reach for the Agent SDK.

One note on naming: the Agent SDK was previously called the **Claude Code SDK** (package `@anthropic-ai/claude-code` / `claude-code-sdk`) and was renamed in late 2025 — old tutorials importing those package names are out of date.

(There's also a fourth tier, **Claude Managed Agents**, where Anthropic hosts the entire runtime — happy to add it to the table if you want the full stack.)