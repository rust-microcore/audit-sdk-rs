> Russian version: [README.ru.md](README.ru.md)

# 🦀 Microcore Audit SDK (Rust)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **In development — nothing to use yet.** This is a Rust port of the original
> [Microcore Audit SDK](https://github.com/go-microcore/audit-sdk), written in Go.
> For now the repository holds the project rules, the checks and a draft spec. There is no crate code: it appears once the spec is
> approved. The API and the structure will change.

Microcore Audit is the service that stores audit records: who did what, when and with which
result. This SDK lets a Rust service write such records. The audit service itself stays in Go
and is not rewritten.

## What it will do
- **Audit client:** sends a record to the audit service through the message bus.
- **Filled in from the request:** the operation, the caller, client info and trace ids.
- **Two ways to write:** with an error returned to the caller, or with a failure only logged.

## How it will be connected
The SDK builds on the [Microcore runtime for Rust](https://github.com/rust-microcore/runtime-rs),
[controller-sdk-rs](https://github.com/rust-microcore/controller-sdk-rs) and
[auth-sdk-rs](https://github.com/rust-microcore/auth-sdk-rs).
Until the crates are published, they are connected from git. The planned form, which does
not work yet:

```toml
[dependencies]
microcore-runtime = { git = "https://github.com/rust-microcore/runtime-rs" }
microcore-audit-sdk = { git = "https://github.com/rust-microcore/audit-sdk-rs" }
```

A service connects only the parts it needs.

## Original (source of truth)
[github.com/go-microcore/audit-sdk](https://github.com/go-microcore/audit-sdk),
tag `v1.0.0-rc.6`. If anything diverges — the original's code is authoritative.

## Where to start
- **[`specs/project.md`](specs/project.md)** — the project rules, the original structure and
  the planned crates. Read it first.
- [`specs/audit-sdk.md`](specs/audit-sdk.md) — the draft spec of the SDK.
- `make check` — every check, the same as in CI.

## License

This project is licensed under the terms of the [MIT License](LICENSE).

Copyright (c) 2025 Microcore (the original, in Go)\
Copyright (c) 2026 rust-microcore (this port)
