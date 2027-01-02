# Pleb

Pleb is a self-hosted compiled systems language with ownership and borrowing without GC, test-like `law` specifications independently replayed in **Lean `4.34.0`**, decidable compile-time checking, a single total `err` channel, canonical formatting (`pleb fmt`), a 59-module bundled standard library (326 Lean-replayed laws), and direct native ELF64/PE32+ emission with no LLVM, C compiler, or external linker. v0.9 Tier 1 targets are Linux x86-64 and Windows x86-64; macOS Tier 1 and deterministic IR VM optimizations are landing in v0.9.x before v1.0 (Linux ARM64 Tier 1 and unboxed containers).

## Quick Start

**Try in Browser:** https://play.pleblang.org

**Linux & macOS:**
```sh
curl -fsSL https://pleblang.org/install.sh | sh
```

**Windows (PowerShell):**
```powershell
irm https://pleblang.org/install.ps1 | iex
```

## Documentation & Agent Context

- **Interactive Playground:** https://play.pleblang.org
- **Online Docs & Package Portal:** https://pleblang.org/
- **Quickstart (5 min):** https://pleblang.org/docs/quickstart/
- **Standard Library Reference:** https://pleblang.org/pkg/
- **Laws Guide:** https://pleblang.org/docs/laws/
- **LLM Documentation Index:** https://pleblang.org/llms.txt
- **Compact Language Brief (<= 1,500 tokens):** https://pleblang.org/llm/lang-brief.md

## Repositories

| Repository | Purpose |
| --- | --- |
| [`pleblang/pleb`](https://github.com/pleblang/pleb) | Self-hosted compiler, 59-module `std/*`, Lean `4.34.0` + Bend proofs, docs, and package manager |
| [`pleblang/pleb-examples`](https://github.com/pleblang/pleb-examples) | 6 progressive runnable example tracks (incl. Lean `4.34.0` replay CI & `1.34 MB` `FROM scratch` HTTP container) |
| [`pleblang/tree-sitter-pleb`](https://github.com/pleblang/tree-sitter-pleb) | Tree-sitter grammar and editor highlight queries |
| [`pleblang/pleb-vscode`](https://github.com/pleblang/pleb-vscode) | Official extension for VS Code, Cursor, and OpenVSX |
| [`pleblang/pleb-mcp`](https://github.com/pleblang/pleb-mcp) | Official Model Context Protocol (MCP) server and Agent Skill |

## Community

- Questions, ideas, and showcases: [GitHub Discussions](https://github.com/pleblang/pleb/discussions)
- Contributing guide: [`CONTRIBUTING.md`](https://github.com/pleblang/pleb/blob/main/CONTRIBUTING.md)
- Security & soundness reporting: [`SECURITY.md`](https://github.com/pleblang/pleb/blob/main/SECURITY.md)
