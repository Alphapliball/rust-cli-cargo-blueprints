# Rust Cli Cargo Blueprints

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Alphapliball%2Frust-cli-cargo-blueprints-0A66C2?logo=github)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Alphapliball/rust-cli-cargo-blueprints)

Production-ready AI coding agent skills for **Rust Cli Cargo Blueprints** (`ci-cd`, `cli`, `rust`, `rust-kit`, `tokio`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add Alphapliball/rust-cli-cargo-blueprints@ci-cd -y
node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add Alphapliball/rust-cli-cargo-blueprints -y
node .agents/skills/ci-cd/scripts/check-ci-cd.mjs --json
```

## Included Skills (5)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ci-cd`](./skills/ci-cd/SKILL.md)** | CI/CD Automation | [`check-ci-cd.mjs`](./skills/ci-cd/scripts/check-ci-cd.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@ci-cd -y` | Read-only CI/CD workflow architecture and local static auditing (`actionlint` and schema inspection) covering keyle... |
| 2 | **[`cli`](./skills/cli/SKILL.md)** | Developer CLI & Shell | [`check-cli.mjs`](./skills/cli/scripts/check-cli.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@cli -y` | Production developer CLI architecture enforcing strict stdout/stderr separation, deterministic exit codes, `--json`... |
| 3 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@rust -y` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 4 | **[`rust-kit`](./skills/rust-kit/SKILL.md)** | Systems & Async Rust | [`check-rust-kit.mjs`](./skills/rust-kit/scripts/check-rust-kit.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@rust-kit -y` | Production async Rust service kit implementing backpressured `tokio::sync::mpsc` worker pools, `Semaphore` concurre... |
| 5 | **[`tokio`](./skills/tokio/SKILL.md)** | Rust Backend | [`check-tokio.mjs`](./skills/tokio/scripts/check-tokio.mjs) | `npx -y skills add Alphapliball/rust-cli-cargo-blueprints@tokio -y` | Production Rust async backend architecture with Tokio covering `JoinSet` task ownership, `Semaphore` concurrency ba... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ci-cd/scripts/check-ci-cd.mjs --json
node skills/ci-cd/scripts/check-ci-cd.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
