---
name: agspec
description: Generate downloadable, machine-actionable technical specification files (.md) tailored for Antigravity IDE execution without inline Markdown leakage or truncation. Use when the user invokes `agspec` (with optional flags like `-all`, `-all!`, `-this`, `+1` to `+5`, `-done`, `-from`, `-update`) or asks to generate a downloadable specification document after a technical discussion.
metadata:
  author: 得翼科技有限公司 (weijen6)
  version: "1.3.1"
  updated: "2026-12-03"
  repo: https://github.com/weijen6/gemini-skills
  raw_url: https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/agspec/SKILL.md
---

# agspec

- **Author:** 得翼科技有限公司 (`weijen6`)
- **Version:** `1.3.1` (`2026-12-03`)
- **GitHub:** `https://github.com/weijen6/gemini-skills`

Generate complete, downloadable `.md` technical specification files optimized for Antigravity IDE execution, supporting dynamic discussion-turn scoping, completion watermark checkpoints, bidirectional keyword fallback, and 100% preventing inline Markdown block breakage or truncation.

## When to Use

  - The user types `agspec` (alone or with scope flags `-all`, `-all!`, `-this`, `+1` to `+5`, `-done`, `-from`, `-update`).
  - The user finishes a technical discussion and asks to export or generate a downloadable specification file for Antigravity IDE.

## Steps

### Step 1: Parse Scope Parameters (Highest Priority)

Inspect the arguments following `agspec`. If no parameter is provided (the user only typed `agspec`), pause immediately and ask the user to confirm the scope before generating any file.

  - **No parameter (`agspec`):** Pause and display a brief prompt asking the user to choose:
    
      - `-all`: Merge all unimplemented requirements after the latest `-done` watermark (or from the start of the conversation if no `-done` was set).
      - `-all!`: Ignore all `-done` watermarks and merge everything from the very beginning of the conversation.
      - `-this`: Include only the current (latest) discussion round, excluding previously implemented items.
      - `+1` to `+5`: Merge the previous $N$ discussion rounds ($N = 1 \dots 5$) plus the current round (total $N+1$ rounds).
      - `-done` (or `-done [stage/keyword]`): Mark the current progress (or up to the specified stage) as completed in Antigravity IDE, setting a watermark for subsequent `-all` calls.
      - `-from [stage/keyword]`: Include everything starting from the specified stage (inclusive) up to the latest discussion.
      - `-update`: Check `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/agspec/SKILL.md` for a newer `agspec` skill release and update the local skill if available.

  - **`-done` (Completion Watermark Command):**
    
      - **Bare `-done` (no keyword):** Do NOT generate a `.md` file. Instead, reply concisely confirming that all discussions/specs up to this point have been marked as **completed in Antigravity IDE (`[DONE WATERMARK SET]`)**, so future `agspec -all` calls will only bundle subsequent unimplemented discussions.
      - **`-done [stage/keyword]`:** Locate the checkpoint using the **Bidirectional Keyword Resolution & Fallback Rule** below. Exclude all content up to and including that checkpoint, merging everything after it up to the latest point into `spec_after_done.md`.

  - **`-all` (Watermark-Aware Consolidated Mode):** Locate the most recent `agspec -done` watermark in the conversation history. Merge all finalized decisions **after** that watermark up to the latest round into a single complete specification (`spec_full.md`). If no `-done` watermark exists in the conversation, merge from the beginning of the conversation. Newer decisions override conflicting earlier ones.

  - **`-all!` (Full Reset Consolidated Mode):** Ignore all `-done` watermarks and merge every finalized decision from the very beginning of the conversation into `spec_full.md`.

  - **`-this` (Current Round Delta Mode):** Assume all prior rounds are already implemented in Antigravity IDE. Do not repeat old specs. Output only the incremental changes and additions from the latest round (`spec_this.md`), explicitly listing prerequisites and target file modifications.

  - **`+1` to `+5` (Multi-Round Window Mode):** Parse the offset $N \in \{1, 2, 3, 4, 5\}$. Merge the unimplemented previous $N$ discussion rounds with the latest round (total $N+1$ rounds) into one cohesive specification (`spec_plusN.md`, e.g., `spec_plus3.md`), noting prior dependencies.

  - **`-from [stage/keyword]` (Include From Checkpoint):** Locate the checkpoint using the **Bidirectional Keyword Resolution & Fallback Rule** below. Exclude content prior to that checkpoint, merging everything from that checkpoint (inclusive) to the latest point into `spec_from.md`.

  - **`-update` (Self-Update Check):** Fetch `https://raw.githubusercontent.com/weijen6/gemini-skills/main/gemini/agspec/SKILL.md`. Compare remote `version` against local `1.3.1`. If newer, update the local `agspec` skill with the fetched `SKILL.md` content; if already up-to-date or unreachable, report the current version status concisely without generating a spec file.

### Bidirectional Keyword Resolution & Fallback Rule (Applies to `-from` and `-done [keyword]`)

1. **Bidirectional Semantic Search:** Search across **both** the user's messages and the assistant's responses in the conversation history, matching exact terms as well as obvious technical synonyms/translations (e.g., matching "登入" with "Authentication" or "Auth").
2. **Multiple Matches:** If the keyword appears across multiple rounds, anchor on the round where that feature/stage was **first formally introduced or designed** (unless the user specifies otherwise).
3. **Not Found / Ambiguous Hard-Stop (Zero Guessing):** If no matching stage or keyword can be found in either user or assistant turns, **NEVER guess a split point or generate a partial `.md` file**. Immediately pause and display a numbered **Conversation Stage Index** summarizing each discussion round (with suggested keywords) so the user can pick the exact round number or keyword to proceed.

### Step 2: Generate Downloadable File (Zero Inline Leakage)

  - **Mandatory File Output:** For all spec-generating modes (everything except bare `agspec`, bare `agspec -done`, `-update`, and unresolved keyword fallbacks), use the file generation tool to create a physical `.md` file for download.
  - **No Inline Spec Body:** Never print the Markdown specification body directly in the chat response, as nested triple-backticks or token limits will break formatting and truncate later sections. Only output a concise summary of the included sections in the chat response after generating the file.
  - **100% Completeness Check:** Write every chapter, data structure, appendix, and the explicit end marker `--- [END OF SPEC] ---` completely inside the single `.md` file. Never use placeholders like `// remaining code unchanged`.

### Step 3: Structure for Antigravity IDE Execution

Strip conversational fluff and format the `.md` file into machine-actionable sections so Antigravity IDE can execute without follow-up questions:

1.  **Scope & Mode Declaration:** State the active flag mode (`-all`, `-all!`, `-this`, `+1`..`+5`, `-done [keyword]`, `-from`) and implemented prerequisites.
2.  **Target Directory & File Manifest:** List exact file paths marked `[NEW]`, `[MODIFY]`, or `[DELETE]`.
3.  **Architecture, Data Structures & Interfaces:** Provide complete Structs, Schemas, API signatures, and UI state definitions with zero omitted fields.
4.  **Implementation Logic & Edge Cases:** Detail step-by-step functional logic and error handling per requirement.
5.  **Verification & Build Commands:** Provide exact terminal commands and expected outputs to validate the implementation.

## Gotchas

  - Always verify whether `agspec` was called bare without flags; guessing the scope risks overwriting completed IDE work or missing unimplemented rounds.
  - When `-from` or `-done [keyword]` fails to match any user or assistant turn, stop and list the conversation round index instead of guessing.
  - Ensure no nested code fences are dumped into the chat window; keep the entire spec strictly inside the generated `.md` file.
