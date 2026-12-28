# Pleb

**Safe by ownership, simple by design, and proved by law.**

Pleb is a self-hosted compiled systems language with ownership and borrowing without GC, test-like `law` specifications independently replayed in **Lean `4.34.0`**, decidable compile-time checking, a single total `err` channel, canonical formatting (`pleb fmt`), a 56-module zero-dependency standard library, and direct native `-O2` binaries.

## Quick Start

**Linux & macOS:**
```sh
curl -fsSL https://raw.githubusercontent.com/pleblang/pleb/main/install.sh | sh
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/pleblang/pleb/main/install.ps1 | iex
```

## Documentation & Agent Context

- **Quickstart (5 min):** https://pleblang.github.io/pleb/docs/quickstart/
- **Online Docs & Package Portal:** https://pleblang.github.io/pleb/
- **Standard Library Reference:** https://pleblang.github.io/pleb/pkg/
- **Laws & Proofs Guide:** https://pleblang.github.io/pleb/docs/laws/
- **LLM Documentation Index:** https://pleblang.github.io/pleb/llms.txt
- **Compact Language Brief (<= 1,500 tokens):** https://pleblang.github.io/pleb/llm/lang-brief.md

## Repositories

| Repository | Purpose |
| --- | --- |
| [`pleblang/pleb`](https://github.com/pleblang/pleb) | Self-hosted compiler, 56-module `std/*`, Lean `4.34.0` + Bend proofs, docs, and package manager |
| [`pleblang/pleb-examples`](https://github.com/pleblang/pleb-examples) | 6 progressive runnable example tracks (incl. Lean `4.34.0` replay CI & `1.34 MB` `FROM scratch` HTTP container) |
| [`pleblang/tree-sitter-pleb`](https://github.com/pleblang/tree-sitter-pleb) | Tree-sitter grammar and editor highlight queries |
| [`pleblang/pleb-vscode`](https://github.com/pleblang/pleb-vscode) | Official extension for VS Code, Cursor, and OpenVSX |
| [`pleblang/pleb-mcp`](https://github.com/pleblang/pleb-mcp) | Official Model Context Protocol (MCP) server and Agent Skill |

## Community

- Questions, ideas, and showcases: [GitHub Discussions](https://github.com/pleblang/pleb/discussions)
- Contributing guide: [`CONTRIBUTING.md`](https://github.com/pleblang/pleb/blob/main/CONTRIBUTING.md)
- Security & soundness reporting: [`SECURITY.md`](https://github.com/pleblang/pleb/blob/main/SECURITY.md)
