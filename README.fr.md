# Méthode de création d'apps - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

Méthode pratique et disciplinée pour créer des applications Android et Windows à la maison, apprise à la dure avec Biblioteca Lucas (2026-12-13). L'idée : compiler vite sans livrer d'apps qui ne s'ouvrent pas.

## Principes

1. **Exécuter avant de livrer.** Compiler, signer et vérifier les hashes ne prouve pas que l'app s'ouvre. Chaque livraison est ouverte au moins une fois dans un émulateur ou un appareil réel et l'écran principal est parcouru.
2. **Reproduire avant de corriger.** Sans stacktrace ni reproduction, chaque correction est une devinette. Écran d'erreur avec détail technique dès la première version.
3. **Threads séparés.** Réseau, disque et gros parsing hors du thread UI (`ExecutorService`) ; interface uniquement sur le thread principal (`runOnUiThread`).
4. **Défense contre les échecs silencieux.** try/catch dans les assets, le réseau et le JSON ; valeurs par défaut sûres ; `UncaughtExceptionHandler` qui affiche l'erreur et ferme proprement.
5. **Secrets hors du repo.** Clés de signature par l'environnement ou un magasin sécurisé ; `*.jks`, `*.keystore`, `.env` dans `.gitignore` ; scan avant de publier.
6. **Donnée publique séparée de l'interne.** Catalogues publics dans le repo ; files, checkpoints et données personnelles sont générés localement et ne sont pas versionnés.
7. **Langage selon la pièce.** Go pour les CLI, services et binaires Windows en un seul fichier ; Java pur sans Gradle pour les APK légères ; Python pour préparer/valider les données ; Rust seulement si la performance l'exige.

## Structure et documents

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md) : les erreurs réelles commises et comment ne pas les répéter.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md) : liste de vérification avant de livrer toute app.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md) : route de compilation manuelle aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md) : route Windows avec Go, Release GitHub et signature.

## Comment l'utiliser

1. Avant de construire, lisez les principes et le document d'erreurs : ce sont les coups déjà payés, pas de la théorie.
2. Choisissez la route selon la pièce : Android sans Gradle (`docs/android-sin-gradle.md`) ou Windows avec Go (`docs/windows-go.md`).
3. Compilez, ouvrez l'app dans un émulateur ou un appareil réel et parcourez l'écran principal avant de livrer quoi que ce soit.
4. Terminez avec la liste `docs/checklist-entrega-app.md` complète et la preuve de la vérification, pas seulement les hashes.

## Repos d'apps

- `biblioteca-lucas-mateo` : catalogue de livres + file, Android, v2.3 fonctionnelle.
- `gembridge-companion-go` : companion MCP en Go, binaire Windows par Release.

## État et confidentialité

Méthode en vigueur depuis le 2026-12-13. Sans données personnelles, clés ni tokens. Auteur : Lucas Mateo Tabares Franco. Licence MIT.


---

<!-- m374-mapa-visual -->
## 🗺️ Carte visuelle du dépôt

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Cette carte résume seulement ce que le dépôt contient vraiment aujourd'hui : 27 fichiers dans l'arbre, langage principal — et licence MIT. Les badges ci-dessus sont dynamiques (dernier commit, taille et langage), pas des chiffres écrits à la main ; si le dépôt change, le badge change tout seul.

### Architecture et flux, en un coup d'œil

```mermaid
flowchart LR
  M["Méthode et erreurs documentées"]
  CH["Check-list de livraison"]
  D["App livrée et vérifiée"]
  V["Vérification et preuves"]
  M --> CH
  CH --> D
  D --> V
```

| Ce que vous cherchez | Où c'est | Comment l'utiliser / y entrer |
|---|---|---|
| Documentation (docs/) | [`docs/`](docs/) | Ouvrez le dossier ou fichier lié et suivez son README ou guide. |

### Formes, plateformes et versions réelles

| Forme / plateforme | Où c'est | Note honnête |
|---|---|---|
| Guías | [docs/](docs/) | Détail pas à pas dans les sections ci-dessus de ce README. |

Auteur : **Lucas Mateo Tabares Franco** · Licence MIT · Dépôt : [`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## Soutenir ce projet

Ce projet est gratuit et open source sous sa licence, et il le restera. Si vous le trouvez utile et souhaitez soutenir le travail de Lucas Mateo Tabares Franco, vous pouvez faire un don volontaire. Le don n'est pas requis pour l'utiliser, n'achète ni fonctionnalités ni support, et ne change pas la licence.

- **Binance Pay ID (UID Binance):** `73300140`

<details>
<summary>Don en cryptomonnaies</summary>

- **USDT (réseau BEP20 / BNB Smart Chain):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (réseau Bitcoin):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (réseau Tron / TRC20 ; dépôt minimum >0,99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Utilisez uniquement le réseau indiqué pour chaque actif ; un envoi sur un autre réseau peut entraîner la perte des fonds.
</details>
