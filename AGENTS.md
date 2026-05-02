# Agent instructions

This repository contains the **`cheshire`** skill — a structured set of Markdown files that teach an AI coding agent how to use Cheshire, the fast Clojure JSON/SMILE/CBOR encoding and decoding library built on Jackson.

**Any agent that understands this `AGENTS.md` convention should:**

1. Treat `cheshire/SKILL.md` as the entry point — it contains a decision table pointing to the right reference file for the task.
2. Load reference files on demand based on that table:
   - `encoding.md` — `generate-string`, `generate-stream`, `generate-smile`, `generate-cbor`, opt-map options, pretty printing, date formats, key-fn, `with-writer`/`write`
   - `decoding.md` — `parse-string`, `parse-stream`, lazy `parsed-seq`, keyword keys, `array-coerce-fn`, BigDecimal binding, SMILE/CBOR parsing
   - `custom-encoders.md` — `add-encoder`, `remove-encoder`, `JSONable` protocol, built-in `encode-*` helpers, writing custom `JsonGenerator` code
   - `factory.md` — `make-json-factory`, `default-factory-options`, dynamic factory vars, per-thread binding, common configuration recipes
   - `anti-patterns.md` — common encoding/decoding/factory/custom-encoder mistakes and how to fix them
3. Default to `cheshire.core` for all public API usage; only reach into `cheshire.generate` or `cheshire.factory` when custom encoders or factory configuration are explicitly needed.
4. Prefer `parse-string-strict` / `parse-stream-strict` over `parse-string` / `parse-stream` when the result must be fully realized before the reader/string goes out of scope.
5. Advise creating factory instances once at application startup rather than per request.

This file follows the [agents.md](https://agents.md/) convention and is honored by OpenAI Codex CLI, Cursor, Aider, Zed, Amp, Gemini CLI, Google Jules, Windsurf, Factory, RooCode, and many others.

For Claude Code, the richer native format is `.claude-plugin/` + `cheshire/SKILL.md`.
