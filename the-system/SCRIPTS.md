# Script Reference

**Purpose:** All automation scripts used in the-system

All scripts in `./the-system/scripts/`. Use `./bin/uv.exe run --script <script>` or are imported by other scripts.

## Architecture Note

**Scripts are dual-purpose:** Runnable from command line AND importable as modules.

When Python scripts call other Python scripts internally, they import them as modules rather than spawning OS processes. This provides better performance, error handling, and integration.

Command-line examples shown below are for standalone/manual use. Orchestration scripts (software-construction.py, req-gen.py, test-gen.py) import other scripts as modules.

---

## Main Orchestration

### software-construction.py
**What it does:** Runs complete build: quality check -> requirements -> code -> tests -> artifacts
**Usage (human):** `./the-system/software-construction.exe`
**Exit codes:** 0 (success), 1 (error), 98 (test gen stuck), 99 (external dependency)

**Runs these phases internally:**
1. **cleanup.py** - Remove ./tmp/ and ./reports/ for clean state
2. **req-gen.py** - P0 (Quality Check), P1 (Requirements Generation)
3. **P2 (inline)** - Code generation via VIBE_CODE.md prompt
4. **P3 (inline)** - Test preparation (directories, orphan removal, staging, process cleanup)
5. **test-gen.py** - P4 (Per-requirement test generation and fixing loop)
6. **P4.7 (inline)** - Integration recheck loop
7. **P5 (inline)** - Completion and summary

**Note:** Humans only run software-construction.exe. The phase scripts are internal.

### test-gen.py
**What it does:** P4 per-requirement test generation and fixing loop
**Usage (internal):** Called by software-construction.py
**Exit codes:** 0 (success), 1 (error), 98 (stuck after 5 attempts), 99 (external dependency)

**Process:**
- For each requirement in ./reqs/ (in numeric order)
- Generate/fix test until it passes (max 5 attempts per requirement)
- Steps: (A) Check if test passes → (B) AI test-fix loop → (C) Verify passes → (D) Verify quality → (E) Move to passing/
- Uses prompts: TEST-FIX_LOOP.md, VERIFY_TEST.md

**Note:** Does NOT include integration recheck -- that's handled by software-construction.py outer loop

---

## AI Prompt Execution

### prompt-ai.py
**Purpose:** Execute AI prompts and write structured reports

**Usage patterns:**

**1. Module API (recommended for Python scripts):**
```python
import prompt_ai

# Read and execute prompt
prompt_text = Path('./the-system/prompts/WRITE_REQS.md').read_text(encoding='utf-8')
response = prompt_ai.get_ai_response_text(
    prompt_text,
    report_type='write_reqs',
    timeout=1800,
    agent='claude'
)
```

**2. CLI (for manual/testing use):**
```bash
# Pipe prompt from file
cat ./the-system/prompts/WRITE_REQS.md | ./the-system/scripts/prompt-ai.py

# With test mode
./the-system/scripts/prompt-ai.py --test
```

**Used by:** All orchestration scripts (software-construction.py, req-gen.py, test-gen.py)

**Key points:**
- Python scripts MUST use module API, NOT subprocess with stdin
- Templates manipulated in memory, NOT written to ./tmp/ before execution
- Writes report to `./reports/YYYYMMDD_HHMMSS_<type>.md`
- Returns AI response as string (module) or to stdout (CLI)

**Parameters:**
- `prompt_text` (str) -- The prompt text to execute
- `report_type` (str) -- Type identifier for report filename
- `timeout` (int) -- Timeout in seconds (default: 3600)
- `agent` (str) -- Agent to use: 'claude' (default) or 'codex'

**Environment variables:**
- `PROMPT_AGENTIC_AGENT` -- Override default agent
- `PROMPT_AGENTIC_MODEL` -- Override default model (sonnet/opus/haiku)

---

## Requirements Management

### fix-duplicate-req-ids.py
**Purpose:** Ensure all $REQ_ID tags unique
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/fix-duplicate-req-ids.py`
**Used in:** P1.5
**Action:** Renames duplicate $REQ_IDs by incrementing _NNN suffix, then rebuilds requirements index

### build-req-index.py
**Purpose:** Build SQLite database of $REQ_ID tags and locations
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/build-req-index.py`
**Used in:** P3.2 (by find-orphan-reqIDs.py), P4.3 (B), P4.7 (F)
**Output:** ./tmp/reqs.sqlite
**Scans:** ./reqs/*.md, ./tests/**/*.py, ./code/**/*

### track-reqIDs.py
**Purpose:** Show req text + test code + source code for $REQ_ID(s)
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/track-reqIDs.py REQ_BUILD_001 [REQ_BUILD_002 ...]`
**Or:** `./bin/uv.exe run --script ./the-system/scripts/track-reqIDs.py --req-file ./reqs/01_build.md`
**Used by:** AI in TEST-FIX_LOOP.md (P4.7)
**Requires:** ./tmp/reqs.sqlite (from build-req-index.py)

### find-orphan-reqIDs.py
**Purpose:** Find $REQ_IDs in tests/code without requirement definitions
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/find-orphan-reqIDs.py`
**Used in:** P3.2 (by REMOVE_ORPHAN_REQS.md prompt)
**Action:** Rebuilds requirements index, then checks for orphan $REQ_IDs
**Exit codes:** 0 (no orphans), 1 (orphans found)

---

## Test Execution

### test.py
**Purpose:** Run test file with build and environment setup
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/test.py ./tests/failing/test_01_build.py`
**Used in:** P4.7 (F), P4.9 (G)
**Action:** Runs ./code/build.py first, then test
**Timeout:** 3600 seconds (1 hour)
**Exit codes:** 0 (pass), 99 (external dependency + `EXTERNAL_DEPENDENCY_FAILURE` marker), other (fail)

---

## Utilities

### compute-signature.py
**Purpose:** Compute content signature for change detection
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/compute-signature.py <path> [<path2> ...]`
**Accepts:** Files and/or directories (order-independent)
**Used in:** P0.2, P0.4, P1.4, P1.7, P4.5
**Output:** Single line signature to stdout

### cleanup.py
**Purpose:** Remove temporary and report directories
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/cleanup.py`
**Action:** Deletes ./tmp/ and ./reports/ directories
**Used by:** software-construction.py (runs automatically at start)
**Exit codes:** 0 (success)
**Note:** Ensures clean state before each build

### nuke.py
**Purpose:** Reset project to clean state by moving generated artifacts to temp backup
**Usage:** `./bin/uv.exe run --script ./the-system/scripts/nuke.py`
**Action:** Moves all items except protected ones (README.md, specs/, the-system/, docs/) to timestamped backup directory in OS temp folder
**Used in:** Manual project reset/cleanup
**Exit codes:** 0 (success), 1 (error or aborted)
**Note:** Always prompts for confirmation before moving files

### sync-the-system.py
**Purpose:** User-specific utility for syncing the-system across multiple projects
**Note:** This script is specific to a particular directory structure (~/prjx) and is NOT part of the project-invariant system. It may be removed or ignored in other environments.

---

## Script Dependencies

All scripts use ./bin/uv.exe with inline dependencies:
```python
#!/usr/bin/env uvrun
# /// script
# requires-python = ">=3.11"
# dependencies = ["anthropic", "python-dotenv", ...]
# ///
```

Run directly: `./the-system/scripts/build-req-index.py`
Or via ./bin/uv.exe: `./bin/uv.exe run --script ./the-system/scripts/build-req-index.py`

---

## Error Handling

**Exit codes:**
- 0: Success
- 1: General error
- 98: Test generation stuck (test-gen only)
- 99: External dependency failure (test.py and test-gen only)

**Reports:** All AI operations write timestamped reports to ./reports/
**Format:** `YYYY-MM-DD-HH-MM-SS_<operation>.md`
