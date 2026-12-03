---
name: handoff
description: Self-install to global Antigravity skills directory, append session progress to the current project's HANDOFF.md without deleting history, alert persistently when HANDOFF.md exceeds 150 lines, and self-update from GitHub when invoked with -update. Use when the user pastes this skill URL to install it, or invokes handoff or handoff -update.
metadata:
  author: 得翼科技有限公司 (weijen6)
  version: "1.0.0"
  updated: "2026-12-04"
  repo: https://github.com/weijen6/gemini-skills
  raw_url: https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md
---
# handoff - Append-Only Project Relay Saver & Self-Updater

- **Author:** 得翼科技有限公司 (`weijen6`)
- **Version:** `1.0.0` (`2026-12-04`)
- **Upstream Skill URL:** `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md`

Self-install to the global Antigravity skills directory, append timestamped session milestones to `<project_root>/HANDOFF.md` without deleting historical entries, emit persistent bloat warnings once `HANDOFF.md` exceeds 150 lines, and self-update from GitHub via `handoff -update`.

## When to Use

- The user shares this `SKILL.md` URL or content and asks to install it (e.g., "install this skill", "安裝這個技能").
- The user invokes `handoff` (appends current session progress into `<project_root>/HANDOFF.md`).
- The user invokes `handoff -update` (fetches the latest `SKILL.md` from GitHub to update the local global skill).

## Core Workflow

### Step 0: First-Time Global Self-Installation (Auto-Install to Global Skills Directory)

Whenever the user asks to install this skill (or pastes `raw_url` into an Antigravity IDE session where `~/.gemini/antigravity/skills/handoff/SKILL.md` does not yet exist):

- **If terminal access is available (Antigravity IDE):** Immediately execute the appropriate command (PowerShell on Windows, Bash on macOS/Linux) to install `handoff` globally in UTF-8 without BOM:
  - **Windows (PowerShell):**
    ```powershell
    $dir = "$env:USERPROFILE\.gemini\antigravity\skills\handoff"
    New-Item -ItemType Directory -Force -Path $dir \vert{} Out-Null$url = "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md?t=$](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md?t=$)([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
    $content = (Invoke-WebRequest -Uri$url -UseBasicParsing).Content
    [System.IO.File]::WriteAllText("$dir\SKILL.md", $content, [System.Text.UTF8Encoding]::new($false))
    ```
  - **macOS / Linux (Bash):**
    ```bash
    mkdir -p ~/.gemini/antigravity/skills/handoff && curl -fsSL "[https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md?t=$(date](https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md?t=$(date) +%s)" -o ~/.gemini/antigravity/skills/handoff/SKILL.md
    ```
- Verify the file exists and is non-empty, then confirm that `handoff` is now globally installed across all projects (and skip generating `HANDOFF.md` for this installation turn).
- **If running in a web-only environment without local terminal access:** Output the one-line PowerShell / Bash commands above so the user can paste and run them locally.

### Mode A: Skill Self-Update (`handoff -update`)

1. **Fetch & Backup Upstream Skill:**
   - Do NOT modify the current project's `HANDOFF.md`.
   - Execute a PowerShell / Bash command that:
     1. Backs up `~/.gemini/antigravity/skills/handoff/SKILL.md` to `SKILL.md.YYYYMMDD_HHMMSS.bak` (if it exists).
     2. Fetches the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/handoff/SKILL.md?t=$(date +%s)` and saves it cleanly in UTF-8 without BOM.
2. **Verify Update:**
   - Confirm the updated `version`, `updated` date, and line count of `~/.gemini/antigravity/skills/handoff/SKILL.md`.

### Mode B: Save / Append Project Progress (`handoff`)

1. **Backup First:**
   - Check if `HANDOFF.md` exists in the current project root. If it exists, copy it to `HANDOFF.md.YYYYMMDD_HHMMSS.bak` before modifying.
2. **Append Session Entry (Never Delete History):**
   - Preserve all previous entries in `HANDOFF.md`.
   - Append a new timestamped milestone block (`## [YYYY-MM-DD HH:MM] 階段進度紀錄`) at the bottom containing only concise bullet points (strictly no full source code dumps):
     - **已完成（Done）：** Modified file paths and verified behavior.
     - **介面約定（Contracts）：** Updated Rust structs/signatures, DB columns, or API routes.
     - **踩坑紀錄（Gotchas）：** Errors encountered and ruled-out approaches.
     - **下一步待辦（Next Actions）：** Exact next file/task and verification command.
3. **150-Line Bloat Check & Persistent Alert:**
   - Count the total lines of `HANDOFF.md` after appending.
   - **If `HANDOFF.md` exceeds 150 lines:** You MUST prominently display the following exact warning at the end of your response, and continue repeating this warning on subsequent interactions whenever `HANDOFF.md` exceeds 150 lines:
     `⚠️ 目前額度消耗大，請開新對話後，執行 handon`

## Gotchas

- Never truncate or overwrite previous milestones in `HANDOFF.md`; always append cleanly at the bottom after creating a timestamped `.bak` backup.
- Never dump full source code blocks into `HANDOFF.md`; keep entries concise and actionable so subsequent sessions load fast.
- Always save files in UTF-8 without BOM.
