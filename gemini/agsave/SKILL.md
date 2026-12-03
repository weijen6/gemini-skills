---
name: agsave
description: Self-install to global Antigravity skills directory, generate, deploy, and self-update Antigravity IDE token-saving ignore configurations (.antigravityignore, .gitignore_global, and settings.json), global output-slimming & context-alert rules (.agent/rules/agsave-rules.md), MCP on-demand hygiene, language-tiered auto-retry limits, and one-click setup/update scripts (PowerShell/Bash) for Rust, Web frontend, database, and headless browser projects. Use when the user pastes this skill URL to install it, invokes agsave or agsave -update, or asks to create, generate, update, or configure ignore rules, global agent rules, or settings.json to reduce token usage and context size in Antigravity IDE.
---
# agsave - Antigravity IDE Token-Saving Setup & Updater

Author: 李唯任 (得翼科技有限公司)
Last Updated: 2026-12-04
Upstream Skill URL: https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md

Self-install to the global Antigravity skills directory, and generate, deploy, and self-update standardized ignore rules, Antigravity global agent rules, and one-click installation scripts to block heavy build artifacts, dependencies, databases, headless browser outputs, and verbose LLM logs from bloating the Antigravity IDE context window.

## When to Use

- The user shares this `SKILL.md` URL or content and asks to install it (e.g., "install this skill", "安裝這個技能").
- The user invokes `agsave` (or `agsave -update`).
- The user asks to generate or update `.antigravityignore`, `.gitignore_global`, Antigravity `settings.json`, or global agent token-saving rules.
- The user wants a reusable setup or update script to prevent Antigravity IDE from scanning `target/`, `node_modules/`, SQLite/SQL dumps, or Playwright/Puppeteer test artifacts, or wants to enforce output-slimming, retry limits, and context-bloat alerts.
- The user starts a new Rust, Web, database, or browser-automation project and wants to optimize token consumption.

## Core Workflow

0. **First-Time Global Self-Installation (Auto-Install to Global Skills Directory):**
   - Whenever the user asks to install this skill (or pastes the Upstream Skill URL into a session where `~/.gemini/antigravity/skills/agsave/SKILL.md` does not yet exist), immediately execute a terminal command (PowerShell on Windows, Bash on macOS/Linux) to install it globally:
     - **Windows (PowerShell):**
       ```powershell
       $dir = "$env:USERPROFILE\.gemini\antigravity\skills\agsave"
       New-Item -ItemType Directory -Force -Path $dir \vert{} Out-Null$url = "[https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md?t=$](https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md?t=$)([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
       $content = (Invoke-WebRequest -Uri$url -UseBasicParsing).Content
       [System.IO.File]::WriteAllText("$dir\SKILL.md", $content, [System.Text.UTF8Encoding]::new($false))
       ```
     - **macOS / Linux (Bash):**
       ```bash
       mkdir -p ~/.gemini/antigravity/skills/agsave && curl -fsSL "[https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md?t=$(date](https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md?t=$(date) +%s)" -o ~/.gemini/antigravity/skills/agsave/SKILL.md
       ```
   - Verify the file exists and is non-empty, then inform the user that `agsave` is now globally installed across all projects and ready to run via `agsave`.

1. **Determine Mode and Scope (Create vs. Update):**
   - **Fresh Setup (Default):** Generate complete copy-paste configuration files (`.antigravityignore`, `.gitignore_global`, `settings.json` snippet, and `.agent/rules/agsave-rules.md`) AND a **one-click PowerShell / Bash deployment script** that writes these files to disk and binds `git config --global core.excludesfile` automatically.
   - **Incremental & Upstream Self-Update (`-update` or when existing configs are present):** Generate an **idempotent update script** (PowerShell / Bash) that:
     1. Fetches the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md` (with cache-busting query `?t=$(date +%s)`), backs up the local `~/.gemini/antigravity/skills/agsave/SKILL.md` with a timestamp, and updates it cleanly in UTF-8 without BOM.
     2. Backs up existing `.gitignore_global`, `.antigravityignore`, `settings.json`, and `.agent/rules/agsave-rules.md` with timestamps, appends only missing ignore patterns without duplicating existing lines, and safely merges new exclusion keys into `settings.json` while preserving user customizations.
   - If the user specifies a single stack (e.g., Rust only or Web only), tailor the template accordingly; otherwise, include the full multi-stack ruleset (Rust, Web frontend, SQL/SQLite databases, media assets, and headless browser artifacts).

2. **Generate Complete, Ready-to-Use Artifacts:**
   - **`.gitignore_global` / `.antigravityignore` rules:** Must include header metadata (`# Author: 李唯任 (得翼科技有限公司)` and `# Updated: 2026-12-04`) and cover:
     - Rust build artifacts (`target/`, `**/*.rlib`, `**/*.rmeta`, `**/*.pdb`, `**/*.exe`, `**/*.dll`, `**/*.so`, `**/*.dylib`, `Cargo.lock`).
     - Web dependencies and caches (`node_modules/`, `dist/`, `build/`, `.next/`, `.nuxt/`, `.output/`, `.wrangler/`, `.cache/`, `.vite/`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`).
     - Database files and logs (`*.sqlite`, `*.sqlite3`, `*.db`, `*.db-shm`, `*.db-wal`, `*.sql`, `*.dump`, `*.bak`, `*.csv`, `*.log`, `logs/`).
     - Version control and IDE caches (`.git/`, `.svn/`, `.vscode/`, `.idea/`, `*.swp`, `*.swo`, `.DS_Store`, `Thumbs.db`).
     - Binary media and fonts (`*.png`, `*.jpg`, `*.jpeg`, `*.webp`, `*.gif`, `*.ico`, `*.icns`, `*.mp4`, `*.mp3`, `*.woff`, `*.woff2`, `*.ttf`, `*.eot`, `*.zip`, `*.7z`, `*.tar.gz`).
     - Headless browser and test outputs (`playwright-report/`, `test-results/`, `.playwright/`, `puppeteer_dev_chrome_profile*/`, `trace.zip`, `*.har`, `*.trace`, `screenshots/`, `snapshots/`).
   - **`settings.json` exclusions:** Provide clean JSON blocks for `files.exclude`, `search.exclude`, and `files.watcherExclude` so non-Git folders are also protected.
   - **Global / Project Agent Token-Saving Rules (`.agent/rules/agsave-rules.md`):** Include enforceable rules covering:
     - **Output Slimming (Rule 1):** Use targeted Diff/Patch edits instead of printing full unchanged files (with explicit exemption when running `agsave` setup/update workflows); truncate build/test terminal logs to the first 3 errors and last 20 summary lines; require a concise 5-line plan confirmation before multi-file refactors (3+ files).
     - **MCP On-Demand Hygiene (Rule 2):** Remind users and agents to keep heavy MCP servers (Playwright, Chrome DevTools, DB MCP) disabled during pure backend/Rust coding and enable them only during active UI/DB verification windows.
     - **Language-Tiered Auto-Retry Caps & Fast Checks (Rule 3):** Cap autonomous compile/fix retry loops at **2 attempts** for Web frontend, SQL, and general scripts (failing twice usually indicates a logic/config flaw), and **3-4 attempts** for Rust projects (to handle cascading borrow-checker and trait-bound errors) before pausing for human input; prefer `cargo check --message-format=short` over full `cargo build` during iterative verification.
     - **CLI & External Script Delegation (Rule 4):** Execute database inspections (`sqlite3` / `mysql` counts or top-5 samples) and local UI verification scripts via CLI/terminal rather than dumping raw query rows or Base64/SVG blobs into the LLM context; extract large static assets into ignored external files referenced via `include_str!` or `fetch()`.
     - **Context Bloat Auto-Alert (Rule 5):** Monitor session length and context accumulation. Whenever the conversation exceeds **12-15 turns** (or **8+ turns** with heavy error logs), reads/modifies **5+ distinct files**, or completes a major milestone before switching modules, append a concise alert line at the end of the response reminding the user to start a fresh chat session to save tokens.
   - **One-Click Setup & Update Script (PowerShell & Bash):**
     - Automatically back up existing `SKILL.md`, `.gitignore_global`, `.antigravityignore`, `settings.json`, or `.agent/rules/agsave-rules.md` with timestamped `.bak` filenames before modifying.
     - Support pulling the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md` when `-update` is requested.
     - Support both fresh creation and incremental rule merging (deduplicating lines in ignore files and merging JSON keys in `settings.json`).
     - Register `~/.gitignore_global` via `git config --global core.excludesfile ~/.gitignore_global`.
     - Include verification commands (`git config --global --get core.excludesfile` and `git check-ignore -v target/`) so the user can confirm active enforcement.

3. **Provide Exception Guidance:**
   - Briefly remind the user how to whitelist specific files per project (e.g., creating a project-level `.antigravityignore` with `!schema.sql` or `!SPEC.md` when needed).

## Gotchas

- **Do not overwrite `settings.json` destructively:** In automated scripts, always merge JSON keys or instruct the user to merge them into existing Antigravity User Settings rather than replacing the entire file.
- **Idempotent updates:** When updating existing `.gitignore_global` or `.antigravityignore` files, check for existing lines before appending so running the update script multiple times never creates duplicate entries.
- **Non-Git directories:** Remind the user that `.gitignore_global` only applies inside directories initialized with `git init`; `settings.json` (`search.exclude` and `files.exclude`) or a local `.antigravityignore` is required for folders without `.git`.
- **Keep rules clean:** Do not use em-dashes or en-dashes inside comments or descriptions; use standard ASCII hyphens (`-`) or equals (`=`) for maximum cross-platform encoding compatibility (UTF-8 without BOM).
