# antigravity-toolkit

Unified monorepo for **Google Antigravity** plugins and utilities, consolidating two standalone micro-repos into one versioned workspace.

## Packages

| Package | Description | Source |
| :--- | :--- | :--- |
| [`packages/agy-doctor`](./packages/agy-doctor) | One-command cross-platform health diagnostics for Google Antigravity | Merged from archived `Echoqili/agy-doctor` |
| [`packages/agent-guard`](./packages/agent-guard) | Zero-dependency safety gate and per-turn git checkpoints for Google Antigravity | Merged from archived `Echoqili/agent-guard` |

## Usage

Each package retains its original CLI, hooks, install scripts (`install.ps1` / `install.sh`), plugin manifest, and tests:

```bash
# Run tests across all packages
npm test

# Inspect or run individual packages
cd packages/agy-doctor
cd packages/agent-guard
```

## License

MIT License 漏 2026 Echoqili