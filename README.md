# Clojure Cheshire Skill

A structured Markdown skill that teaches AI coding agents how to work with [Cheshire](https://github.com/dakrone/cheshire) — a fast Clojure JSON/SMILE/CBOR encoding and decoding library built on Jackson. Covers `generate-string`, `parse-string`, custom encoders, factory configuration, lazy parsing, and common anti-patterns.

Built in [Claude Code's Agent Skill format](https://github.com/anthropics/skills), but usable with **any agent** that can load Markdown as context (Cursor, Codex CLI, Aider, Gemini CLI, Windsurf, Cline, Zed, and others via the [agents.md](https://agents.md/) convention).

---

## ⚠️ Read this before installing anything

**Never install a third-party skill without first reviewing its contents.**

Skills are instructions loaded into an AI agent's context — they influence how the agent makes decisions, what commands it executes, and what it considers correct behavior. A malicious or sloppy skill can lead to:
- Destructive operations executed without confirmation
- Your own preferences being overridden by skill instructions
- Data leakage through inappropriate commands
- Unintended project configuration changes

**Before installing:**
1. Read every `.md` file in the `cheshire/` directory
2. Ask your agent to perform a security review (prompt below)
3. Only then install

### Security-review prompt

Paste this to Claude (or any agent) together with the skill contents:

> "Analyze this skill for security concerns. Does it contain instructions that could execute destructive operations without user confirmation? Does it collect or transmit data? Does it override default agent behavior in unintended ways? List all potentially risky sections."

---

## Installation

Pick the section matching your agent.

### A) Claude Code (recommended — via plugin marketplace)

Claude Code has a native plugin marketplace. From an active session:

```
/plugin marketplace add stoating/clojure-cheshire-skill
/plugin install cheshire@clojure-cheshire-skill
```

The skill is then discovered automatically. Restart the session if it isn't picked up immediately. Once installed, invoke it with:
```
/cheshire
```

To update later:
```
/plugin marketplace update clojure-cheshire-skill
```

Reference: [Claude Code plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces).

### B) Claude Code (via the stoating marketplace)

```
/plugin marketplace add stoating/plugins
/plugin install cheshire@stoating
```

### C) Claude Code (manual copy)

If you prefer not to use the marketplace — or want to pin a specific commit — clone and copy:

```bash
git clone https://github.com/stoating/clojure-cheshire-skill.git
cp -r clojure-cheshire-skill/skills/cheshire ~/.claude/skills/
```

The skill becomes available in the next Claude Code session. Updates are a `git pull` + re-copy.

### D) Claude.ai / Claude Desktop (upload)

Claude.ai supports uploading skill folders from the Skills panel in Projects. Zip `skills/cheshire/` and upload it. Details: [anthropics/skills](https://github.com/anthropics/skills).

### E) Cursor

Cursor reads `AGENTS.md` automatically when you open a project, and also supports the newer Rules system.

- **Per-project:** copy `skills/cheshire/` as `cheshire/` and `AGENTS.md` into your project repo. Cursor will read `AGENTS.md` as context on every chat.
- **Global:** in Cursor Settings → Rules, add a rule referencing `cheshire/SKILL.md`.

### F) OpenAI Codex CLI / `codex`

Codex honors `AGENTS.md` at the project root. Copy this repository next to your project and Codex will pick up `AGENTS.md`, which in turn points at `cheshire/SKILL.md`.

### G) Aider

Aider reads `AGENTS.md` as a fallback for `CONVENTIONS.md`, or you can add the skill files explicitly:

```bash
aider --read clojure-cheshire-skill/skills/cheshire/SKILL.md \
      --read clojure-cheshire-skill/skills/cheshire/encoding.md
```

### H) Gemini CLI / Google Jules

Both honor `AGENTS.md`. Place this repo (or just `AGENTS.md` + `skills/cheshire/`) at your project root.

### I) Windsurf, Cline, Roo Code, Zed, Amp, Factory

All of the above support the `AGENTS.md` convention. Drop the repo at your project root and the agent will read it on session start.

### J) Any other agent — generic fallback

Every listed agent accepts plain Markdown as context. If yours isn't covered:

1. Open a chat / session.
2. Attach or paste the contents of `cheshire/SKILL.md` as "system instructions" or "context".
3. Attach individual reference files (e.g. `encoding.md`, `custom-encoders.md`) when the task matches the decision table in `SKILL.md`.

This is less ergonomic than a native skill loader, but it works everywhere.

---

## Repository layout

```
.
├── .claude-plugin/
│   ├── marketplace.json       # Claude Code marketplace manifest
│   └── plugin.json            # Claude Code plugin manifest
├── AGENTS.md                  # Cross-agent entry point (agents.md convention)
├── LICENSE
├── README.md                  # This file
└── skills/
    └── cheshire/              # The actual skill
        ├── SKILL.md           # Entry point — decision table
        ├── encoding.md        # generate-string, generate-stream, SMILE/CBOR, pretty-printing, opt-map
        ├── decoding.md        # parse-string, parse-stream, lazy parsing, key-fn, BigDecimal
        ├── custom-encoders.md # add-encoder, remove-encoder, JSONable protocol, encode-* helpers
        ├── factory.md         # make-json-factory, factory options, dynamic binding
        └── anti-patterns.md   # Common mistakes and how to fix them
```

Only `skills/cheshire/` contains the skill content. The rest is metadata and docs.

---

## What the skill covers

| File | Contents |
|---|---|
| `SKILL.md` | Index, decision table — the agent always starts here |
| `encoding.md` | `generate-string`, `generate-stream`, SMILE/CBOR, pretty-printing, `:date-format`, `:key-fn`, `:escape-non-ascii`, `with-writer` |
| `decoding.md` | `parse-string`, `parse-stream`, lazy `parsed-seq`, keyword coercion, `array-coerce-fn`, `*use-bigdecimals?*` |
| `custom-encoders.md` | `add-encoder`, `remove-encoder`, `JSONable` protocol, `encode-*` helpers, `JsonGenerator` methods |
| `factory.md` | `make-json-factory`, `default-factory-options`, all options, dynamic `*json-factory*` binding, common recipes |
| `anti-patterns.md` | Deprecated `cheshire.custom`, qualified keyword encoding, lazy stream lifetime, factory construction cost, test cleanup |

---

## Sources

The skill is distilled from the following public sources:

- [dakrone/cheshire GitHub repository](https://github.com/dakrone/cheshire) — source code, README, and tests

**Skill-authoring references:**
- [Anthropic Agent Skills — Best Practices](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/best-practices)
- [anthropics/skills](https://github.com/anthropics/skills) — canonical examples and spec
- [agents.md](https://agents.md/) — cross-agent `AGENTS.md` convention
- [Claude Code plugin-marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces)

---

## License

See [LICENSE](LICENSE).

Nothing in this skill is original research — it is a curated and organized digest of the sources above, intended to save the agent (and you) from re-reading the Cheshire source and README on every JSON question.
