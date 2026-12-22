# StreamFlix Development Builds & Legacy Archive

Dedicated release and plugin catalog repository for **StreamFlix** development pre-release builds and archived pre-1.0 releases.

This repository is intentionally separated from [streamflix-dev/jellyfin-streamflix](https://github.com/streamflix-dev/jellyfin-streamflix) so users watching the main repository only receive notifications for stable `1.0+` releases.

> **Source code, issue tracking, pull requests, and documentation live in [streamflix-dev/jellyfin-streamflix](https://github.com/streamflix-dev/jellyfin-streamflix).**

---

## Install the Development Channel in Jellyfin

1. Open **Jellyfin Dashboard → Plugins → Repositories → `+`**.
2. Name the repository (for example, **StreamFlix Dev**) and enter the manifest URL:

```text
https://raw.githubusercontent.com/streamflix-dev/streamflix-dev-builds/main/manifest.json
```

3. Open **Plugins → Catalog**, install or update **StreamFlix** to the latest development version, and **restart Jellyfin**.

For manual installation or historical pre-1.0 builds, download the matching `.zip` archive from **[Releases](https://github.com/streamflix-dev/streamflix-dev-builds/releases)**.

> **Note:** Development builds track the [`dev`](https://github.com/streamflix-dev/jellyfin-streamflix/tree/dev) branch and may include work-in-progress features ahead of stable releases. Back up your StreamFlix configuration in **Admin Console → System & Backup** before testing pre-release builds.

---

## Supported Server Matrix

| Jellyfin Server | Target ABI | Runtime | Package |
| :--- | :--- | :--- | :--- |
| **12.x** | `12.0.0.0` | .NET 10.0 | `Jellyfin.Plugin.StreamFlix_*_12.0.0.zip` |
| **10.11.x** | `10.11.0.0` | .NET 9.0 | `Jellyfin.Plugin.StreamFlix_*_10.11.0.zip` |
| **10.9.x – 10.10.x** | `10.9.0.0` / `10.10.0.0` | .NET 8.0 | `Jellyfin.Plugin.StreamFlix_*_10.9.0.zip` |

---

## Switching Back to Stable

To return to stable releases, remove this repository in **Jellyfin Dashboard → Plugins → Repositories** and use the official Stable Channel URL:

```text
https://raw.githubusercontent.com/streamflix-dev/jellyfin-streamflix/main/manifest.json
```

---

## Links

- **Main Repository & Source Code:** [streamflix-dev/jellyfin-streamflix](https://github.com/streamflix-dev/jellyfin-streamflix)
- **Active Development Branch:** [streamflix-dev/jellyfin-streamflix (`dev`)](https://github.com/streamflix-dev/jellyfin-streamflix/tree/dev)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/streamflix-dev/jellyfin-streamflix/issues)
- **Documentation & Error Codes:** [GitHub Wiki](https://github.com/streamflix-dev/jellyfin-streamflix/wiki)
- **License:** [GNU General Public License v3.0](LICENSE)
