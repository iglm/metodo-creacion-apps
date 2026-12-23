# 应用创建方法 - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

在家创建 Android 和 Windows 应用的实用且有纪律的方法，是从 Biblioteca Lucas（2026-12-13）的惨痛教训中学到的。想法是：快速构建，但不交付打不开的应用。

## 原则

1. **交付前先运行。**构建、签名和验证哈希并不能证明应用能打开。每次交付至少在模拟器或真机上打开一次，并浏览主屏幕。
2. **修复前先复现。**没有堆栈跟踪或复现，每次修复都是猜测。从第一个版本起就有带技术细节的错误屏幕。
3. **线程分离。**网络、磁盘和大型解析不在 UI 线程上（`ExecutorService`）；界面只在主线程上（`runOnUiThread`）。
4. **防御静默失败。**在 assets、网络和 JSON 中使用 try/catch；安全的默认值；`UncaughtExceptionHandler` 显示错误并干净关闭。
5. **秘密在仓库之外。**签名密钥通过环境或安全存储；`*.jks`、`*.keystore`、`.env` 在 `.gitignore` 中；发布前扫描。
6. **公开数据与内部数据分离。**公开目录在仓库中；队列、检查点和个人数据在本地生成，不纳入版本控制。
7. **根据部件选择语言。**Go 用于 CLI、服务和单文件 Windows 二进制文件；纯 Java 无 Gradle 用于轻量 APK；Python 用于准备/验证数据；仅当性能要求时才用 Rust。

## 结构和文档

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md)：犯过的真实错误以及如何不重复。
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md)：交付任何应用前的检查清单。
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md)：手动构建路线 aapt2/javac/d8/zipalign/apksigner。
- [docs/windows-go.md](docs/windows-go.md)：使用 Go、GitHub Release 和签名的 Windows 路线。

## 如何使用

1. 构建前，阅读原则和错误文档：那是已经付出的代价，不是理论。
2. 根据部件选择路线：无 Gradle 的 Android（`docs/android-sin-gradle.md`）或使用 Go 的 Windows（`docs/windows-go.md`）。
3. 构建，在模拟器或真机上打开应用，在交付任何东西之前浏览主屏幕。
4. 以完整的 `docs/checklist-entrega-app.md` 清单和验证证据结束，而不仅仅是哈希。

## 应用仓库

- `biblioteca-lucas-mateo`：图书目录 + 队列，Android，v2.3 运行中。
- `gembridge-companion-go`：Go 的 MCP companion，通过 Release 提供 Windows 二进制文件。

## 状态和隐私

方法自 2026-12-13 起生效。无个人数据、密钥或令牌。作者：Lucas Mateo Tabares Franco。MIT 许可证。


---

<!-- m374-mapa-visual -->
## 🗺️ 仓库可视化地图

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

这张地图只总结仓库今天真实包含的内容：树中 27 个文件、主要语言 —、许可证 MIT。上方徽章是 GitHub 动态徽章（最后提交、大小和语言），不是手写数字；仓库变化时徽章会自动变化。

### 架构与流程一览

```mermaid
flowchart LR
  M["方法与已记录的错误"]
  CH["交付清单"]
  D["已交付并验证的应用"]
  V["验证与证据"]
  M --> CH
  CH --> D
  D --> V
```

| 你想找什么 | 在哪里 | 如何使用／进入 |
|---|---|---|
| 文档（docs/） | [`docs/`](docs/) | 打开链接的文件夹或文件，并按其 README 或指南操作。 |

### 真实的形态、平台与版本

| 形态／平台 | 在哪里 | 诚实说明 |
|---|---|---|
| Guías | [docs/](docs/) | 本 README 上方章节有逐步详情。 |

作者：**Lucas Mateo Tabares Franco** · 许可证 MIT · 仓库：[`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## 支持这个项目

本项目在其许可证下免费且开源，并将一直如此。如果你觉得它有用，并想支持 Lucas Mateo Tabares Franco 的工作，可以自愿捐赠。捐赠不是使用它的必要条件，不会购买功能或支持，也不会改变许可证。

- **Binance Pay ID（Binance UID）:** `73300140`

<details>
<summary>加密货币捐赠</summary>

- **USDT（BEP20 / BNB Smart Chain 网络）:** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC（Bitcoin 网络）:** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX（Tron / TRC20 网络；最低存款 >0.99 TRX）:** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

请仅使用每个资产所示的网络；通过其他网络发送可能导致资金损失。
</details>
