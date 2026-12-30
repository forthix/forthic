# Forthic

**Wrap. Compose. Verify.**

A small, stack-based, concatenative language designed for composing high-level transformations from left to right—built with Category Theory in mind, proven through hundreds of internal tools, and now engineered as a verifiable substrate for coding agents.

**[forthix.com](https://forthix.com)** · **[Agentic Composition](https://forthix.com/papers/agentic-composition)** · **[Benchmarks](https://forthix.com/benchmarks)** · **[v1.0 Breaking Changes](https://forthix.com/blog/forthic-v1-breaking-changes)** · **[History](HISTORY.md)**

---

## Forthic v1.0 & `forthix` (Canonical Reference)

**[`forthic-rs`](https://github.com/forthix/forthic-rs)** is now the canonical reference implementation of **Forthic v1.0** and ships the **`forthix`** CLI, interactive REPL, Linux `Landlock` runner, and drop-in MCP server.

Forthic v1.0 introduces intentional breaking changes from the v0.x runtimes so that every pipeline can be statically verified before line 1 executes and composed cleanly by both humans and coding agents (read the [v1.0 breaking changes dispatch](https://forthix.com/blog/forthic-v1-breaking-changes) or the full [Forthic v1.0 Spec](https://github.com/forthix/forthic-rs/blob/main/FORTHIC-V1-SPEC.md)).

### Quick Example (Forthic v1.0)

```forthic
# requires: git, github, fs, llm
14 DAYS AGO git.LOG                                    .commits STORE
"forthic/forthic-rs" "open" github.ISSUES              .issues  STORE
.commits LOAD .issues LOAD .label JOIN-BY              .joined  STORE
.joined LOAD "Summarize open risks" llm.ASK "reports/release-brief.md" fs.WRITE
```

### Try `forthix` in 30 Seconds

```bash
# Homebrew (macOS & Linux)
brew install forthix/tap/forthix

# Or build from source (0 unsafe blocks, BSD-2-Clause)
cargo install --git https://github.com/forthix/forthic-rs --tag v1.0.0-alpha.1 --features "cli,sandbox" --bin forthix

# Run the 2-second offline proof (static verification, Landlock exfil block, dry-run)
forthix demo

# Drop into Claude Code, Cursor, or Codex via MCP
claude mcp add forthix -- forthix mcp
```

---

## Runtimes

### Forthic v1.0 (Canonical)

| Runtime | Version | Repository | Highlights |
|---------|---------|------------|------------|
| **Rust** | `v1.0.0-alpha.1` | **[forthic-rs](https://github.com/forthix/forthic-rs)** | Reference v1.0 runtime, `forthix` CLI/REPL/MCP, static capability verifier, Linux `Landlock` sandboxing, 0 `unsafe` blocks |

### Forthic v0.x Runtimes

These host-language runtimes implement the earlier v0.x semantics and will be updated over time to align with the canonical v1.0 specification in `forthic-rs`:

| Runtime | Spec | Repository | Best For |
|---------|------|------------|----------|
| **TypeScript** | v0.x | [forthic-ts](https://github.com/forthix/forthic-ts) | Node.js, browsers, web apps |
| **Python** | v0.x | [forthic-py](https://github.com/forthix/forthic-py) | Data science, ML, analytics |
| **Odin** | v0.x | [forthic-odin](https://github.com/forthix/forthic-odin) | Native systems tools |
| **Go** | v0.x | [forthic-go](https://github.com/forthix/forthic-go) | Services, CLI utilities |
| **Zig** | v0.x | [forthic-zig](https://github.com/forthix/forthic-zig) | Systems programming, utilities |
| **Erlang** | v0.x | [forthic-erl](https://github.com/forthix/forthic-erl) | BEAM / concurrent systems |
| **.NET** | v0.x | [forthic-dotnet](https://github.com/forthix/forthic-dotnet) | Enterprise applications |
| **Java** | v0.x | [forthic-java](https://github.com/forthix/forthic-java) | JVM applications |

---

## Why Forthic v1.0?

1. **Small, composable vocabulary (107 core words):** Eliminates synonym traps and punctuation collisions so both humans and frontier LLMs converge on the same canonical verbs (`GET`/`SET`/`DEL`, `GLUE`, `INDEX-BY`, `JOIN-BY`, `GROUP-BY`, `TO-`/`FROM-`, `TRY`/`UNWRAP`/`FAIL`).
2. **Three-delimiter grammar:** `[ ... ]` arrays, `{ .k v }` records, and `( ... )` statically compiled code blocks with lexical `.vars` capture—no dynamic `eval`, no hidden ambient state.
3. **Compositional safety before line 1:** Static `# requires:` headers and mandatory `module.WORD` prefixes (`fs.READ`, `git.LOG`, `github.ISSUES`, `llm.ASK`) let `forthix verify` compute the exact capability and taint union `V(f g) = V(f) ∪ V(g)` pre-flight and lower it directly into Linux `Landlock`.
4. **Saved words in milliseconds:** Promote any verified workflow into a reusable named word that replays in milliseconds with zero plumbing tokens.

---

## Papers & Documentation

### Forthic v1.0 (Current)
- **[Agentic Composition](https://forthix.com/papers/agentic-composition)** — Why small vocabularies + static verification beat sprawling agent-generated Python
- **[Forthic v1.0 Specification](https://github.com/forthix/forthic-rs/blob/main/FORTHIC-V1-SPEC.md)** — Complete grammar, scoping, capability, and word-contract spec
- **[Standard Library Reference (`WORDS.md`)](https://github.com/forthix/forthic-rs/blob/main/docs/WORDS.md)** — Generated reference for all 107 v1.0 core words
- **[Forthic v1.0 Breaking Changes](https://forthix.com/blog/forthic-v1-breaking-changes)** — Moving from `forthic-ts` v0.x to `forthic-rs` v1.0
- **[Practical Category Theory](https://forthix.com/papers/practical-category-theory)** — The categorical underpinnings behind Forthic *(Forthcoming · Jan 2027)*

### Historical & v0.x Documentation (in this repo)
- **[History](HISTORY.md)** — From LinkedIn (hundreds of internal tools) to open source
- **[Why Forthic?](docs/why-forthic.md)** & **[Core Concepts](docs/core-concepts.md)** — Original philosophy and v0.x guides
- **[Multi-Runtime Overview](docs/multi-runtime/)** — gRPC / WebSocket polyglot runtime architecture (v0.x)

---

## Community & License

- **Website & Contact:** [forthix.com](https://forthix.com) · [forthix.com/contact](https://forthix.com/contact)
- **Issues & PRs:** File runtime-specific issues in [`forthic-rs`](https://github.com/forthix/forthic-rs) (v1.0) or the relevant v0.x runtime repository.
- **License:** BSD-2-Clause — Copyright 2024 LinkedIn Corporation. Copyright 2025–2026 Forthix LLC.
