# Prompt Reference

**Purpose:** All AI prompts used in the-system

All prompts in `./the-system/prompts/`. Each is a markdown file guiding specific AI operations.

All prompts reference [PHILOSOPHY.md](./PHILOSOPHY.md) for ruthless simplification principles.

---

## Design Principles

### Two Types of Prompts

**General prompts:** Used directly from `./the-system/prompts/` without modification
- Example: WRITE_REQS.md, VIBE_CODE.md, FIX_README-SPECS.md
- Script reads prompt file and passes text to prompt_ai.get_ai_response_text()

**File-focused prompts:** Templates filled by scripts in memory
- Example: WRITE_TEST.md template with placeholders like {{REQ_FILE_PATH}}
- Script reads template, fills placeholders in memory (file paths, $REQ_IDs, etc.)
- Filled prompt text passed directly to prompt_ai.get_ai_response_text()
- No intermediate files written to ./tmp/

### Change Detection via Signatures

**Scripts detect AI changes through file signatures, not AI output:**

- **Before/After comparison:** Scripts compute file signatures before and after running AI prompts
- **No special markers:** AI never outputs signals like "CHANGES_MADE" or "NO_CHANGES"
- **Automatic detection:** If signature changes, AI made modifications; if unchanged, AI left files as-is
- **Only exception:** EXTERNAL_DEPENDENCY_FAILURE marker for test failures requiring manual intervention
- **Benefit:** Simpler prompts, more reliable detection, no parsing AI output for status

Example workflow:
```
1. Script: compute-signature.py ./reqs/ -> sig_before
2. Script: Run AI prompt (may modify files in ./reqs/)
3. Script: compute-signature.py ./reqs/ -> sig_after
4. Script: Compare signatures to detect if AI made changes
```

---

## How Prompts Are Executed

**Execution module:** `./the-system/scripts/prompt-ai.py`

### Two Usage Patterns

**1. Direct prompt usage (general prompts):**
- Prompt file used as-is from `./the-system/prompts/`
- Script reads prompt file into string
- String passed directly to `prompt_ai.get_ai_response_text()`

**2. Template prompt usage (file-focused prompts):**
- Template read from `./the-system/prompts/`
- Script fills placeholders in memory (no file written to ./tmp/)
- Filled string passed to `prompt_ai.get_ai_response_text()`

### Module API (For Python Scripts)

**Import and call:**
```python
import prompt_ai

# Read prompt from file
prompt_text = Path('./the-system/prompts/WRITE_REQS.md').read_text(encoding='utf-8')

# Or manipulate template in memory
template = Path('./the-system/prompts/WRITE_TEST.md').read_text(encoding='utf-8')
prompt_text = template.replace('{{REQ_FILE_PATH}}', './reqs/01_build.md')

# Execute prompt
response = prompt_ai.get_ai_response_text(
    prompt_text,
    report_type='write_reqs',
    timeout=1800,
    agent='claude'
)
```

### CLI Usage (For Manual/Standalone Use)

```bash
# Pipe prompt directly from file
cat ./the-system/prompts/WRITE_REQS.md | ./the-system/scripts/prompt-ai.py

# Or manipulate first, then pipe
cat ./the-system/prompts/WRITE_TEST.md | sed 's/{{REQ_FILE}}/.\/reqs\/01_build.md/' | ./the-system/scripts/prompt-ai.py
```

**All prompts write reports to `./reports/`:**
- Timestamped filename: `YYYYMMDD_HHMMSS_<report_type>.md`
- Contains: Full prompt text, AI response, raw JSON output from Claude CLI

**Typical workflow for file-focused prompts:**
```
1. Orchestration script finds target (e.g., ./reqs/01_build.md)
2. Script reads prompt template (e.g., ./the-system/prompts/WRITE_TEST.md)
3. Script fills placeholders IN MEMORY:
   - {{REQ_FILE_PATH}} -> ./reqs/01_build.md
   - {{REQ_IDS}} -> $REQ_BUILD_001, $REQ_BUILD_002, ...
   - {{TEST_FILE_PATH}} -> ./tests/failing/test_01_build.py
4. Script passes filled prompt string to prompt_ai.get_ai_response_text()
5. AI executes with all necessary context
```

---

## Requirements Generation (P0-P1)

### FIX_README-SPECS.md
**Used in:** P0.3
**Task:** Fix documentation quality issues
**Checks:** Contradictions, vague specs, untestable claims, missing ./released/ files
**Can modify:** README.md, ./specs/*.md
**Cannot modify:** ./reqs/, ./code/, ./tests/
**Output:** Report + modified docs (if issues found)

### WRITE_REQS.md
**Used in:** P1.2
**Task:** Generate testable startup-to-shutdown requirement flows
**Inputs:** README.md, ./specs/*.md, listing of ./docs/*
**Can modify:** ./reqs/*.md (all files, vibe-write)
**Cannot modify:** README.md, ./specs/, ./code/, ./tests/
**Output:** All ./reqs/*.md files with $REQ_ID tags
**Note:** Specs -> Requirements is NOT 1-to-1. Specs organized for humans, requirements organized as testable flows.

### req-fix_*.md (Multiple)
**Used in:** P1.6 (run in parallel)
**Task:** Validate and fix specific aspects of requirements

**req-fix_testability.md:** Check for untestable requirements (performance claims like "handles 10k req/sec", vague statements like "user-friendly")
**req-fix_completeness.md:** Check coverage gaps (ensure all reasonably testable behaviors from README/specs have $REQ_IDs)
**req-fix_consistency.md:** Check accuracy (verify requirements correctly represent what README/specs say, catch misinterpretations)
**req-fix_req-ids.md:** Check source attribution (verify all requirements cite their sources with **Source:** lines)

**Can modify:** ./reqs/*.md
**Cannot modify:** README.md, ./specs/, ./code/, ./tests/
**Output:** Report + modified requirements

### ORDER_REQS.md
**Used in:** P1.9
**Task:** Order requirement documents by dependency, rename with numeric prefixes
**Order:** Build (01_) -> Lifecycle (02_) -> Core (03_) -> Advanced (04_+)
**Can modify:** File names in ./reqs/ only (NOT contents)
**Cannot modify:** File contents, README.md, ./specs/, ./code/, ./tests/
**Output:** Renamed files (e.g., build.md -> 01_build.md)

---

## Code Generation (P2)

### VIBE_CODE.md
**Used in:** P2.1
**Task:** Generate complete implementation from README/specs
**Inputs:** README.md, ./specs/*.md (does NOT read ./reqs/)
**Can modify:** ./code/* (all files including build.py, vibe-write)
**Cannot modify:** README.md, ./specs/, ./reqs/, ./tests/
**Output:** Complete implementation + build.py
**Build script requirements:** Must compile/package, must copy artifacts to ./released/

---

## Test Generation and Verification (P3-P4)

### REMOVE_ORPHAN_REQS.md
**Used in:** P3.3
**Task:** Remove $REQ_ID tags not in requirements
**Inputs:** Output from find-orphan-reqIDs.py
**Can modify:** ./tests/, ./code/ (remove tags only, not whole functions/tests)
**Cannot modify:** ./reqs/, README.md, ./specs/
**Output:** Modified test/code files with orphans removed

### WRITE_TEST.md
**Used in:** P4.2 (A)
**Task:** Generate test file for one requirement document
**Inputs:** Requirement file path, list of $REQ_IDs in that file
**CRITICAL:** Test MUST mention EVERY $REQ_ID:
- Testable: Assertions with `# $REQ_ID` comments
- Untestable: `# $REQ_ID - Not testable: [reason]`
**Can modify:** One test file in ./tests/failing/
**Cannot modify:** ./reqs/, ./code/, README.md, ./specs/
**Output:** Test file (e.g., test_01_build.py for 01_build.md)
**Test types:** Most test ./released/ artifacts (black-box). Code-review tests inspect ./code/* for hard-to-test requirements.

### VERIFY_TEST.md
**Used in:** P4.8 (G) -- AFTER test passes
**Task:** Verify test faithfully and accurately tests the requirements
**Inputs:** Requirement file, test file (which now passes)
**Check:** Does each testable requirement have an assertion that tests it?
**Can modify:** Test file only
**Output:** Modified test (if not faithful) or no changes
**Important:** Simple validity check -- does test faithfully test requirements?

### TEST-FIX_LOOP.md
**Used in:** P4.5 (D)
**Task:** Run test and fix code/test until passing
**Inputs:** Requirement file, test file, attempt number
**Tools available:** track-reqIDs.py (see req/test/code for $REQ_ID)
**Can modify:** ./code/* (including build.py), test file
**Cannot modify:** ./reqs/, README.md, ./specs/
**Action:** Iterates autonomously: run test -> analyze -> fix -> repeat
**Special:** Exit code 99 = external dependency failure (test outputs `EXTERNAL_DEPENDENCY_FAILURE` marker)
**Output:** Modified code/test, test should pass

---

## Prompt Common Patterns

**File permissions:** Each prompt explicitly states what it can/cannot modify

**Signature checking:** Scripts take signatures before/after to detect AI changes

**Philosophy reference:** All prompts reference @PHILOSOPHY.md for minimal viable project, ruthless simplification

**Parallel execution:** req-fix_*.md prompts run in parallel (P1.6)
