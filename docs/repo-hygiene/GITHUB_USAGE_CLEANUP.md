# GitHub Usage Cleanup Checklist

This checklist documents the suspected causes when GitHub shows 100% usage, even though repository source size is moderate.

## What was hardened

The repository `.gitignore` now blocks common generated artifacts and local runtime state:

- .NET/Avalonia build output: `bin/`, `obj/`, `publish/`, `release/`, `dist/`, `artifacts/`
- Installer output: `*.zip`, `*.dmg`, `*.pkg`, `*.msi`, `*.msix`, `*.exe`, `*.app`
- NuGet packages: `*.nupkg`, `*.snupkg`
- Apple/Xcode output: `DerivedData/`, `.build/`, `*.dSYM`, `*.ipa`
- Local DB/log files: `*.db`, `*.sqlite`, `logs/`
- Secrets/local config: `.env`, `*.key`, `*.pem`, local `appsettings.*.json`

## Manual GitHub cleanup still required

The ChatGPT GitHub connector can update repository files and inspect repository metadata, but it does not expose GitHub Billing, Codespaces, Packages, Actions cache deletion, or account usage controls.

Check these pages manually:

1. GitHub Settings -> Billing and Licensing -> Usage
2. GitHub Settings -> Codespaces
3. Repository -> Actions -> Caches
4. Repository -> Actions -> Artifacts / old workflow runs
5. GitHub Packages / Container Registry
6. Git LFS usage, if enabled

## Most likely causes of 100% usage

For this project, the repository source size alone is unlikely to explain 100% usage. More likely causes are:

- Old Codespaces still stored
- GitHub Actions caches
- Large workflow artifacts from installer/build runs
- Package/container images
- Git LFS storage or bandwidth

## Project rule

Build outputs and installers belong in local build folders or explicit release assets, not in git history.

If a generated file is needed for distribution, publish it as a GitHub Release asset or external download artifact, not as a committed file.
