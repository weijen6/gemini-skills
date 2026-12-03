---
name: agsave
description: Generate and deploy Antigravity IDE token-saving ignore configurations (.antigravityignore, .gitignore_global, and settings.json) as well as one-click setup and update scripts (PowerShell/Bash) for Rust, Web frontend, database, and headless browser projects. Use when the user invokes agsave or asks to create, generate, update, or configure ignore rules to reduce token usage and context size in Antigravity IDE.
---
# agsave - Antigravity IDE Token-Saving Ignore Setup & Updater

Author: 李唯任 (得翼科技有限公司)
Last Updated: 2026-12-04

Generate and update standardized ignore rules and one-click installation scripts to block heavy build artifacts, dependencies, databases, and headless browser outputs from bloating the Antigravity IDE context window.

## When to Use

- The user invokes `agsave` (or `agsave -update`).
- The user asks to generate or update `.antigravityignore`, `.gitignore_global`, or Antigravity `settings.json` exclusions.
- The user wants a reusable setup or update script to prevent Antigravity IDE from scanning `target/`, `node_modules/`, SQLite/SQL dumps, or Playwright/Puppeteer test artifacts.
- The user starts a new Rust, Web, database, or browser-automation project and wants to optimize token consumption.

## Core Workflow

1. **Determine Mode and Scope (Create vs. Update):**
   - **Fresh Setup (Default):** Generate complete copy-paste configuration files (`.antigravityignore`, `.gitignore_global`, and `settings.json` snippet) AND a **one-click PowerShell / Bash deployment script** that writes these files to disk and binds `git config --global core.excludesfile` automatically.
   - **Incremental Update (`-update` or when existing configs are present):** Generate an **idempotent update script** (PowerShell / Bash) that backs up existing `.gitignore_global`, `.antigravityignore`, and `settings.json` with timestamps, appends only missing ignore patterns without duplicating existing lines, and safely merges new exclusion keys into `settings.json` while preserving user customizations.
   - If the user specifies a single stack (e.g., Rust only or Web only), tailor the template accordingly; otherwise, include the full multi-stack ruleset (Rust, Web frontend, SQL/SQLite databases, media assets, and headless browser artifacts).

2. **Generate Complete, Ready-to-Use Artifacts:**
   - **`.gitignore_global` / `.antigravityignore` rules:** Must include header metadata (`# Author: 李唯任 (得翼科技有限公司)` and `# Updated: 2026-12-04`) and cover:
     - Rust build artifacts (`target/`, `**/*.rlib`, `**/*.rmeta`, `**/*.pdb`, `**/*.exe`, `**/*.dll`, `Cargo.lock`).
     - Web dependencies and caches (`node_modules/`, `dist/`, `build/`, `.next/`, `.wrangler/`, `.vite/`, lockfiles).
     - Database files and logs (`*.sqlite*`, `*.db*`, `*.sql`, `*.dump`, `*.bak`, `*.csv`, `*.log`, `logs/`).
     - Version control and IDE caches (`.git/`, `.vscode/`, `.idea/`, `.DS_Store`, `Thumbs.db`).
     - Binary media and fonts (`*.png`, `*.jpg`, `*.jpeg`, `*.webp`, `*.gif`, `*.ico`, `*.mp4`, `*.woff*`, `*.ttf`, `*.zip`, `*.7z`).
     - Headless browser and test outputs (`playwright-report/`, `test-results/`, `.playwright/`, `puppeteer_dev_chrome_profile*/`, `trace.zip`, `*.har`, `*.trace`, `screenshots/`, `snapshots/`).
   - **`settings.json` exclusions:** Provide clean JSON blocks for `files.exclude`, `search.exclude`, and `files.watcherExclude` so non-Git folders are also protected.
   - **One-Click Setup & Update Script (PowerShell & Bash):**
     - Safely back up existing `.gitignore_global`, `.antigravityignore`, or `settings.json` with timestamped `.bak` filenames before modifying.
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
