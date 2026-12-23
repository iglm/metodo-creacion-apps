# App creation method - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

Practical and disciplined method for creating Android and Windows applications at home, learned the hard way with Biblioteca Lucas (2026-12-13). The idea: build fast without delivering apps that do not open.

## Principles

1. **Run before delivering.** Building, signing and verifying hashes does not prove the app opens. Every delivery is opened at least once in an emulator or real device and the main screen is walked through.
2. **Reproduce before fixing.** Without a stacktrace or reproduction, every fix is a guess. Error screen with technical detail from the first version.
3. **Separate threads.** Network, disk and large parsing off the UI thread (`ExecutorService`); interface only on the main thread (`runOnUiThread`).
4. **Defense against silent failures.** try/catch in assets, network and JSON; safe default values; `UncaughtExceptionHandler` that shows the error and closes cleanly.
5. **Secrets outside the repo.** Signing keys through the environment or secure store; `*.jks`, `*.keystore`, `.env` in `.gitignore`; scan before publishing.
6. **Public data separated from internal.** Public catalogs in the repo; queues, checkpoints and personal data are generated locally and are not versioned.
7. **Language according to the piece.** Go for CLIs, services and single-file Windows binaries; pure Java without Gradle for lightweight APKs; Python to prepare/validate data; Rust only if performance demands it.

## Structure and documents

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): the real mistakes made and how not to repeat them.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): checklist before delivering any app.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): manual build route aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): Windows route with Go, GitHub Release and signing.

## How it is used

1. Before building, read the principles and the errors document: they are the blows already paid for, not theory.
2. Choose the route according to the piece: Android without Gradle (`docs/android-sin-gradle.md`) or Windows with Go (`docs/windows-go.md`).
3. Build, open the app in an emulator or real device and walk through the main screen before delivering anything.
4. Close with the complete `docs/checklist-entrega-app.md` list and evidence of verification, not only hashes.

## App repos

- `biblioteca-lucas-mateo`: book catalog + queue, Android, v2.3 working.
- `gembridge-companion-go`: MCP companion in Go, Windows binary via Release.

## Status and privacy

Method in force since 2026-12-13. No personal data, keys or tokens. Author: Lucas Mateo Tabares Franco. MIT license.


---

<!-- m374-mapa-visual -->
## 🗺️ Visual map of the repository

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

This map summarises only what the repository really contains today: 27 files in the tree, main language — and MIT licence. The badges above are dynamic GitHub badges (last commit, size and language), not hand-written figures; if the repo changes, the badge changes by itself.

### Architecture and flow at a glance

```mermaid
flowchart LR
  M["Method and documented mistakes"]
  CH["Delivery checklist"]
  D["Delivered, verified app"]
  V["Verification and evidence"]
  M --> CH
  CH --> D
  D --> V
```

| What you want | Where it is | How to use it / get in |
|---|---|---|
| Documentation (docs/) | [`docs/`](docs/) | Open the linked folder or file and follow its own README or guide. |

### Real forms, platforms and versions

| Form / platform | Where it is | Honest note |
|---|---|---|
| Guías | [docs/](docs/) | Step-by-step detail in the sections above in this README. |

Author: **Lucas Mateo Tabares Franco** · MIT licence · Repository: [`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## Support this project

This project is free and open source under its license, and it will stay that way. If you find it useful and want to support the work of Lucas Mateo Tabares Franco, you may make a voluntary donation. Donating is not required to use it, does not buy features or support, and does not change the license.

- **Binance Pay ID (Binance UID):** `73300140`

<details>
<summary>Cryptocurrency donation</summary>

- **USDT (BEP20 / BNB Smart Chain network):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (Bitcoin network):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (Tron / TRC20 network; minimum deposit >0.99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Use only the network shown for each asset; sending on another network may cause loss of funds.
</details>
