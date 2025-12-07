# Runtime Behavior

## Execution Flow

When the executable runs:

1. Read appended Python script from self
2. Compute signature: `SHA256(SALT + script_text)`
3. Determine temp directory: `{OS_TEMP}/apendexe/{signature}/`
4. If `uv.exe` and `script.py` exist in temp directory, skip to step 6
5. Extract `uv.exe` and `script.py` to temp directory
6. Set environment variable `THIS_EXE` to absolute path of the executable
7. Execute: `{temp}/uv.exe run --script {temp}/script.py {args...}`

## Signature-Based Caching

The temp directory path is derived from a hash of the script content:

```
signature = SHA256(SALT + script_text)
temp_dir  = {OS_TEMP}/apendexe/{signature}/
```

A hard-coded salt is included to namespace the cache.

This provides:
- Fast startup for repeat invocations (skip extraction)
- Isolation between different script versions
- Automatic cache invalidation when the script changes

## Environment Variables

| Variable | Description |
|----------|-------------|
| `THIS_EXE` | Absolute path to the original `.exe` file |

Scripts use `THIS_EXE` instead of `__file__` when referencing the executable:

```python
import os
from pathlib import Path

THIS_EXE = Path(os.environ['THIS_EXE'])
```
