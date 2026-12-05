---
name: agsave
description: Self-install to global Antigravity skills directory, generate, deploy, and self-update Antigravity IDE token-saving ignore configurations (.antigravityignore, .gitignore_global, and settings.json), global & project output-slimming and dynamic context-alert rules (~/.gemini/GEMINI.md and .agent/rules/agsave-rules.md), secret-file protections, MCP on-demand hygiene, language-tiered auto-retry limits, and one-click setup/update scripts (PowerShell/Bash) for Rust, Web frontend, database, and headless browser projects. Use when the user pastes this skill URL to install it, invokes agsave or agsave -update, or asks to create, generate, update, or configure ignore rules, global agent rules, or settings.json to reduce token usage and context size in Antigravity IDE.
---
# agsave - Antigravity IDE Token-Saving Setup & Updater

Author: 李唯任 (得翼科技有限公司)
Last Updated: 2026-12-05
Upstream Skill URL: https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md

Self-install to the global Antigravity skills directory, and generate, deploy, and self-update standardized ignore rules, Antigravity global/project agent rules, secret-file guards, and one-click installation scripts to block heavy build artifacts, dependencies, databases, headless browser outputs, sensitive credentials, and verbose LLM logs from bloating or exposing data in the Antigravity IDE context window.

## When to Use

- The user shares this `SKILL.md` URL or content and asks to install it (e.g., "install this skill", "安裝這個技能").
- The user invokes `agsave` (or `agsave -update`).
- The user asks to generate or update `.antigravityignore`, `.gitignore_global`, Antigravity `settings.json`, global `~/.gemini/GEMINI.md`, or project `.agent/rules/agsave-rules.md`.
- The user wants a reusable setup or update script to prevent Antigravity IDE from scanning `target/`, `node_modules/`, SQLite/SQL dumps, `.env` secrets, or Playwright/Puppeteer test artifacts, or wants to enforce output-slimming, retry limits, and dynamic context-bloat alerts.
- The user starts a new Rust, Web, database, or browser-automation project and wants to optimize token consumption.

## Core Workflow

0. **First-Time Global Self-Installation & Single-Pass Hot-Reload (`-update`):**
   - **First-Time Install:** Whenever the user asks to install this skill (or pastes the Upstream Skill URL into a session where `~/.gemini/antigravity/skills/agsave/SKILL.md` does not yet exist), immediately execute a terminal command (PowerShell on Windows, Bash on macOS/Linux) to install it globally:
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
   - **Mandatory Single-Pass Hot-Reload on `-update`:** Whenever `agsave -update` is invoked, **STEP 1 MUST BE** fetching the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md?t=<timestamp>`, backing up the existing local `SKILL.md` with a timestamp, overwriting `~/.gemini/antigravity/skills/agsave/SKILL.md` in UTF-8 without BOM, and **IMMEDIATELY RE-READING the newly downloaded `SKILL.md` from disk** before executing any file generation or deployment steps. This guarantees that a single `agsave -update` command always applies the newest upstream rules in one pass without requiring a second run.

1. **Determine Mode and Scope (Create vs. Update, Global vs. Project):**
   - **Dual-Scope Rule Deployment:** Always deploy token-saving rules to BOTH:
     1. **Global Agent Rules (`~/.gemini/GEMINI.md`):** Managed inside delimited markers (`<!-- AGSAVE-RULES-START -->` ... `<!-- AGSAVE-RULES-END -->`) so all future projects inherit the rules automatically without overwriting existing user global instructions.
     2. **Project-Level Rules (`.agent/rules/agsave-rules.md`):** Written into the current workspace root when inside a project directory.
   - **Fresh Setup (Default):** Generate complete copy-paste configuration files (`.antigravityignore`, `.gitignore_global`, `settings.json` snippet, global `~/.gemini/GEMINI.md` block, and `.agent/rules/agsave-rules.md`) AND a **one-click PowerShell / Bash deployment script** that writes these files to disk and binds `git config --global core.excludesfile` automatically.
   - **Incremental & Upstream Self-Update (`-update` or when existing configs are present):** After hot-reloading the updated `SKILL.md` in Step 0, generate and execute an **idempotent update script** (PowerShell / Bash) that:
     1. Backs up existing `.gitignore_global`, `.antigravityignore`, `settings.json`, `~/.gemini/GEMINI.md`, and `.agent/rules/agsave-rules.md` with timestamps.
     2. Appends only missing ignore patterns to `.gitignore_global` and `.antigravityignore` without duplicating existing lines.
     3. Replaces only the `<!-- AGSAVE-RULES-START -->` ... `<!-- AGSAVE-RULES-END -->` block in `~/.gemini/GEMINI.md` (or appends it if missing) and updates `.agent/rules/agsave-rules.md`.
     4. Safely merges new exclusion keys into `settings.json` while preserving user customizations.
   - If the user specifies a single stack (e.g., Rust only or Web only), tailor the template accordingly; otherwise, include the full multi-stack ruleset.

2. **Generate Complete, Ready-to-Use Artifacts:**
   - **`.gitignore_global` / `.antigravityignore` rules:** Must include header metadata (`# Author: 李唯任 (得翼科技有限公司)` and `# Updated: 2026-12-05`) and cover:
     - **Security & Secret Guards (Mandatory in `.antigravityignore` so `.gitignore` overrides never leak secrets):** `.env`, `.env.*`, `!.env.example`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*secret*`, `*credential*`, `secrets.json`, `credentials.json`.
     - **Rust build artifacts & caches:** `target/`, `**/debug/`, `**/*.rlib`, `**/*.rmeta`, `**/*.pdb`, `**/*.d`, `**/*.exe`, `**/*.dll`, `**/*.so`, `**/*.dylib`, `.cargo/`, `Cargo.lock`.
     - **Web dependencies, bundlers & coverage caches:** `node_modules/`, `dist/`, `build/`, `.next/`, `.nuxt/`, `.svelte-kit/`, `.output/`, `.wrangler/`, `.turbo/`, `.parcel-cache/`, `.cache/`, `.vite/`, `coverage/`, `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`.
     - **Database files, backups & logs:** `*.sqlite`, `*.sqlite3`, `*.db`, `*.db-shm`, `*.db-wal`, `*.sql`, `*.dump`, `*.bak`, `*.bak.*`, `*.old`, `*.csv`, `*.log`, `logs/`.
     - **Version control and IDE caches:** `.git/`, `.svn/`, `.vscode/`, `.idea/`, `*.swp`, `*.swo`, `.DS_Store`, `Thumbs.db`.
     - **Binary media, archives & fonts:** `*.png`, `*.jpg`, `*.jpeg`, `*.webp`, `*.gif`, `*.ico`, `*.icns`, `*.mp4`, `*.mp3`, `*.woff`, `*.woff2`, `*.ttf`, `*.eot`, `*.zip`, `*.7z`, `*.tar.gz`.
     - **Headless browser and test outputs:** `playwright-report/`, `test-results/`, `.playwright/`, `puppeteer_dev_chrome_profile*/`, `trace.zip`, `*.har`, `*.trace`, `screenshots/`, `snapshots/`.
   - **`settings.json` exclusions:** Provide clean JSON blocks for `files.exclude`, `search.exclude`, and `files.watcherExclude` (including secret files, build caches, and media binaries) so non-Git folders are also protected.
   - **Global & Project Agent Token-Saving Rules (`~/.gemini/GEMINI.md` block & `.agent/rules/agsave-rules.md`):** Include enforceable rules covering:
     - **Output Slimming (Rule 1):** Use targeted Diff/Patch edits instead of printing full unchanged files (with explicit exemption when running `agsave` setup/update workflows); truncate build/test terminal logs to the first 3 errors and last 20 summary lines; require a concise 5-line plan confirmation before multi-file refactors (3+ files).
     - **MCP On-Demand Hygiene (Rule 2):** Remind users and agents to keep heavy MCP servers (Playwright, Chrome DevTools, DB MCP) disabled during pure backend/Rust coding and enable them only during active UI/DB verification windows.
     - **Language-Tiered Auto-Retry Caps & Fast Checks (Rule 3):** Cap autonomous compile/fix retry loops at **2 attempts** for Web frontend, SQL, and general scripts (failing twice usually indicates a logic/config flaw), and **3-4 attempts** for Rust projects (to handle cascading borrow-checker and trait-bound errors) before pausing for human input; prefer `cargo check --message-format=short` over full `cargo build` during iterative verification.
     - **CLI & External Script Delegation (Rule 4):** Execute database inspections (`sqlite3` / `mysql` counts or top-5 samples) and local UI verification scripts via CLI/terminal rather than dumping raw query rows or Base64/SVG blobs into the LLM context; extract large static assets into ignored external files referenced via `include_str!` or `fetch()`.
     - **Context Bloat Auto-Alert - Dynamic Dual-Track & Handover Bridge (Rule 5):** Monitor session turn count and context noise accumulation using a dynamic dual-track rule:
       - **High-Consumption Track (Alert at 10 turns OR immediately when ANY single condition is met):** Reading or modifying more than 3 files in a single turn, pasting more than 50 lines of error logs into the conversation, or failing to resolve the same issue more than 2 consecutive times. Whenever triggered, append at the end of the response: `⚠️ 高耗能雜訊已累積，建議執行交接並開啟新會話。`
       - **Continuous Micro-Tuning Track (Relaxed up to 22 turns):** Applies only when making localized edits to 1-2 files without pasting long error logs, and every output is restricted to localized Diff snippets. When the session reaches 22 turns under this track, append at the end of the response: `💡 連續微調已達 22 回合上限，建議輸出摘要後開啟新會話。`
       - **Handover Skill Linkage:** Whenever either alert triggers and the user agrees to hand over or reset the session, immediately invoke the user's installed handover skill (e.g., `handover`) to generate clean handoff artifacts before starting a new session.
   - **One-Click Setup & Update Script (PowerShell & Bash):**
     - Automatically back up existing `SKILL.md`, `.gitignore_global`, `.antigravityignore`, `settings.json`, `~/.gemini/GEMINI.md`, or `.agent/rules/agsave-rules.md` with timestamped `.bak` filenames before modifying.
     - Support pulling the latest `SKILL.md` from `https://raw.githubusercontent.com/weijen6/gemini-skills/refs/heads/main/gemini/agsave/SKILL.md` when `-update` is requested, followed by immediate re-read of the updated `SKILL.md` to execute the latest deployment rules in a single pass.
     - Support both fresh creation and incremental rule merging (deduplicating lines in ignore files, updating the marked block in `~/.gemini/GEMINI.md`, and merging JSON keys in `settings.json`).
     - Register `~/.gitignore_global` via `git config --global core.excludesfile ~/.gitignore_global`.
     - Include verification commands (`git config --global --get core.excludesfile` and `git check-ignore -v target/`) so the user can confirm active enforcement.

3. **Provide Exception Guidance:**
   - Briefly remind the user how to whitelist specific files per project (e.g., creating a project-level `.antigravityignore` with `!schema.sql`, `!.env.example`, or `!SPEC.md` when needed).

## Gotchas

- **Do not overwrite `settings.json` or `~/.gemini/GEMINI.md` destructively:** In automated scripts, always merge JSON keys into `settings.json` and update only the `<!-- AGSAVE-RULES-START -->` ... `<!-- AGSAVE-RULES-END -->` section inside `~/.gemini/GEMINI.md`.
- **Prevent `.antigravityignore` from exposing `.gitignore` secrets:** Because `.antigravityignore` can override `.gitignore` in IDE indexers, always keep `.env*`, `*.key`, `*.pem`, and credential patterns inside `.antigravityignore`.
- **Idempotent updates:** When updating existing `.gitignore_global` or `.antigravityignore` files, check for existing lines before appending so running the update script multiple times never creates duplicate entries.
- **Non-Git directories:** Remind the user that `.gitignore_global` only applies inside directories initialized with `git init`; `settings.json` (`search.exclude` and `files.exclude`) or a local `.antigravityignore` is required for folders without `.git`.
- **Keep rules clean:** Do not use em-dashes or en-dashes inside comments or descriptions; use standard ASCII hyphens (`-`) or equals (`=`) for maximum cross-platform encoding compatibility (UTF-8 without BOM).
