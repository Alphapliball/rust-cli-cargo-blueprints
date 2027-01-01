# rust-cli-cargo-blueprints — Workspace Agent Instructions

## Step 1 — Mandatory Workspace Baseline Check

Before generating, editing, or reviewing code in this workspace, run the bundled baseline verification script:

```console
node skills/rust/scripts/check-rust.mjs --json
```

If installed via `npx skills add Alphapliball/rust-cli-cargo-blueprints`, run:

```console
node .agents/skills/rust/scripts/check-rust.mjs --json
```
