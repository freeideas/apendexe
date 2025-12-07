# Binary Format

## Layout

```
┌─────────────────────────────────┐
│  Rust stub executable           │
├─────────────────────────────────┤
│  Compressed uv.exe (zstd)       │
├─────────────────────────────────┤
│  Python script (UTF-8 text)     │
├─────────────────────────────────┤
│  Footer (offsets + magic)       │
└─────────────────────────────────┘
```

The stub reads the footer to locate the compressed `uv.exe` and the Python script within itself.
