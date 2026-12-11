# armify-kiro

A PowerShell script that replaces the bundled x64 tooling inside **Kiro-CLI** with native **ARM64** equivalents.

> **Note:** Kiro-CLI itself remains an x64 binary and still runs under emulation. This script targets the tools it bundles and invokes — `bun.exe`, `rg.exe`, and (optionally) `node.exe` — replacing those with ARM64 builds for native performance where it counts.

Works on any Windows on ARM system — Snapdragon, NVIDIA, and Apple Silicon running Windows in a VM.

## What it does

Kiro-CLI bundles three x64 tools that run under emulation on ARM hardware. This script detects the version of each one already installed and downloads the matching ARM64 build:

| Binary | Source | Default |
|--------|--------|---------|
| `bun.exe` | [oven-sh/bun](https://github.com/oven-sh/bun) releases | Replaced |
| `rg.exe` (ripgrep) | [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) releases | Replaced |
| `node.exe` | [nodejs.org](https://nodejs.org) official ARM64 zip | Kept x64 (see below) |

Each binary is replaced in-place. No backup is kept — Kiro will restore the original x64 version if it runs a self-update, so just re-run this script after any Kiro update.

### Why node.exe stays x64

`node.exe` runs Kiro's v3 engine (KAS), which loads native addons into the node process. Those must match node's architecture. In kiro-cli 3.10.2, KAS ships `onnxruntime-node` with an x64 build only. The Knowledge tool uses it to run the `all-MiniLM-L6-v2` embedding model.

With an ARM64 node, v3 sessions start and run normally, but adding content to a knowledge base fails:

```
Failed to load onnxruntime-node: Cannot find module '../bin/napi-v3/win32/arm64/onnxruntime_binding.node'
```

So the script skips `node.exe` whenever KAS contains any non-ARM64 `.node` addon and lists the ones it found. Use `-Force` to replace it anyway if you don't use the Knowledge tool. The check runs on every launch of the script, so node will be swapped automatically once Kiro ships ARM64 addons.

`bun.exe` and `rg.exe` load no native addons, so they're safe to swap. Mixed architectures across processes are fine on Windows (x64 `kiro-cli.exe` → ARM64 `bun.exe` → x64 `node.exe`).

## Requirements

- Windows on ARM (ARM64)
- PowerShell 5.1+ (built into Windows — no additional install needed)
- Internet access (to download ARM64 builds)
- **Kiro-CLI closed.** Running binaries can't be replaced, so the script stops and lists the processes if any are running.

> **First run:** Kiro-CLI unpacks its bundled tools on first launch, not at install time. Run Kiro-CLI at least once before running this script, otherwise the binaries won't exist yet.

> **Security prompt:** If you downloaded the script, Windows marks it as coming from the internet, and PowerShell asks `[D] Do not run [R] Run once …` every time. `-ExecutionPolicy Bypass` doesn't help when Group Policy sets the policy. Remove the mark once with `Unblock-File .\armify-kiro.ps1`.

## Where Kiro keeps its tools

| kiro-cli version | Location |
|------------------|----------|
| 3.10 and later | `%LOCALAPPDATA%\Kiro-Cli\runtime\<version>-<id>\` (`bun.exe`, `node.exe`, `kas\`), marked done by a `.complete` file |
| Earlier | Directly in `%LOCALAPPDATA%\Kiro-Cli\` |

The script uses the newest `runtime\` folder that has a `.complete` marker, and falls back to the older layout if there isn't one. `rg.exe` is found under `kas\node_modules\@vscode\ripgrep-win32-x64\bin\`.

## Usage

```powershell
# Basic — replace bun and rg (node is kept x64 while KAS needs it)
.\armify-kiro.ps1

# Preview what would happen without making changes
.\armify-kiro.ps1 -WhatIf

# Force-replace even if already ARM64, and replace node despite x64 addons
.\armify-kiro.ps1 -Force

# Skip specific binaries
.\armify-kiro.ps1 -SkipRg
.\armify-kiro.ps1 -SkipNode -SkipBun

# Remove the binaries so Kiro-CLI unpacks fresh x64 originals on next launch
.\armify-kiro.ps1 -Remove

# Point to a custom Kiro-CLI directory
.\armify-kiro.ps1 -KiroDir "D:\Tools\Kiro-Cli"
```

## Parameters

| Parameter | Description |
|-----------|-------------|
| `-KiroDir` | Override the Kiro-CLI install path (default: `%LOCALAPPDATA%\Kiro-Cli`) |
| `-SkipNode` | Skip replacing `node.exe` |
| `-SkipBun` | Skip replacing `bun.exe` |
| `-SkipRg` | Skip replacing `rg.exe` |
| `-Force` | Replace binaries even if they are already ARM64, and replace `node.exe` even if KAS has x64-only addons |
| `-Remove` | Delete the binaries (and, on 3.10+, the runtime's `.complete` marker) so Kiro-CLI unpacks fresh x64 originals on next launch |
| `-WhatIf` | Dry run — show what would be replaced without doing it |

## How it works

1. Locates the Kiro-CLI directory and the current `runtime\<version>-<id>\` folder.
2. Stops if any Kiro-CLI process is running from that folder.
3. For each binary, reads the PE header to check the current architecture.
4. For `node.exe`, checks KAS for native addons that aren't ARM64.
5. Runs the binary with `--version` to detect the exact installed version.
6. Downloads the matching ARM64 release zip from the official source.
7. Verifies the downloaded binary is actually ARM64 before replacing.
8. Replaces the binary in-place and verifies the result.
9. Cleans up all temporary files.

The kiro-cli 3.10.2 launcher accepts the swapped `bun.exe` and `rg.exe` and does not re-extract them, even though `bun.exe`'s hash no longer matches the one embedded in `kiro-cli.exe`. Downloads are not checked against published checksums; the script only confirms the result is ARM64.

## Results (kiro-cli 3.10.2, Snapdragon X Elite)

- TUI startup, launch to ready, two warm runs each: 6.6 s and 6.4 s with x64 bun 1.4.5, 5.8 s and 5.8 s with ARM64 bun 1.4.5.
- The first launch after a swap can take noticeably longer, likely while Windows scans the new executable.

## Re-running after a Kiro update

Each kiro-cli update unpacks a new `runtime\<version>-<id>\` folder with stock x64 binaries. Just re-run the script:

```powershell
.\armify-kiro.ps1
```

The script always reads the currently installed version, so it will download the correct matching ARM64 build automatically.

Leftovers can build up under `runtime\`: a re-extract after `-Remove` moves the old folder aside as `.incoming-…-replaced-<version>-<id>`, and older versions leave `.lock` files. The script ignores them.

## License

MIT
