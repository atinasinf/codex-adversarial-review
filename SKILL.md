---
name: codex-adversarial-review
description: Summon OpenAI Codex CLI (read-only) to adversarially critique, cross-check, or debate any plan, code change, git diff, security check, bug, architecture decision, or draft. Use whenever the user asks to call Codex, debate with Codex/ChatGPT, cross-review, get an adversarial second opinion from Codex, or invokes /codex-adversarial-review.
---

# Codex Adversarial Review (Second Opinion)

Use OpenAI Codex CLI (`codex exec`) as an independent adversarial reviewer at any stage: brainstorming, planning, architecture, security review, debugging, code review (`git diff`), refactoring, or technical writing.

## Rules (Non-Negotiable)

1. **Read-only only:** Always pass `--sandbox read-only`. Codex must never edit files.
2. **Never impersonate Codex:** If Codex CLI fails (exit code != 0, invalid model, rate limit, expired `codex login`, timeout), report the exact error to the user and stop. Never fabricate a Codex critique.
3. **Always verify the actual model, effort, and session:** Read the `model:`, `reasoning effort:`, and `session id:` lines printed in `codex exec` output (across stdout/stderr) and display them at the top of your reply. If any field is missing, report `unverified` — never guess. Do not run Round 2 without a verified Round 1 `session id:`. On Round 2, if `session id:` is missing or differs from Round 1, stop immediately and report the session verification error — never merge results from a mismatched thread.
4. **Hard round cap:** Default maximum is **2 rounds** (unless the user explicitly requests another number). Stop after Round 1 if you agree with Codex or have no substantive rebuttal.
5. **Shell & encoding safety:**
   - **Windows (PowerShell):** Always call `codex.cmd` (not `codex`, because PowerShell execution policy may block `.ps1` shims). Delete any existing `-o` output file with `Test-Path -LiteralPath` + `Remove-Item -LiteralPath ... -ErrorAction Stop` (never hide delete/permission errors with `SilentlyContinue`).
   - **macOS / Linux:** Call `codex` and clean stale output with `rm -f` before running.
   - Always write prompts to a UTF-8 file in the conversation scratch directory and pipe via stdin into `-` (avoids quoting/length issues; passing `-` tells `codex exec` to read stdin until EOF), and check the exit code so a failed run never reads stale output.

## Workflow

### Step 1: Package Context (Round 1)
Pick the closest **Review Mode** (or honor the user's explicit mode) and write a concise UTF-8 prompt file at `<Artifact Directory Path>/scratch/codex_r1_prompt.md`:

- **Review Mode:**
  - `plan`: Challenge assumptions, hidden coupling, missing edge cases, migration/rollback gaps, and over-engineering; suggest simpler alternatives.
  - `diff`: Catch regressions, broken invariants, concurrency/state bugs, unhandled error paths, and missing tests; cite exact `file:line`.
  - `security`: Hunt for auth/authz flaws, injection, secret/PII leakage, path traversal/SSRF, unsafe defaults, and permission-boundary gaps.
  - `debug`: Challenge the root-cause hypothesis, propose competing hypotheses, flag unverified assumptions, and suggest the fastest falsifying check.
  - `general` *(fallback)*: Broad adversarial review for drafts, brainstorming, or mixed topics.
- **Goal / Stage:** What we are deciding, planning, debugging, or reviewing.
- **Current Proposal / Stance & Smart Diff Scoping:**
  - Keep context tight and **redact secrets/PII first** (`--sandbox read-only` blocks workspace writes, not sending tokens, `.env` values, or PII in prompts).
  - **Explicit Git range:** Always match the user's actual target — unstaged (`git diff`), staged (`git diff --staged`), commit/branch range (`git diff <base>..HEAD`, `git show <commit>`), or explicit file paths. Never rely on bare `git diff --stat` for staged or committed changes.
  - **Small diff (<= ~200 lines):** Inline the scoped diff directly.
  - **Large diff (> ~200 lines or many files):** Do **not** paste the full diff. Send only `git diff <scope> --stat`, the changed file paths, and the exact read-only Git diff range/command + focus areas for Codex to inspect, then pass `-C "<workspace_dir>"` in Step 2 so Codex reads only the needed files under `--sandbox read-only`.
- **Review Instructions:**
  > Act as a strict, concise adversarial reviewer in `[mode]` mode. Do not flatter. Tag every finding with `[Blocker]` (must fix: bug, breakage, security flaw, broken assumption), `[Risk]` (edge case, fragility, perf/maintainability trap), or `[Nit]` (minor style/wording). Prioritize `[Blocker]` and `[Risk]` first; skip trivial style nits unless impactful. For code claims, cite exact `file:line`. Reply in the same language as the user. Keep it structured and brief.

### Step 2: Run Codex (Round 1)

**Windows (PowerShell):**
```powershell
$OutputEncoding = [Text.UTF8Encoding]::new($false); $out = "<Artifact Directory Path>/scratch/codex_r1_out.md"; if (Test-Path -LiteralPath $out) { Remove-Item -LiteralPath $out -ErrorAction Stop }; Get-Content -Raw -Encoding UTF8 "<Artifact Directory Path>/scratch/codex_r1_prompt.md" | codex.cmd exec --sandbox read-only --skip-git-repo-check --color never -o $out -; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

**macOS / Linux (Bash/Zsh):**
```bash
rm -f "<Artifact Directory Path>/scratch/codex_r1_out.md" && codex exec --sandbox read-only --skip-git-repo-check --color never -o "<Artifact Directory Path>/scratch/codex_r1_out.md" - < "<Artifact Directory Path>/scratch/codex_r1_prompt.md"
```

- Add `-C "<workspace_dir>"` when working inside a project workspace (required for Smart Diff Scoping so Codex can read changed files).
- Add `-m "<model_name>"` **only** when the user explicitly specified a model. Otherwise omit `-m` to use Codex's configured default.
- Read `model:`, `reasoning effort:`, and `session id:` from the command output (stdout/stderr), and verify `<Artifact Directory Path>/scratch/codex_r1_out.md` exists and is non-empty before reading it.

### Step 3: Verify & Optional Rebuttal (Round 2)
- Cross-check every Codex claim against the actual code/facts.
- **If you agree (or Codex only raised `[Nit]` / minor style items):** Stop here (1 round).
- **If there is a genuine technical disagreement:** First verify Round 1 printed a valid `session id:` (if missing, stop and report the verification failure). Write a short rebuttal to `<Artifact Directory Path>/scratch/codex_r2_prompt.md` with concrete evidence (`file:line` or constraints) and resume the same Codex thread (`exec` flags — including the same `-C "<workspace_dir>"` and `-m "<model_name>"` if used in Round 1 — must come **before** `resume`):

**Windows (PowerShell):**
```powershell
$OutputEncoding = [Text.UTF8Encoding]::new($false); $out = "<Artifact Directory Path>/scratch/codex_r2_out.md"; if (Test-Path -LiteralPath $out) { Remove-Item -LiteralPath $out -ErrorAction Stop }; Get-Content -Raw -Encoding UTF8 "<Artifact Directory Path>/scratch/codex_r2_prompt.md" | codex.cmd exec --sandbox read-only --skip-git-repo-check --color never resume <session_id> -o $out -; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

**macOS / Linux (Bash/Zsh):**
```bash
rm -f "<Artifact Directory Path>/scratch/codex_r2_out.md" && codex exec --sandbox read-only --skip-git-repo-check --color never resume <session_id> -o "<Artifact Directory Path>/scratch/codex_r2_out.md" - < "<Artifact Directory Path>/scratch/codex_r2_prompt.md"
```

- Confirm `session id:` matches Round 1 and `<Artifact Directory Path>/scratch/codex_r2_out.md` is non-empty; if `session id:` is missing or mismatched, stop and report the verification failure without merging results.
- Stop after Round 2. Do not loop further unless the user asks.

### Step 4: Report to User
Reply in the same language as the user and keep the final report scannable on one screen — put `[Blocker]` then `[Risk]` first and drop trivial `[Nit]`s:

```markdown
**Codex verified:** `<model>` | **Effort:** `<reasoning_effort>` | **Session:** `<session_id>` | **Mode:** `<plan|diff|security|debug|general>` | **Rounds:** `<1|2>`

- **Agreed:** *(order `[Blocker]` then `[Risk]` first; omit trivial `[Nit]` items)*
  - `[Blocker]` / `[Risk]` Key finding (with `file:line` for code).
- **Disagreements:** *(omit if none)*
  - **`[Blocker|Risk]` Topic:** My view (1 line) vs. Codex's view (1 line).
- **Next Action:** Concrete next step for the user to confirm.
```
