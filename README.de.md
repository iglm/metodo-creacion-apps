# Methode zur App-Erstellung - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

Praktische und disziplinierte Methode zum Erstellen von Android- und Windows-Anwendungen zu Hause, auf die harte Tour mit Biblioteca Lucas gelernt (2026-12-13). Die Idee: schnell kompilieren, ohne Apps zu liefern, die sich nicht öffnen.

## Prinzipien

1. **Vor der Lieferung ausführen.** Kompilieren, Signieren und Hashes prüfen beweist nicht, dass sich die App öffnet. Jede Lieferung wird mindestens einmal im Emulator oder auf einem echten Gerät geöffnet und der Hauptbildschirm durchlaufen.
2. **Vor dem Reparieren reproduzieren.** Ohne Stacktrace oder Reproduktion ist jede Reparatur ein Ratespiel. Fehlerbildschirm mit technischen Details ab der ersten Version.
3. **Getrennte Threads.** Netzwerk, Festplatte und großes Parsen außerhalb des UI-Threads (`ExecutorService`); Oberfläche nur im Hauptthread (`runOnUiThread`).
4. **Abwehr gegen stille Fehler.** try/catch in Assets, Netzwerk und JSON; sichere Standardwerte; `UncaughtExceptionHandler`, der den Fehler zeigt und sauber schließt.
5. **Geheimnisse außerhalb des Repos.** Signaturschlüssel über Umgebung oder sicheren Speicher; `*.jks`, `*.keystore`, `.env` in `.gitignore`; Scan vor der Veröffentlichung.
6. **Öffentliche Daten getrennt von internen.** Öffentliche Kataloge im Repo; Warteschlangen, Checkpoints und persönliche Daten werden lokal erzeugt und nicht versioniert.
7. **Sprache nach dem Teil.** Go für CLIs, Dienste und Windows-Binärdateien aus einer Datei; reines Java ohne Gradle für leichte APKs; Python zum Vorbereiten/Validieren von Daten; Rust nur, wenn die Leistung es erfordert.

## Struktur und Dokumente

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): die tatsächlich begangenen Fehler und wie man sie nicht wiederholt.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): Checkliste vor der Lieferung jeder App.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): manuelle Kompilierungsroute aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): Windows-Route mit Go, GitHub Release und Signierung.

## Wie man sie verwendet

1. Lies vor dem Bauen die Prinzipien und das Fehlerdokument: Es sind die bereits bezahlten Schläge, keine Theorie.
2. Wähle die Route nach dem Teil: Android ohne Gradle (`docs/android-sin-gradle.md`) oder Windows mit Go (`docs/windows-go.md`).
3. Kompiliere, öffne die App im Emulator oder auf einem echten Gerät und durchlaufe den Hauptbildschirm, bevor du etwas lieferst.
4. Schließe mit der vollständigen Liste `docs/checklist-entrega-app.md` und Nachweis der Überprüfung, nicht nur Hashes.

## App-Repos

- `biblioteca-lucas-mateo`: Buchkatalog + Warteschlange, Android, v2.3 funktioniert.
- `gembridge-companion-go`: MCP-Companion in Go, Windows-Binärdatei per Release.

## Status und Datenschutz

Methode seit 2026-12-13 in Kraft. Keine persönlichen Daten, Schlüssel oder Tokens. Autor: Lucas Mateo Tabares Franco. MIT-Lizenz.


---

<!-- m374-mapa-visual -->
## 🗺️ Visuelle Karte des Repositorys

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Diese Karte fasst nur zusammen, was das Repository heute wirklich enthält: 27 Dateien im Baum, Hauptsprache — und Lizenz MIT. Die Badges oben sind dynamische GitHub-Badges (letzter Commit, Größe und Sprache), keine handgeschriebenen Zahlen; ändert sich das Repo, ändert sich das Badge von selbst.

### Architektur und Ablauf auf einen Blick

```mermaid
flowchart LR
  M["Methode und dokumentierte Fehler"]
  CH["Übergabe-Checkliste"]
  D["Gelieferte, geprüfte App"]
  V["Prüfung und Belege"]
  M --> CH
  CH --> D
  D --> V
```

| Was du suchst | Wo es ist | Wie man es nutzt / hineinkommt |
|---|---|---|
| Dokumentation (docs/) | [`docs/`](docs/) | Öffne den verlinkten Ordner oder die Datei und folge der eigenen README oder Anleitung. |

### Echte Formen, Plattformen und Versionen

| Form / Plattform | Wo es ist | Ehrliche Notiz |
|---|---|---|
| Guías | [docs/](docs/) | Schritt-für-Schritt-Details in den Abschnitten oben in dieser README. |

Autor: **Lucas Mateo Tabares Franco** · Lizenz MIT · Repository: [`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## Dieses Projekt unterstützen

Dieses Projekt ist unter seiner Lizenz kostenlos und Open Source und wird es bleiben. Wenn es dir nützlich ist und du die Arbeit von Lucas Mateo Tabares Franco unterstützen möchtest, kannst du freiwillig spenden. Eine Spende ist keine Voraussetzung für die Nutzung, kauft keine Funktionen oder keinen Support und ändert die Lizenz nicht.

- **Binance Pay ID (Binance-UID):** `73300140`

<details>
<summary>Kryptowährungs-Spende</summary>

- **USDT (BEP20- / BNB-Smart-Chain-Netzwerk):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (Bitcoin-Netzwerk):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (Tron- / TRC20-Netzwerk; Mindesteinzahlung >0,99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Verwende nur das für jeden Vermögenswert angegebene Netzwerk; das Senden über ein anderes Netzwerk kann zum Verlust der Mittel führen.
</details>
