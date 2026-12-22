# Vimallnath Kathirasan

Agentic AI engineer. I design and build multi-agent systems on Claude: tool calling, human-in-the-loop approvals, guardrails that check every figure the model writes, evals and MCP servers. Before this I was a strategy consultant at PwC Strategy& and EY. I run [Akal AI Solutions](https://akalaisolutions.com), a software and AI studio based in Kuala Lumpur, Malaysia (UTC+8).

Open to remote roles worldwide, as a contractor or through an employer of record.

## What I build

- Multi-agent systems. In Akal's procurement product (on demo data), four Claude agents use tool calling to draft restock requests, supplier picks and purchase orders, and people approve them in an inbox with an audit log.
- Guardrails for model output. The model cites figures as placeholder tokens, code swaps in the real numbers, and any number the model didn't read or calculate is rejected.
- MCP servers and MCP Apps: read-only tools and an interactive chart, so people can query their forecasts directly inside Claude.
- Native macOS tools in Swift, including on-device speech-to-text with whisper.cpp.

## Public work

| Project | What it is |
|---|---|
| [bisik-dictation](https://github.com/vimall22/bisik-dictation) | Hold-to-talk dictation for macOS in Swift: on-device whisper.cpp on Apple Metal, optional Claude cleanup with your own key, and meeting notes. 367 tests, with the design spec and build plans in the repo. |
| [fact-tokens](https://github.com/vimall22/fact-tokens) | A TypeScript guardrail that stops LLMs from inventing numbers: the model cites figures as tokens, and the checker fills them from your facts and rejects any number written outside a token. English, Malay and Chinese; 372 tests. |
| [cafe-forecast-mcp](https://github.com/vimall22/cafe-forecast-mcp) | A read-only MCP server with an interactive forecast chart (an MCP App), on an invented coffee chain. It's live: add `https://cafe-forecast-mcp.vercel.app/mcp` to Claude as a custom connector and ask which shops will run tight this week. |
| [agent-approval-desk](https://github.com/vimall22/agent-approval-desk) | Four Claude agents process invoices for an invented distributor, and nothing is paid without a human approving it in a CLI inbox. Strict tool schemas, a three-way match, a hash-chained audit log, a prompt-injection demo and 231 tests, with evals that replay recorded Claude responses so they run with no API key. |
| [sql-guard](https://github.com/vimall22/sql-guard) | A read-only guard for model-written SQL, built on sqlglot: it allows one SELECT over allowlisted tables, columns and functions, caps rows, and fails closed. SQLite, PostgreSQL and MySQL; 568 adversarial eval cases and 104 tests. |
| [blackcap](https://github.com/vimall22/blackcap) | A macOS notch app in Swift and SwiftUI. Downloads, install guide and signed updates. |

## Shipped to production

- Gold-savings apps for a Malaysian jewelry group: iOS, Android and web, plus an admin portal. Launched on the App Store and Google Play in August and September 2026. [Case study](https://akalaisolutions.com/case-studies/gold-savings-app)
- Delivered the same group's procurement system across its three brands. The client now runs it in-house. [Case study](https://akalaisolutions.com/case-studies/jewelry-restocking)
- Delivered an operations platform for an event-equipment supplier: job planning, crew and equipment allocation, quotes.

Product demos: [akalaisolutions.com/products](https://akalaisolutions.com/products)

## How I work

I wrote 62 shared agent skills and playbooks that Claude Code, Codex and Gemini use on every project: spec, tests, evals, cross-model review and handoff. I run parallel agent builds in git worktrees.

My client work lives in private repos, so this page shows the public pieces. I'm happy to walk through the architecture and a demo on a call.

[LinkedIn](https://www.linkedin.com/in/vimallnath-kathirasan) · [akalaisolutions.com](https://akalaisolutions.com)
