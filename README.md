# Codex Adversarial Review

[![Version](https://img.shields.io/badge/Version-v1.1.1-brightgreen.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Antigravity](https://img.shields.io/badge/Antigravity-2.0-orange.svg)](#requirements)
[![Type](https://img.shields.io/badge/Type-Standalone_Skill-green.svg)](#installation)
[![Sandbox](https://img.shields.io/badge/Sandbox-Read--Only-informational.svg)](#security-and-privacy)

Codex Adversarial Review is a standalone skill for Google Antigravity 2.0 (AGY 2.0) — and any AI coding agent that supports the `SKILL.md` convention — that summons the official OpenAI Codex CLI (`codex exec`) in `--sandbox read-only` mode as an independent adversarial reviewer.

Instead of letting a single model grade its own homework, this skill enforces a structured, verifiable 1-to-2-round cross-review with focused review modes (`plan`, `diff`, `security`, `debug`), severity tagging (`[Blocker]` / `[Risk]` / `[Nit]`), and scope-aware smart diff handling for large changes.

This started as a personal workflow for getting an honest second opinion without leaving Antigravity 2.0. It is published under the MIT License for anyone who wants to use or adapt it.

## How it works

```mermaid
flowchart TD
    A["Primary Agent packages context (mode, redacted diff/stat)"] --> B["Round 1: codex exec --sandbox read-only"]
    B --> C{"Verify model, effort, session id & cross-check"}
    C -- "CLI error / timeout" --> X["Stop & report exact error (never fabricate)"]
    C -- "Agreed or Nit-only" --> E["Severity-ranked 1-screen report"]
    C -- "Real technical disagreement" --> D["Round 2: codex exec ... resume <session_id>"]
    D --> V{"Verify R2 ok & session id matches R1"}
    V -- "Error / session mismatch" --> X
    V -- "Verified" --> E
```

### Core Guardrails
- **Strict Read-Only Sandbox:** Always runs with `--sandbox read-only`. Codex inspects files and diffs but never modifies your workspace.
- **No Fabrication / No Impersonation:** If Codex CLI fails (rate limit, expired login, non-zero exit code), the agent stops and reports the exact error instead of simulating a critique.
- **Verified Execution & Session Integrity:** Every report prints the real `model`, `reasoning effort`, and `session id` parsed from Codex CLI output (or `unverified` if missing). Round 2 refuses to run without a verified Round 1 `session id` and aborts if the resumed `session id` mismatches.
- **Hard 2-Round Cap:** Prevents infinite agent-to-agent debate loops. Round 2 resumes the exact Round 1 thread (preserving `-C` workspace and `-m` model when used) only when there is a real technical disagreement.
- **Cross-Platform Shell Safety:** Pipes UTF-8 prompt files via stdin (`-`) to avoid quoting or command-length limits, uses `codex.cmd` on Windows PowerShell (bypassing `.ps1` execution policy issues), and cleans stale output files strictly (`Test-Path -LiteralPath` + `Remove-Item -ErrorAction Stop` on PowerShell; `rm -f` on Bash/Zsh).

## Example Output

```markdown
**Codex verified:** `gpt-5.4` | **Effort:** `high` | **Session:** `0196f8a2-...` | **Mode:** `diff` | **Rounds:** `2`

- **Agreed:**
  - `[Blocker]` `src/auth/refresh.ts:48` has a race condition when two concurrent requests refresh the same token; add an in-flight promise lock.
  - `[Risk]` Dropping the redundant retry wrapper in `src/api/client.ts:112` simplifies error handling and avoids double-retrying non-idempotent POSTs.
- **Disagreements:**
  - **`[Risk]` Cache TTL:** Keep 5-minute TTL to match upstream token expiry vs. Codex prefers 60-second TTL for faster revocation visibility.
- **Next Action:** Confirm whether to keep the 5-minute TTL or switch to 60 seconds, then I will apply the `refresh.ts` lock fix.
```

## Requirements

This repository provides **the skill instructions only** — you bring your own OpenAI Codex CLI installation and authentication:

- **Google Antigravity 2.0 (AGY 2.0)** (or another coding agent that loads `SKILL.md` skills).
- **OpenAI Codex CLI** installed globally via Node.js/npm:

```bash
npm install -g @openai/codex
```

- **Local Codex authentication** configured on your machine (ChatGPT Plus/Pro login or your own OpenAI API key):

```bash
codex login
```

Verify that Codex CLI works before using the skill:

```bash
codex --version
```

## Installation

No build step or `npm install` inside the skill folder is required. Clone the repository directly into your Antigravity skills directory:

**Windows (PowerShell):**

```powershell
git clone https://github.com/atinasinf/codex-adversarial-review.git "$HOME\.gemini\config\skills\codex-adversarial-review"
```

**macOS and Linux:**

```bash
git clone https://github.com/atinasinf/codex-adversarial-review.git ~/.gemini/config/skills/codex-adversarial-review
```

Restart or open a new conversation in Antigravity 2.0, and the `codex-adversarial-review` skill will be automatically discovered.

## Usage

Trigger the skill naturally in conversation or invoke it directly with `/codex-adversarial-review`. The agent automatically selects the closest **Review Mode** (or honors the mode you specify, falling back to `general`):

| Mode | Focus | Example prompt |
| --- | --- | --- |
| `plan` | Assumptions, hidden coupling, rollback gaps, over-engineering | *"Review this implementation plan with Codex before we start coding."* |
| `diff` | Regressions, invariants, concurrency/state bugs, missing tests | *"Run an adversarial cross-check on my current `git diff` using Codex."* |
| `security` | Auth/authz flaws, injection, secret/PII leaks, unsafe defaults | *"`/codex-adversarial-review` security check on `src/auth/`."* |
| `debug` | Competing root causes, unverified assumptions, falsifying checks | *"Debate this root-cause diagnosis with Codex in debug mode."* |

- **Severity-first output:** Codex tags findings as `[Blocker]`, `[Risk]`, or `[Nit]`. The final 1-screen report leads with `[Blocker]` and `[Risk]` and omits trivial style nits.
- **Smart Diff Scoping (range-aware):** Small diffs (<= ~200 lines) are inlined directly; large diffs send `git diff <scope> --stat` (preserving the exact unstaged, `--staged`, `<base>..HEAD`, or `<commit>` range) plus changed file paths and the exact read-only Git command so Codex inspects only what it needs inside `--sandbox read-only`.
- **Custom model:** Mention a specific Codex model explicitly in your prompt (otherwise `-m` is omitted and your Codex CLI default is used).

## Security and Privacy

- **Zero bundled credentials:** This repository contains no API keys, tokens, `.env` files, personal paths, or private configuration.
- **Your own auth & billing:** Codex runs locally using your own `codex login` session or environment credentials.
- **Read-only execution:** Every Codex invocation enforces `--sandbox read-only`, ensuring the reviewer cannot alter files or run destructive mutations.
- **Prompt redaction hygiene:** Because `--sandbox read-only` blocks workspace writes but does not scrub prompt payloads, the skill requires redacting secrets, tokens, `.env` values, and sensitive PII before sending diffs or context to Codex.
- **Local scratch files only:** Prompt and response files (`codex_r1_prompt.md`, `codex_r1_out.md`) are written to your conversation's local scratch directory and are excluded by `.gitignore`.

## Known Limitations

- Requires an active, authenticated local `@openai/codex` CLI and available quota/rate limits on your OpenAI account.
- Capped at 2 debate rounds by default to keep latency and token cost predictable (you can explicitly ask for more rounds in your prompt).
- On Windows PowerShell, the skill intentionally invokes `codex.cmd` rather than `codex` to avoid PowerShell script execution policy blocks on `.ps1` shims.

## Changelog

- **v1.1.1:** Hardened Smart Diff Scoping with explicit Git ranges (`--staged`, `<base>..HEAD`, `<commit>`), preserved `-C`/`-m` across Round 2 `resume`, enforced strict abort on missing/mismatched `session id`, tightened PowerShell stale-output cleanup (`Test-Path` + `-ErrorAction Stop`), and added pre-prompt secret/PII redaction guidance.
- **v1.1.0:** Added 4 contextual Review Modes (`plan`, `diff`, `security`, `debug`), severity tagging (`[Blocker]` / `[Risk]` / `[Nit]`), and Smart Diff Scoping.
- **v1.0.0:** Initial standalone release with read-only sandbox, anti-fabrication guardrails, verified metadata, 2-round cap, and cross-platform UTF-8 stdin piping.

## License

MIT License. See [LICENSE](LICENSE) for details.
