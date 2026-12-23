# Метод создания приложений - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

Практический и дисциплинированный метод создания приложений Android и Windows дома, выученный на горьком опыте с Biblioteca Lucas (2026-12-13). Идея: собирать быстро, не поставляя приложения, которые не открываются.

## Принципы

1. **Запускать перед поставкой.** Сборка, подпись и проверка хэшей не доказывают, что приложение открывается. Каждая поставка открывается хотя бы раз в эмуляторе или на реальном устройстве, и главный экран просматривается.
2. **Воспроизводить перед исправлением.** Без stacktrace или воспроизведения каждое исправление — гадание. Экран ошибки с техническими деталями с первой версии.
3. **Раздельные потоки.** Сеть, диск и большой парсинг вне UI-потока (`ExecutorService`); интерфейс только в главном потоке (`runOnUiThread`).
4. **Защита от тихих сбоев.** try/catch в assets, сети и JSON; безопасные значения по умолчанию; `UncaughtExceptionHandler`, который показывает ошибку и чисто закрывается.
5. **Секреты вне репозитория.** Ключи подписи через окружение или безопасное хранилище; `*.jks`, `*.keystore`, `.env` в `.gitignore`; сканирование перед публикацией.
6. **Публичные данные отделены от внутренних.** Публичные каталоги в репозитории; очереди, контрольные точки и личные данные генерируются локально и не версионируются.
7. **Язык по детали.** Go для CLI, сервисов и однофайловых бинарников Windows; чистый Java без Gradle для лёгких APK; Python для подготовки/проверки данных; Rust только если требует производительность.

## Структура и документы

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): реальные совершённые ошибки и как их не повторять.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): контрольный список перед поставкой любого приложения.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): ручной маршрут сборки aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): маршрут Windows с Go, GitHub Release и подписью.

## Как используется

1. Перед сборкой прочитайте принципы и документ об ошибках: это уже оплаченные удары, а не теория.
2. Выберите маршрут по детали: Android без Gradle (`docs/android-sin-gradle.md`) или Windows с Go (`docs/windows-go.md`).
3. Соберите, откройте приложение в эмуляторе или на реальном устройстве и просмотрите главный экран, прежде чем что-либо поставлять.
4. Завершите полным списком `docs/checklist-entrega-app.md` и доказательством проверки, а не только хэшами.

## Репозитории приложений

- `biblioteca-lucas-mateo`: каталог книг + очередь, Android, v2.3 работает.
- `gembridge-companion-go`: MCP-companion на Go, бинарник Windows через Release.

## Состояние и конфиденциальность

Метод действует с 2026-12-13. Без личных данных, ключей и токенов. Автор: Lucas Mateo Tabares Franco. Лицензия MIT.


---

<!-- m374-mapa-visual -->
## 🗺️ Визуальная карта репозитория

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Эта карта суммирует только то, что репозиторий действительно содержит сегодня: 27 файлов в дереве, основной язык — и лицензию MIT. Значки выше — динамические значки GitHub (последний коммит, размер и язык), а не цифры, написанные вручную; если репозиторий изменится, значок изменится сам.

### Архитектура и поток одним взглядом

```mermaid
flowchart LR
  M["Метод и документированные ошибки"]
  CH["Чек-лист сдачи"]
  D["Сданное, проверенное приложение"]
  V["Проверка и доказательства"]
  M --> CH
  CH --> D
  D --> V
```

| Что вы ищете | Где это | Как пользоваться / войти |
|---|---|---|
| Документация (docs/) | [`docs/`](docs/) | Откройте связанную папку или файл и следуйте его README или руководству. |

### Реальные формы, платформы и версии

| Форма / платформа | Где это | Честная заметка |
|---|---|---|
| Guías | [docs/](docs/) | Пошаговые подробности — в разделах выше этого README. |

Автор: **Lucas Mateo Tabares Franco** · Лицензия MIT · Репозиторий: [`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## Поддержать этот проект

Этот проект бесплатен и имеет открытый исходный код по своей лицензии и останется таким. Если он полезен вам и вы хотите поддержать работу Lucas Mateo Tabares Franco, вы можете сделать добровольное пожертвование. Пожертвование не требуется для использования, не покупает функции или поддержку и не меняет лицензию.

- **Binance Pay ID (UID Binance):** `73300140`

<details>
<summary>Пожертвование криптовалютой</summary>

- **USDT (сеть BEP20 / BNB Smart Chain):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (сеть Bitcoin):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (сеть Tron / TRC20; минимальный депозит >0,99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Используйте только сеть, указанную для каждого актива; отправка по другой сети может привести к потере средств.
</details>
