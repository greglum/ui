---
"shadcn": patch
---

Use an in-memory `ts-morph` `Project` in `migrate icons` to avoid creating and leaking temporary directories in `os.tmpdir()`.
