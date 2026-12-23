# Cleanup Studio — Windows Disk & AI Model Analyzer

[![Tests](https://github.com/youuma1/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/youuma1/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/youuma1/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/youuma1/scoop-bucket/actions/workflows/excavator.yml)
[![Latest Release](https://img.shields.io/github/v/release/youuma1/cleanup-studio?label=release)](https://github.com/youuma1/cleanup-studio/releases/latest)

Official [Scoop](https://scoop.sh) bucket for [Cleanup Studio](https://github.com/youuma1/cleanup-studio) ([website](https://youuma1.github.io/cleanup-studio/) · [interactive demo](https://youuma1.github.io/cleanup-studio/demo/) · [v1.8.0 release](https://github.com/youuma1/cleanup-studio/releases/tag/v1.8.0)): a portable Windows Disk & AI Model Analyzer that runs without administrator privileges and collects zero telemetry.

## Installation

```powershell
scoop bucket add youuma1 https://github.com/youuma1/scoop-bucket
scoop install cleanup-studio
```

The manifest installs the self-contained `Standalone` build (`x64` or `ARM64`, currently `v1.8.0`), creates the `cleanup-studio` CLI shim, and adds a `Cleanup Studio` Start Menu shortcut.

## Verifying archive authenticity

The release binaries are **not** Windows Authenticode-signed. Before running or trusting an archive outside Scoop, verify its integrity and GitHub Actions build provenance:

1. Compare the archive's SHA-256 hash against the official `SHA256SUMS.txt` attached to the release:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\Standalone-x64.zip
   ```

2. Verify build provenance with GitHub Artifact Attestations (requires [GitHub CLI](https://cli.github.com/)):

   ```powershell
   gh attestation verify .\Standalone-x64.zip -R youuma1/cleanup-studio --signer-workflow youuma1/cleanup-studio/.github/workflows/release.yml
   ```

   Attestations confirm that the archive was built by the official release workflow in `youuma1/cleanup-studio`; they do not provide Windows Authenticode signing.
