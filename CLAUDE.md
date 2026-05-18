# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## README is a product artifact

README = product front door. Non-technical people read it to decide if caveman worth install. Treat like UI copy.

**Rules for any README change:**

- Readable by non-AI-agent users. If you write "SessionStart hook injects system context," invisible to most — translate it.
- Keep Before/After examples first. That the pitch.
- Install table always complete + accurate. One broken install command costs real user.
- What You Get table must sync with actual code. Feature ships or removed → update table.
- Preserve voice. Caveman speak in README on purpose. "Brain still big." "Cost go down forever." "One rock. That it." — intentional brand. Don't normalize.
- Benchmark numbers from real runs in `benchmarks/` and `evals/`. Never invent or round. Re-run if doubt.
- Adding new agent to install table → add detail block in `<details>` section below.
- Readability check before any README commit: would non-programmer understand + install within 60 seconds?

---

## Project overview

Caveman makes AI coding agents respond in compressed caveman-style prose — cuts ~65-75% output tokens, full technical accuracy. Ships as Claude Code plugin, Codex plugin, Gemini CLI extension, agent rule files for Cursor, Windsurf, Cline, Copilot, 40+ others via `npx skills`.

No build step. No package manager root file. Hooks are plain Node scripts; the compress sub-skill is a Python package run as `python3 -m scripts`.

---

## Common commands

```bash
# Full local verification (mirrors CI). Runs JSON manifest checks, JS/bash syntax
# checks, PowerShell static checks, compress fixture validation, compress CLI
# skip/error paths, and a full Claude hook install→activate→uninstall flow in
# a temp HOME. Requires node + bash + python3.
python3 tests/verify_repo.py

# Hook unit tests (idempotence, statusline reconfig, fresh-install upgrade path)
python3 -m unittest tests/test_hooks.py

# Compress CLI smoke checks
cd caveman-compress && python3 -m scripts <path/to/file.md>
cd caveman-compress && python3 -m scripts ../README.md   # natural-language file
cd caveman-compress && python3 -m scripts ../hooks/install.sh   # detects code, skips

# Regenerate eval snapshot (needs `claude` CLI logged in; costs API tokens)
uv run python evals/llm_run.py
CAVEMAN_EVAL_MODEL=claude-haiku-4-5 uv run python evals/llm_run.py   # cheap model

# Read eval snapshot offline (no API key, used by CI)
uv run --with tiktoken python evals/measure.py

# Regenerate benchmark numbers in README (needs ANTHROPIC_API_KEY in .env.local)
uv run python benchmarks/run.py
```

There is no linter and no test runner config — `tests/verify_repo.py` is the canonical "did I break anything" gate and is what CI runs.

---

## File structure and what owns what

### Single source of truth files — edit only these

| File | What it controls |
|------|-----------------|
| `skills/caveman/SKILL.md` | Caveman behavior: intensity levels, rules, wenyan mode, auto-clarity, persistence. Only file to edit for behavior changes. |
| `rules/caveman-activate.md` | Always-on auto-activation rule body. CI injects into Cursor, Windsurf, Cline, Copilot rule files. Edit here, not agent-specific copies. |
| `skills/caveman-commit/SKILL.md` | Caveman commit message behavior. Fully independent skill. |
| `skills/caveman-review/SKILL.md` | Caveman code review behavior. Fully independent skill. |
| `skills/caveman-help/SKILL.md` | Quick-reference card. One-shot display, not a persistent mode. |
| `caveman-compress/SKILL.md` | Compress sub-skill behavior. Source for both standalone and plugin copies. |
| `caveman-compress/scripts/` | Compress sub-skill implementation (Python). Source for plugin copy. |

### Auto-generated / auto-synced — do not edit directly

Overwritten by CI on push to main when sources change. Edits here lost.

| File | Synced from |
|------|-------------|
| `caveman/SKILL.md` | `skills/caveman/SKILL.md` |
| `plugins/caveman/skills/caveman/SKILL.md` | `skills/caveman/SKILL.md` |
| `.cursor/skills/caveman/SKILL.md` | `skills/caveman/SKILL.md` |
| `.windsurf/skills/caveman/SKILL.md` | `skills/caveman/SKILL.md` |
| `plugins/caveman/skills/compress/SKILL.md` | `caveman-compress/SKILL.md` (with `name:` and path patched for plugin context) |
| `plugins/caveman/skills/compress/scripts/` | `caveman-compress/scripts/` (verbatim copy, `__pycache__` stripped) |
| `caveman.skill` | ZIP of `skills/caveman/` directory |
| `.clinerules/caveman.md` | `rules/caveman-activate.md` |
| `.github/copilot-instructions.md` | `rules/caveman-activate.md` |
| `.cursor/rules/caveman.mdc` | `rules/caveman-activate.md` + Cursor frontmatter (`alwaysApply: true`) |
| `.windsurf/rules/caveman.md` | `rules/caveman-activate.md` + Windsurf frontmatter (`trigger: always_on`) |

---

## CI sync workflow

`.github/workflows/sync-skill.yml` triggers on main push when any of these change:

- `skills/caveman/SKILL.md`
- `rules/caveman-activate.md`
- `caveman-compress/SKILL.md`
- `caveman-compress/scripts/**`

What it does:
1. Copies `skills/caveman/SKILL.md` to all agent-specific SKILL.md locations.
2. Copies `caveman-compress/SKILL.md` → `plugins/caveman/skills/compress/SKILL.md`, then `sed`-patches the `name:` field and the script-path instructions so the plugin copy resolves correctly in its own directory.
3. Copies `caveman-compress/scripts/` → `plugins/caveman/skills/compress/scripts/` verbatim.
4. Rebuilds `caveman.skill` as a ZIP of `skills/caveman/`.
5. Rebuilds agent rule files from `rules/caveman-activate.md`, prepending agent-specific frontmatter.
6. Commits + pushes with `[skip ci]` to avoid loops.

CI bot commits as `github-actions[bot]`. After PR merge, wait for workflow before declaring release complete — branch state will diverge from main once sync runs.

---

## Hook system (Claude Code)

Three hooks in `hooks/`. Communicate via flag file at `~/.claude/.caveman-active`.

```
SessionStart hook ──writes default mode──▶ ~/.claude/.caveman-active ◀──writes mode── UserPromptSubmit hook
                                                       │
                                                    reads
                                                       ▼
                                              caveman-statusline.sh
                                             [CAVEMAN] / [CAVEMAN:ULTRA] / ...
```

### `hooks/caveman-activate.js` — SessionStart hook

Runs once per Claude Code session start. Three things:
1. Resolves default mode via `caveman-config.js`, writes it to `~/.claude/.caveman-active` (creates if missing). If default is `off`, removes the flag file and emits no banner.
2. Emits caveman ruleset as hidden stdout — Claude Code injects SessionStart hook stdout as system context, invisible to user.
3. Checks `~/.claude/settings.json` for statusline config; if missing, appends nudge to offer setup on first interaction.

Silent-fails on all filesystem errors — never blocks session start.

### `hooks/caveman-mode-tracker.js` — UserPromptSubmit hook

Reads JSON from stdin. Checks if prompt starts with `/caveman`. If yes, writes mode to flag file:
- `/caveman` → configured default (see `caveman-config.js`, defaults to `full`)
- `/caveman lite` → `lite`
- `/caveman ultra` → `ultra`
- `/caveman wenyan` or `/caveman wenyan-full` → `wenyan`
- `/caveman wenyan-lite` → `wenyan-lite`
- `/caveman wenyan-ultra` → `wenyan-ultra`
- `/caveman-commit` → `commit`
- `/caveman-review` → `review`
- `/caveman-compress` → `compress`

Detects "stop caveman" or "normal mode" in prompt and deletes flag file. When default mode is `off`, `/caveman` with no argument is a no-op.

### `hooks/caveman-config.js` — Default mode resolver

Shared by both hook scripts. Resolution order:
1. `CAVEMAN_DEFAULT_MODE` environment variable.
2. `defaultMode` field in config file: `$XDG_CONFIG_HOME/caveman/config.json` → `~/.config/caveman/config.json` (Unix) / `%APPDATA%\caveman\config.json` (Windows).
3. `'full'`.

Valid modes: `off`, `lite`, `full`, `ultra`, `wenyan-lite`, `wenyan`, `wenyan-full`, `wenyan-ultra`, `commit`, `review`, `compress`. Anything else is ignored and falls through.

### `hooks/caveman-statusline.sh` — Statusline badge

Reads flag file. Outputs colored badge string for Claude Code statusline:
- `full` or empty → `[CAVEMAN]` (orange)
- anything else → `[CAVEMAN:<MODE_UPPERCASED>]` (orange)

`caveman-statusline.ps1` is the Windows-equivalent. Configured in `~/.claude/settings.json` under `statusLine.command`.

### Hook installation

**Plugin install** — hooks wired automatically by plugin system via `.claude-plugin/plugin.json`.

**Standalone install** — `hooks/install.sh` (macOS/Linux) or `hooks/install.ps1` (Windows) copies hook files into `~/.claude/hooks/` and patches `~/.claude/settings.json` to register SessionStart and UserPromptSubmit hooks plus statusline. Idempotent — re-running prints "Nothing to do". Preserves any existing custom `statusLine`.

**Uninstall** — `hooks/uninstall.sh` / `hooks/uninstall.ps1` removes hook files, removes only the caveman entries from settings.json (leaves unrelated hooks alone), and deletes the flag file.

`tests/verify_repo.py` exercises this full flow against a temp `HOME`; any change to install/uninstall semantics needs to keep that test passing.

---

## Skill system

Skills = Markdown files with YAML frontmatter consumed by Claude Code's skill/plugin system and by `npx skills` for other agents.

### Intensity levels

Defined in `skills/caveman/SKILL.md`. Six levels: `lite`, `full` (default), `ultra`, `wenyan-lite`, `wenyan-full`, `wenyan-ultra`. Plus `off` (deactivated). Persists until changed or session ends.

### Auto-clarity rule

Caveman drops to normal prose for: security warnings, irreversible action confirmations, multi-step sequences where fragment ambiguity risks misread, user confused or repeating question. Resumes after. Defined in skill — preserve in any SKILL.md edit.

### caveman-compress

Sub-skill in `caveman-compress/SKILL.md` with implementation in `caveman-compress/scripts/`. Takes a file path, compresses prose to caveman style, writes to original path, saves backup at `<filename>.original.md`. Validates headings, code blocks, URLs, file paths, commands preserved. Retries up to 2 times on failure with targeted patches only. Requires Python 3.10+.

Pipeline modules:
- `scripts/detect.py` — decide if file is natural-language prose vs. code/config (skip).
- `scripts/compress.py` — orchestrate the Claude call + retries.
- `scripts/validate.py` — structural diff: headings, code blocks, URLs, paths, commands must match.
- `scripts/cli.py` / `scripts/__main__.py` — entrypoint (`python3 -m scripts <path>`).
- `scripts/benchmark.py` — measures token savings across `tests/caveman-compress/*.original.md` fixtures.

Fixtures in `tests/caveman-compress/` are paired `<name>.original.md` (human) + `<name>.md` (compressed). `verify_repo.py` re-runs validation against each pair — if you regenerate a fixture, both files must round-trip cleanly.

### caveman-commit / caveman-review

Independent skills in `skills/caveman-commit/SKILL.md` and `skills/caveman-review/SKILL.md`. Both have own `description` and `name` frontmatter so they load independently. caveman-commit: Conventional Commits, ≤50 char subject. caveman-review: one-line comments in `L<line>: <severity> <problem>. <fix>.` format.

---

## Agent distribution

How caveman reaches each agent type:

| Agent | Mechanism | Auto-activates? |
|-------|-----------|----------------|
| Claude Code | Plugin (hooks + skills) or standalone hooks | Yes — SessionStart hook injects rules |
| Codex | Plugin in `plugins/caveman/` + repo-local `.codex/hooks.json` for dogfooding | Yes — SessionStart hook |
| Gemini CLI | Extension with `GEMINI.md` context file (`gemini-extension.json` manifest) | Yes — context file loads every session |
| Cursor | `.cursor/rules/caveman.mdc` with `alwaysApply: true` | Yes — always-on rule |
| Windsurf | `.windsurf/rules/caveman.md` with `trigger: always_on` | Yes — always-on rule |
| Cline | `.clinerules/caveman.md` (auto-discovered) | Yes — Cline injects all .clinerules files |
| Copilot | `.github/copilot-instructions.md` + `AGENTS.md` | Yes — repo-wide instructions |
| Others | `npx skills add JuliusBrussee/caveman` | No — user must say `/caveman` each session |

`AGENTS.md` is intentionally tiny — just `@`-includes the four canonical SKILL.md files so any agent honoring the AGENTS.md convention picks them up.

For agents without hook systems, the minimal always-on snippet lives in README under "Want it always on?" — keep it consistent with `rules/caveman-activate.md`.

---

## Evals

`evals/` has three-arm harness:
- `__baseline__` — no system prompt
- `__terse__` — `Answer concisely.`
- `<skill>` — `Answer concisely.\n\n{SKILL.md}`

Honest delta = **skill vs terse**, not skill vs baseline. Baseline comparison conflates skill with generic terseness — that cheating. Harness designed to prevent this.

`llm_run.py` calls `claude -p --system-prompt ...` per (prompt, arm), saves to `evals/snapshots/results.json`. `measure.py` reads snapshot offline with tiktoken `o200k_base` (OpenAI BPE — approximates Claude tokenizer, ratios meaningful, absolute numbers approximate).

Add skill: drop `skills/<name>/SKILL.md`. Harness auto-discovers. Add prompt: append line to `evals/prompts/en.txt`.

Snapshots committed to git. CI reads without API calls. Only regenerate when SKILL.md or prompts change.

---

## Benchmarks

`benchmarks/run.py` runs real prompts (`benchmarks/prompts.json`) through the Claude API (not Claude Code CLI), records raw token counts. Results committed as JSON in `benchmarks/results/`. The benchmark table in README is bounded by `<!-- BENCHMARK-TABLE-START -->` / `<!-- BENCHMARK-TABLE-END -->` markers — regenerated by the script when results change.

To reproduce: `uv run python benchmarks/run.py` (needs `ANTHROPIC_API_KEY` in `.env.local`).

---

## Key rules for agents working here

- Edit `skills/caveman/SKILL.md` for behavior changes. Never edit synced copies.
- Edit `rules/caveman-activate.md` for auto-activation rule changes. Never edit agent-specific rule copies.
- Edit `caveman-compress/SKILL.md` and `caveman-compress/scripts/` for compress changes. The `plugins/caveman/skills/compress/` copy is auto-synced and `name:`-patched by CI.
- README most important file for user-facing impact. Optimize for non-technical readers. Preserve caveman voice.
- Benchmark and eval numbers must be real. Never fabricate or estimate.
- CI workflow commits back to main after merge. Account for when checking branch state.
- Hook files must silent-fail on all filesystem errors. Never let hook crash block session start.
- Run `python3 tests/verify_repo.py` before opening a PR that touches hooks, manifests, the compress pipeline, or any synced file.
