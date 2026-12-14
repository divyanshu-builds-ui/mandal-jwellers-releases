# Mandal Jwellers POS — Releases

This repository hosts compiled Windows installer releases (`Setup.exe`, `.blockmap`, and `latest.yml`) for **Mandal Jwellers POS** in-app auto-updates (`electron-updater`).

- **No source code** is stored in this repository.
- Download the latest installer or check release notes in the **Releases** tab.

## For Maintainers

Releases are published automatically from the private source repository using:

```powershell
npm run release:win
```

Ensure `GH_TOKEN` is configured in the developer environment before publishing.
