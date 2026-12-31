---
description: "Self-hosted Ferro v0.2.0 language, stdlib, and performance-test pitfalls to avoid when writing .ferro code."
mode: glob
paths:
  - "**/*.ferro"
priority: 45
---

# Ferro v0.2.0 Compiler, Stdlib & Test Pitfalls (`**/*.ferro`)

Apply these patterns when writing or reviewing `.ferro` code across the Ferro family.

- **Cross-namespace string constants:** Export string constants via `pub fn name() -> str { "..." }` rather than `pub const NAME: str` (avoids self-host `add %Buf 0, 0` codegen pitfall across namespaces).
- **Zero-fork filesystem walks:** Never call `std.sys.Process.capture_sh("find ...")` or `popen("ls")` to enumerate directories; use native `std.sys.Fs.list_dir` + `std.sys.Fs.is_dir` (`opendir`/`readdir`/`FindFirstFileA`).
- **Concrete types & zero vtables:** Use concrete named structs/enums, zero-vtable `trait`/`impl`, and monomorphized generics (`fn f<T: Trait>(...)`); clone heap owners explicitly with `.clone()` and keep zero `unsafe`.
- **CI-aware timing assertions:** Gate cold build-time or runner-sensitive latency assertions on the `CI` environment variable (tighter local ceiling vs shared CI runner ceiling) and run benchmark suites sequentially to avoid CPU contention flakes.
