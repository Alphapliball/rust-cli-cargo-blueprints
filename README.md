# Rust Cli Cargo Blueprints

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Alphapliball%2Frust-cli-cargo-blueprints-0A66C2?logo=github)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)

Production-ready AI coding agent skills for **Rust Cli Cargo Blueprints** (`rust`, `cli`, `tokio`, `rust-kit`, `ci-cd`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Alphapliball/rust-cli-cargo-blueprints@rust -y && node .agents/skills/rust/scripts/check-rust.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Alphapliball/rust-cli-cargo-blueprints -y && node .agents/skills/rust/scripts/check-rust.mjs --json
npx -y skills add Alphapliball/rust-cli-cargo-blueprints --skill rust --skill cli -y && node .agents/skills/rust/scripts/check-rust.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@rust -y && node .agents/skills/rust/scripts/check-rust.mjs --json` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 2 | **[`cli`](./skills/cli/SKILL.md)** | Developer CLI & Shell | [`check-cli.mjs`](./skills/cli/scripts/check-cli.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@cli -y && node .agents/skills/cli/scripts/check-cli.mjs --json` | Production developer CLI architecture enforcing strict stdout/stderr separation, deterministic exit codes, `--json`... |
| 3 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@tokio -y && node .agents/skills/tokio/scripts/check-tokio.mjs --json` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |
| 4 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@rust-kit -y && node .agents/skills/rust-kit/scripts/check-rust-kit.mjs --json` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 5 | **[`ci-cd`](./skills/ci-cd/SKILL.md)** | CI/CD Automation | [`check-ci-cd.mjs`](./skills/ci-cd/scripts/check-ci-cd.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@ci-cd -y && node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json` | Production CI/CD delivery architecture centered on keyless OIDC cloud federation, immutable digest-pinned artifacts... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/rust/scripts/check-rust.mjs --json
node skills/rust/scripts/check-rust.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
