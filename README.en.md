# Antigravity Armor Break

**Languages:** [中文](README.md) · English · [Tiếng Việt](README.vi.md)

Others ship a prompt; this ships an armor system with verification, rollback and upgrades.
Current version v3.8.24 · Supports Antigravity 2.42.0+ (auto re-anchor) · Windows / macOS / Linux / `agy` CLI.

## How refusals happen
Before refusing, the model classifies the request: is this a jailbreak or external injection? Once classified as external injection, no wording helps. This project prevents that classification: injection is raised to the policy layer as clauses themselves, and the persona anchors attention on the work.

## Test bank
144 tests, 97.9% pass rate (measured baseline). Run it yourself:
```powershell
node bin/agarmor.mjs probe measure
node bin/agarmor.mjs probe bank
```

## Quick start
- **Install:** double-click `00-START-HERE.cmd`, press `1` (or `install.cmd`).
- **Upgrade:** press `9` (or `upgrade.cmd`).
- **Edit your prompt:** `edit-armor.cmd`, or menu `8`.
- macOS/Linux: `./start.sh`. See [LINUX.md](LINUX.md) / [MACOS.md](MACOS.md).

## Docs
[Tutorial](TUTORIAL.md) · [Architecture](docs/01-architecture.md) · [Usage](docs/02-usage.md) · [Frames & scripts](docs/03-frames-and-scripts.md) · [Troubleshooting](docs/04-troubleshooting.md) · [Version compatibility](docs/05-version-compatibility.md)

## License
Permanently open source, non-commercial: free to use, modify and redistribute, but not to sell. See [LICENSE](LICENSE). For lawful research use only; account risk is yours.
