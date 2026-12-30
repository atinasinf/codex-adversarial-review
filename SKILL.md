---
name: codex-adversarial-review
description: Summon OpenAI Codex CLI (read-only) to adversarially critique, cross-check, or debate any plan, code change, git diff, bug, architecture decision, or draft. Use whenever the user asks to call Codex, debate with Codex/ChatGPT, cross-review, get an adversarial second opinion from Codex, or invokes /codex-adversarial-review.
---

# Codex Adversarial Review (Second Opinion)

Use OpenAI Codex CLI (`codex exec`) as an independent adversarial reviewer at any stage: brainstorming, planning, architecture, debugging, code review (`git diff`), refactoring, or technical writing.

## Rules (Non-Negotiable)

1. **Read-only only:** Always pass `--sandbox read-only`. Codex must never edit files.
2. **Never impersonate Codex:** If Codex CLI fails (exit code != 0, invalid model, rate limit, expired `codex login`, timeout), report the exact error to the user and stop. Never fabricate a Codex critique.
3. **Always verify the actual model and effort:** Read the `model:`, `reasoning effort:`, and `session id:` lines printed in `codex exec` output (across stdout/stderr) and display them at the top of your reply. If any field is missing, report `unverified` — never guess. On Round 2, confirm `session id:` matches Round 1.
4. **Hard round cap:** Default maximum is **2 rounds** (unless the user explicitly requests another number). Stop after Round 1 if you agree with Codex or have no substantive rebuttal.
5. **Shell & encoding safety:**
   - **Windows (PowerShell):** Always call `codex.cmd` (not `codex`, because PowerShell execution policy may block `.ps1` shims).
   - **macOS / Linux:** Call `codex`.
   - Always write prompts to a UTF-8 file in the conversation scratch directory and pipe via stdin into `-` (avoids quoting/length issues; passing `-` tells `codex exec` to read stdin until EOF).
   - Delete any previous `-o` output file before running and check the exit code so a failed run never reads stale output.

## Workflow

### Step 1: Package Context (Round 1)
Write a concise UTF-8 prompt file at `<Artifact Directory Path>/scratch/codex_r1_prompt.md` containing:
- **Goal / Stage:** What we are deciding, planning, debugging, or reviewing.
- **Current Proposal / Stance:** Your plan, reasoning, or solution (keep it tight; for code reviews, include the relevant `git diff` or tell Codex the exact file paths to read).
- **Review Instructions:**
  > Act as a strict, concise adversarial reviewer. Do not flatter. Find real bugs, edge cases, hidden risks, over-engineering, or simpler alternatives. For code claims, cite exact `file:line`. Reply in the same language as the user. Keep it structured and brief.

### Step 2: Run Codex (Round 1)

**Windows (PowerShell):**
```powershell
$OutputEncoding = [Text.UTF8Encoding]::new($false); Remove-Item -ErrorAction SilentlyContinue "<Artifact Directory Path>/scratch/codex_r1_out.md"; Get-Content -Raw -Encoding UTF8 "<Artifact Directory Path>/scratch/codex_r1_prompt.md" | codex.cmd exec --sandbox read-only --skip-git-repo-check --color never -o "<Artifact Directory Path>/scratch/codex_r1_out.md" -; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

**macOS / Linux (Bash/Zsh):**
```bash
rm -f "<Artifact Directory Path>/scratch/codex_r1_out.md" && codex exec --sandbox read-only --skip-git-repo-check --color never -o "<Artifact Directory Path>/scratch/codex_r1_out.md" - < "<Artifact Directory Path>/scratch/codex_r1_prompt.md"
```

- Add `-C "<workspace_dir>"` when working inside a project workspace.
- Add `-m "<model_name>"` **only** when the user explicitly specified a model. Otherwise omit `-m` to use Codex's configured default.
- Read `model:`, `reasoning effort:`, and `session id:` from the command output (stdout/stderr), and verify `<Artifact Directory Path>/scratch/codex_r1_out.md` exists and is non-empty before reading it.

### Step 3: Verify & Optional Rebuttal (Round 2)
- Cross-check every Codex claim against the actual code/facts.
- **If you agree (or Codex only raised minor style nits):** Stop here (1 round).
- **If there is a genuine technical disagreement:** Write a short rebuttal to `<Artifact Directory Path>/scratch/codex_r2_prompt.md` with concrete evidence (`file:line` or constraints) and resume the same Codex thread (`exec` flags must come **before** `resume`):

**Windows (PowerShell):**
```powershell
$OutputEncoding = [Text.UTF8Encoding]::new($false); Remove-Item -ErrorAction SilentlyContinue "<Artifact Directory Path>/scratch/codex_r2_out.md"; Get-Content -Raw -Encoding UTF8 "<Artifact Directory Path>/scratch/codex_r2_prompt.md" | codex.cmd exec --sandbox read-only --skip-git-repo-check --color never resume <session_id> -o "<Artifact Directory Path>/scratch/codex_r2_out.md" -; if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
```

**macOS / Linux (Bash/Zsh):**
```bash
rm -f "<Artifact Directory Path>/scratch/codex_r2_out.md" && codex exec --sandbox read-only --skip-git-repo-check --color never resume <session_id> -o "<Artifact Directory Path>/scratch/codex_r2_out.md" - < "<Artifact Directory Path>/scratch/codex_r2_prompt.md"
```

- Confirm `session id:` matches Round 1 and `<Artifact Directory Path>/scratch/codex_r2_out.md` is non-empty.
- Stop after Round 2. Do not loop further unless the user asks.

### Step 4: Report to User
Reply in the same language as the user and keep the final report scannable on one screen:

```markdown
**Codex verified:** `<model>` | **Effort:** `<reasoning_effort>` | **Session:** `<session_id>` | **Rounds:** `<1|2>`

- **Agreed:** Key findings or changes both sides agree on.
- **Disagreements:** *(omit if none)*
  - **Topic:** My view (1 line) vs. Codex's view (1 line).
- **Next Action:** Concrete next step for the user to confirm.
```
