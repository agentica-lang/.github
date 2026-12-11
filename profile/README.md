# Agentica

Agentica is a small, statically typed language for AI agents and humans. Every program is checked before it runs, and values never change in place. It stays small on purpose, so people and AI agents can write, read and fix programs with few surprises. Every error has a stable code, a source position and often a hint with the fix.

A front end written in Agentica compiles each program to bytecode, and a C VM runs it. Both ship as one binary, `agentica`.

```ruby
def main() -> Void
  for text in ["4", "8", "x"]
    case text.to_i
      ok(n) -> puts("#{text} doubled is #{n * 2}")
      error(_) -> puts("#{text} is not a number")
    end
  end
end
```

```text
4 doubled is 8
8 doubled is 16
x is not a number
```

## Repositories

| Repository | What it is |
|---|---|
| **Language** | |
| [agentica](https://github.com/agentica-lang/agentica) | The language: compiler, VM, standard library and docs |
| [agentica-micro](https://github.com/agentica-lang/agentica-micro) | A small Rust VM for the same Agentica bytecode, with reference counting instead of a GC; runs under WASI (wasmtime) and in QEMU on a Cortex-M today, boards next (in progress) |
| **Frameworks and libraries** | |
| [bond](https://github.com/agentica-lang/bond) | Web framework in the spirit of Sinatra: router, filters, JSON, forms, cookies, static files and server-sent events ([docs](https://agentica-lang.github.io/bond/)) |
| [agentica-db](https://github.com/agentica-lang/agentica-db) | Database package: one API for PostgreSQL, SQLite and MySQL; native drivers for SQLite and PostgreSQL, the FFI for MySQL |
| [agentica-tui](https://github.com/agentica-lang/agentica-tui) | Terminal UI package: a typed view tree, an Elm-like loop, and key, mouse, paste and resize events, on termbox2 |
| [ml](https://github.com/agentica-lang/ml) | Machine learning in a functional style: tensors on ggml, libtorch or XLA, training with Adam and LoRA, and Qwen3, DistilBERT and Whisper models |
| [packages](https://github.com/agentica-lang/packages) | Small packages, one folder each (installed with `subdir` and a prefixed tag), among them bond-channels, dns, dock, http-client, jobs, pool, prop, telemetry, websocket-client and yaml |
| **Tools** | |
| [agc-lsp](https://github.com/agentica-lang/agc-lsp) | Language server (LSP), written in Agentica |
| [tree-sitter-agentica](https://github.com/agentica-lang/tree-sitter-agentica) | Tree-sitter grammar |
| [agc-tmlanguage](https://github.com/agentica-lang/agc-tmlanguage) | TextMate grammar for syntax highlighting |
| [setup-agentica](https://github.com/agentica-lang/setup-agentica) | GitHub Action that installs a pinned Agentica release in CI; it checks the archive's sha256 and caches it |
| [cchecker](https://github.com/agentica-lang/cchecker) | C checker written in Agentica: gcc `-fanalyzer` and clang-tidy in one command, with a baseline (project rules on clang's AST in progress) |
| [agc-agent](https://github.com/agentica-lang/agc-agent) | Finn, a coding agent harness written in Agentica (TUI, agent loop, extensions) |
| **Applications** | |
| [agentica-llama-server](https://github.com/agentica-lang/agentica-llama-server) | Prototype LLM inference server: Bond in front of llama.cpp through the FFI, with an OpenAI-shaped chat API |
| [agentica-campfire](https://github.com/agentica-lang/agentica-campfire) | Group chat, a port of 37signals' Campfire on Bond, EAG templates and agentica-db (in progress) |
| [agc-kanban](https://github.com/agentica-lang/agc-kanban) | A small shared Kanban board for coding agents, written in Agentica |
| [agc-redis-s](https://github.com/agentica-lang/agc-redis-s) | A Redis-compatible in-memory server written in Agentica (a subset: no persistence, no Lua) |
| **Research** | |
| [agentica-lean](https://github.com/agentica-lang/agentica-lean) | Lean 4 specifications and proofs of Agentica builtins, checked against the real VM with differential tests (in progress) |
| [evals](https://github.com/agentica-lang/evals) | Agent evaluation of Agentica against Python and Go: tasks, harness and results |
| **Sites** | |
| [agentica-lang.github.io](https://github.com/agentica-lang/agentica-lang.github.io) | The agentica-lang.com home page and blog |
| [docs-theme](https://github.com/agentica-lang/docs-theme) | The shared Hugo theme of the agentica-lang sites |

## Links

- [Home page and blog](https://www.agentica-lang.com)
- [Ecosystem](https://www.agentica-lang.com/ecosystem/)
- [Documentation](https://agentica-lang.github.io/agentica/)
- [Install guide](https://agentica-lang.github.io/agentica/getting-started/)
- [Releases](https://github.com/agentica-lang/agentica/releases)
