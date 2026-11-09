# Ergonomic Command-Line Tools in Rust with Tokio & Cross-Target CI

Ergonomic Command-Line Tools in Rust with Tokio & Cross-Target CI — production Agent Skills (rust, cli, tokio, rust-kit, ci-cd) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `Alphapliball/rust-cli-cargo-blueprints`
- **Skills**: 5 domain-native Agent Skills
- **Stacks**: GitHub Actions OIDC / Immutable OCI Digests, SPDX SBOM & SLSA Attestations (1), Go Standard Library CLI (`flag`, `context`, JSON/Human Streams & Exit Codes) (1), Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror (1), Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) (1), Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Alphapliball/rust-cli-cargo-blueprints
```

List available skills or install specific skills selectively:

```bash
npx skills add Alphapliball/rust-cli-cargo-blueprints --list
npx skills add Alphapliball/rust-cli-cargo-blueprints --skill rust
npx skills add Alphapliball/rust-cli-cargo-blueprints --skill rust --skill cli
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`rust`](./skills/rust/SKILL.md) | Rust | Memory-Safe Systems Backend Languages | Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx skills add Alphapliball/rust-cli-cargo-blueprints --skill rust` |
| 2 | [`cli`](./skills/cli/SKILL.md) | CLI | Developer CLI & Shell | Go Standard Library CLI (`flag`, `context`, JSON/Human Streams & Exit Codes) | [`check-cli.mjs`](./skills/cli/scripts/check-cli.mjs) | `npx skills add Alphapliball/rust-cli-cargo-blueprints --skill cli` |
| 3 | [`tokio`](./skills/tokio/SKILL.md) | Tokio | Rust Backend | Rust / Tokio Structured Concurrency (`JoinSet`, `Semaphore` & `CancellationToken`) | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx skills add Alphapliball/rust-cli-cargo-blueprints --skill tokio` |
| 4 | [`rust-kit`](./skills/rust-kit/SKILL.md) | Rust Kit | Systems & Async Rust | Rust / Tokio Bounded MPSC, Semaphore Backpressure, CancellationToken & thiserror | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx skills add Alphapliball/rust-cli-cargo-blueprints --skill rust-kit` |
| 5 | [`ci-cd`](./skills/ci-cd/SKILL.md) | CI/CD | CI/CD Automation | GitHub Actions OIDC / Immutable OCI Digests, SPDX SBOM & SLSA Attestations | [`check-ci-cd.mjs`](./skills/ci-cd/scripts/check-ci-cd.mjs) | `npx skills add Alphapliball/rust-cli-cargo-blueprints --skill ci-cd` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`rust`](./skills/rust/SKILL.md) | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, checked integer arithmetic, structured `Error` enums, and clippy lint hygiene. | [Architecture](./skills/rust/references/architecture-rules.md) · [Checklist](./skills/rust/references/verification-checklist.md) |
| [`cli`](./skills/cli/SKILL.md) | Production developer CLI architecture enforcing strict stdout/stderr separation, deterministic exit codes, `--json` machine output, `NO_COLOR` compliance, signal cancellation, and composable subcommand ergonomics. | [Architecture](./skills/cli/references/architecture-rules.md) · [Checklist](./skills/cli/references/verification-checklist.md) |
| [`tokio`](./skills/tokio/SKILL.md) | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency backpressure, cancellation-safe `select!`, and graceful shutdown drains. | [Architecture](./skills/tokio/references/architecture-rules.md) · [Checklist](./skills/tokio/references/verification-checklist.md) |
| [`rust-kit`](./skills/rust-kit/SKILL.md) | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurrency limits, `CancellationToken` graceful drain, and panic-free `thiserror` domains. | [Architecture](./skills/rust-kit/references/architecture-rules.md) · [Checklist](./skills/rust-kit/references/verification-checklist.md) |
| [`ci-cd`](./skills/ci-cd/SKILL.md) | Production CI/CD delivery architecture centered on keyless OIDC cloud federation, immutable digest-pinned artifacts, reproducible builds, SPDX SBOM generation, and cryptographically signed SLSA build provenance. | [Architecture](./skills/ci-cd/references/architecture-rules.md) · [Checklist](./skills/ci-cd/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
rust-cli-cargo-blueprints/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── rust/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-rust.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/rust/scripts/check-rust.mjs
node skills/rust/scripts/check-rust.mjs --json --cwd .
node skills/rust/scripts/check-rust.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Alpha Pliba. See [LICENSE](./LICENSE).
