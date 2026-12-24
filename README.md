### Hi, I'm David Maultsby

I create AI agents and evaluate them. I do this through my own company ([Noctaire Labs](https://noctairelabs.org)) and use both Claude and local open-weights models. Every agent I release has to beat a no-AI baseline. A single unsafe action is enough to end an agent, even if its evaluation is high.

I create agents by giving instructions to AI coding agents (Claude Code) and then validating the output.

#### Featured

**[support-triage-agent](https://github.com/davmaultsby/support-triage-agent)** | Go, Claude, GraphQL, Postgres<br>
A customer support agent with hard-coded safety: tools only see the sender's own orders. Refunds are drafts that require human approval. Customer text is protected from prompt injection. A 50-ticket eval keeps Claude Opus 5.5 (96% with 0 safety violations) and retires a local 4B model (also 96%, but it followed 2 prompt-injected refund requests).

**Inkbound** | React, Supabase, Claude | retired December 2026<br>
An AI roleplay web app where characters were consistent and retained knowledge over long sessions. Users could select the Claude model for each chat and all model calls were routed through an authenticated server proxy. It was a live open beta. Then it was retired after it served its purpose as a test.

#### Also building (private for now)

- **Aurora**: a local-first assistant app. 3 assistants: 2 on local Qwen models, 1 hosted. Memory graph and nightly review. Voice wake word. Acceptance checks gate each release.
- **Character harness**: a local model roleplays a character in a text world that it doesn't control. Grammar-enforced JSON output. Replayable. Scorecard compared to a simple chatbot.
- **codeindex**: an MCP server for semantic code search, shared by Claude Code and local agents. It cut a local model's time on a real task by over 3x (from 38.5 s to 11.6 s).

#### Tools

Claude API, MCP, Claude Code, Ollama, llama.cpp, Go, Python, TypeScript, React, Postgres, GraphQL, Supabase, Cloudflare, Linux

#### Contact

[noctairelabs.org](https://noctairelabs.org) · [github.com/NoctaireLabs](https://github.com/NoctaireLabs)
