Backend and AI agent engineer focused on multi-agent orchestration, crash-safe CLI/MCP tooling, and stateful backend systems.

Writing: **[async23.com](https://async23.com/)**

### Selected Systems & Tooling

- **[aipane](https://github.com/Async23/aipane)** — Terminal orchestration and recovery runtime across 7 coding-agent CLIs: evidence-backed activity detection, SHA-256 sealed restart plans with single-writer guards, atomic release rollback, zero-index cross-agent transcript search, and standalone Agent Skills.
- **[read-my-chatgpt](https://github.com/Async23/read-my-chatgpt)** — Local read-only MCP bridge for ChatGPT web history (published on npm): lightweight `stdio` connectors spawn a shared loopback daemon on demand with idle auto-exit, SHA-256 binary verification, and multi-client setup.
- **[codex-changes](https://github.com/Async23/codex-changes)** — File-first terminal UI in Go for inspecting OpenAI Codex edit timelines and word-level diffs outside Git repositories, including a zero-dependency `--demo` mode.
- **[mermaid-ai-links](https://github.com/Async23/mermaid-ai-links)** — Local macOS bridge exposing a single core over CLI, signed loopback HTTP, and MCP to sync Markdown Mermaid blocks via single-target Chrome CDP with transient-fault retry (with C4 architecture docs).

### Selected Engineering Essays (zh)

- **[Why Expensive Async Parsing Pipelines Should Not Bind to Page Containers](https://async23.com/articles/orthogonal-dimensions-of-domain-modeling/)** — Entity boundaries, minimal determinant sets, content-addressed memoization, early cutoff, and terminal retry states.
- **[Two Time Windows of Deduplication: In-Flight Coordination and Result Replay](https://async23.com/articles/duplicate-work-time-windows/)** — Single-DB in-place idempotency vs. cross-boundary two-phase state machines, lease recovery, and downstream reconciliation.
- **[Three-Pane Debugging Postmortem: Depth Trade-Offs and Static/Dynamic Verification](https://async23.com/articles/orthogonal-dimensions-of-multi-agent-verification/)** — Combining static source inspection with live PTY/JSON-RPC probes while avoiding homogeneous common-mode failures.
- **[Sycophantic Overfitting in Long Contexts and Calibrated Adversarial Prompting](https://async23.com/articles/sycophantic-overfitting-and-adversarial-prompting/)** — Controlled zero-context evaluations across Codex and Gemini on single-session blind spots and false-positive critique.

---

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/stats-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/stats-light.svg"
  />
  <img
    alt="Async23 active languages and recent releases"
    src="https://raw.githubusercontent.com/Async23/Async23/output/stats-light.svg"
    width="100%"
  />
</picture>

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/snake-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/Async23/Async23/output/snake-light.svg"
  />
  <img
    alt="Async23 contribution grid snake animation"
    src="https://raw.githubusercontent.com/Async23/Async23/output/snake-light.svg"
    width="100%"
  />
</picture>
