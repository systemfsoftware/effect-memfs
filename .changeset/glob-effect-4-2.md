---
"@systemfsoftware/effect-memfs": patch
---

`readLink` on a path that is not a link now fails with reason `Unknown`, as Node's file system does, instead of `InvalidData`. This keeps `glob` working under `effect` 4.2.
