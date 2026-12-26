<p align="center">
  <a href="https://fulcrel.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://fulcrel.com/brand/fulcrel-logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://fulcrel.com/brand/fulcrel-logo-light.svg" />
      <img alt="Fulcrel" src="https://fulcrel.com/brand/fulcrel-logo-light.svg" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  <strong>With AI as the fulcrum, unlock greater value.</strong><br/>
  <a href="https://fulcrel.com">fulcrel.com</a>
</p>

---

## Open-Source Projects

| Project | What It Does | Core Design | License |
|---|---|---|---|
| [**Breso**](https://github.com/fulcrel/breso) | Pure-Rust native GPU control room for running parallel CLI coding agents (Claude Code, Codex, Gemini CLI, OpenCode, Cursor CLI, etc.) side by side. | ~8 MB Rust + GPUI + `alacritty_terminal`, zero Electron, zero-server Remote SSH, mobile QR PWA control, hot-switch proxy router, zero telemetry | MIT |
| [**Vettia**](https://github.com/fulcrel/vettia) | Self-hosted AI-era technical screening platform. Candidates build 60-minute open-ended prototypes in their own IDE &amp; AI tools; interviewers get structured **40/40/20** evaluation reports. | Node.js 22 built-in SQLite (WAL), zero external DB, dual-track recording, multi-LLM gateway | Apache-2.0 |
| [**Pacer**](https://github.com/fulcrel/pacer) | Self-hosted autonomous AI teammate for team chat &amp; meetings — tracks personal &amp; team matters, catches silent stalls, and distills governed team knowledge. | Single-process Node.js 22 + SQLite (WAL), zero-IM-SDK core, WebSocket long-connection, scoped MCP &amp; REST gateway | Apache-2.0 |
| [**Mindskill**](https://github.com/fulcrel/mindskill) | Auditable, testable persona compiler for AI agents — distill verified writings, transcripts, notes, and chats into portable Agent Skills. | Zero runtime dependencies, attribution filtering, deterministic &amp; LLM-as-Judge eval | MIT |
| [**Tenon**](https://github.com/fulcrel/tenon) | Local-first desktop workspace for long-form fiction with a 46-stage planning workflow, hard review gates, and layered summary memory. | Local SQLite + Ollama local-only privacy mode by default, optional Claude / Codex CLI &amp; Anthropic API | AGPL-3.0-only |

## Engineering Principles

- **Local-First &amp; Self-Hostable**: Minimal external dependencies and 30-second startup so teams own their data, privacy, and workflows.
- **Auditable Over Black-Box**: Deterministic guardrails, explicit evidence citations, and honest confidence boundaries instead of opaque AI scores.
- **Model-Agnostic**: Works with OpenAI-compatible gateways (vLLM, Ollama, DeepSeek, Bailian, OpenRouter), Anthropic, and Gemini — never locked into a single vendor.
