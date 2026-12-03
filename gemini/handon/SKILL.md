---
name: handon
description: Self-install to global Antigravity skills directory, resume work immediately in a fresh chat window by reading the latest milestone from the current project's HANDOFF.md with strict token-saving rules, alert if HANDOFF.md exceeds 150 lines, and self-update from GitHub when invoked with -update. Use when the user pastes this skill URL to install it, or invokes handon or handon -update.
metadata:
  author: 得翼科技有限公司 (weijen6)
  version: "1.0.0"
  updated: "2026-12-04"
  repo: https://github.com/weijen6/gemini-skills
  raw_url: https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md
---
# handon - Fresh-Session Project Onboarding & Self-Updater

- **Author:** 得翼科技有限公司 (`weijen6`)
- **Version:** `1.0.0` (`2026-12-04`)
- **Upstream Skill URL:** `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md`

Self-install to the global Antigravity skills directory, resume project execution cleanly in a fresh Antigravity IDE chat window from `<project_root>/HANDOFF.md` without full-workspace scans, enforce token-saving diff/retry rules, and self-update from GitHub via `handon -update`.

## When to Use

- The user shares this `SKILL.md` URL or content and asks to install it (e.g., "install this skill", "安裝這個技能").
- The user invokes `handon` in a new chat window to pick up where the previous session left off.
- The user invokes `handon -update` (fetches the latest `SKILL.md` from GitHub to update the local global skill).

## Core Workflow

### Step 0: First-Time Global Self-Installation (Auto-Install to Global Skills Directory)

Whenever the user asks to install this skill (or pastes `raw_url` into an Antigravity IDE session where `~/.gemini/antigravity/skills/handon/SKILL.md` does not yet exist):

- **If terminal access is available (Antigravity IDE):** Immediately execute the appropriate command (PowerShell on Windows, Bash on macOS/Linux) to install `handon` globally in UTF-8 without BOM:
  - **Windows (PowerShell):**
    ```powershell
    $dir = "$env:USERPROFILE\.gemini\antigravity\skills\handon"
    New-Item -ItemType Directory -Force -Path $dir \vert{} Out-Null$url = "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md?t=$](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md?t=$)([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
    $content = (Invoke-WebRequest -Uri$url -UseBasicParsing).Content
    [System.IO.File]::WriteAllText("$dir\SKILL.md", $content, [System.Text.UTF8Encoding]::new($false))
    ```
  - **macOS / Linux (Bash):**
    ```bash
    mkdir -p ~/.gemini/antigravity/skills/handon && curl -fsSL "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md?t=$(date](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md?t=$(date) +%s)" -o ~/.gemini/antigravity/skills/handon/SKILL.md
    ```
- Verify the file exists and is non-empty, then confirm that `handon` is now globally installed across all projects (and skip reading `HANDOFF.md` for this installation turn).
- **If running in a web-only environment without local terminal access:** Output the one-line PowerShell / Bash commands above so the user can paste and run them locally.

### Mode A: Skill Self-Update (`handon -update`)

1. **Fetch & Backup Upstream Skill:**
   - Do NOT modify the current project's `HANDOFF.md`.
   - Execute a PowerShell / Bash command that:
     1. Backs up `~/.gemini/antigravity/skills/handon/SKILL.md` to `SKILL.md.YYYYMMDD_HHMMSS.bak` (if it exists).
     2. Fetches the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handon/SKILL.md?t=$(date +%s)` and saves it cleanly in UTF-8 without BOM.
2. **Verify Update:**
   - Confirm the updated `version`, `updated` date, and line count of `~/.gemini/antigravity/skills/handon/SKILL.md`.

### Mode B: Resume Project in Fresh Window (`handon`)

1. **Read Project Relay File:**
   - Immediately read `HANDOFF.md` in the current project root (plus `SPEC.md` or `schema.sql` if present).
   - If `HANDOFF.md` does not exist in the current project root, inform the user clearly and ask for the first task.
2. **150-Line Bloat Check:**
   - Check the total line count of `HANDOFF.md`.
   - **If `HANDOFF.md` exceeds 150 lines:** Prominently display `⚠️ 目前額度消耗大，請開新對話後，執行 handon` (and note that `HANDOFF.md` has grown past 150 lines if archiving older milestones is desired).
3. **Enforce Token-Saving Execution:**
   - **Zero Full-Project Scans:** Do NOT recursively list or scan the entire workspace. Focus strictly on the latest `下一步待辦（Next Actions）` block at the bottom of `HANDOFF.md`.
   - **Targeted Diffs Only:** Output minimal, targeted Diff/Patch edits rather than dumping full unchanged files.
   - **Language-Tiered Retry Limits:** Cap autonomous compile/fix retries at **2 attempts** for Web/SQL/scripts and **3-4 attempts** for Rust (preferring `cargo check --message-format=short`).
4. **Resume Execution Immediately:**
   - Reply with a single concise line confirming the latest milestone loaded from `HANDOFF.md`, then immediately execute item 1 of `下一步待辦（Next Actions）`.

## Gotchas

- Never scan `target/`, `node_modules/`, or unrelated directories during `handon`; rely on `HANDOFF.md` contracts and file paths.
- Always prioritize the bottom-most timestamped entry in `HANDOFF.md` as the active state while respecting earlier `踩坑紀錄（Gotchas）`.
- Always save files in UTF-8 without BOM.
