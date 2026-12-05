# KRSQ Workspace

KRSQ Workspace is a Windows desktop application I started building to make everyday PC tasks easier. Instead of switching between several utilities, I wanted a single place for system monitoring, workspace management and small automation tasks.

## What the project is about

The original alpha introduced the following areas:

- A system dashboard with CPU, memory, GPU, disk and network information.
- Desktop widgets and quick access to system information.
- Keyboard shortcuts for working with multiple monitors.
- Workspace profiles and automation scenarios.
- A local assistant with optional OpenAI-compatible API integration.

The application is primarily designed for Windows 11. Windows 10 support may vary. Some features are experimental and may change between builds.

## Download

The current version listed in the update manifest is **0.3.11 (beta)**.

- [GitHub releases](https://github.com/KristinaVin7/workspace/releases)
- [Beta executable](https://github.com/krsql/workspace/releases/download/beta/KRSQ.Workspace.exe)

Download the available Windows build from the release assets. The update manifest, [`update.json`](update.json), contains the version, download URL and SHA-256 checksum.

You can check the downloaded executable against the checksum in the manifest using PowerShell:

```powershell
Get-FileHash .\KRSQ.Workspace.exe -Algorithm SHA256
```

## Project status

KRSQ Workspace is a personal project and is still in development. The public repository currently serves as a distribution and update channel. The complete application source code is not documented as publicly available here.

## Feedback

If you encounter a bug or have an idea for a useful feature, feel free to [open an issue](https://github.com/KristinaVin7/workspace/issues). Please include your Windows version and a short description of the problem. Remove any personal information, credentials or sensitive logs before posting.
