# Método de criação de apps - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

Método prático e disciplinado para criar aplicações Android e Windows em casa, aprendido a duras penas com Biblioteca Lucas (2026-12-13). A ideia: compilar rápido sem entregar apps que não abrem.

## Princípios

1. **Executar antes de entregar.** Compilar, assinar e verificar hashes não prova que o app abre. Toda entrega é aberta pelo menos uma vez em emulador ou aparelho real e a tela principal é percorrida.
2. **Reproduzir antes de corrigir.** Sem stacktrace ou reprodução, cada correção é adivinhação. Tela de erro com detalhe técnico desde a primeira versão.
3. **Threads separados.** Rede, disco e parsing grande fora da thread de UI (`ExecutorService`); interface apenas na thread principal (`runOnUiThread`).
4. **Defesa contra falhas silenciosas.** try/catch em assets, rede e JSON; valores padrão seguros; `UncaughtExceptionHandler` que mostra o erro e fecha limpo.
5. **Segredos fora do repo.** Chaves de assinatura por ambiente ou armazenamento seguro; `*.jks`, `*.keystore`, `.env` no `.gitignore`; escaneamento antes de publicar.
6. **Dado público separado do interno.** Catálogos públicos no repo; filas, checkpoints e dados pessoais são gerados localmente e não são versionados.
7. **Linguagem segundo a peça.** Go para CLIs, serviços e binários Windows de um único arquivo; Java puro sem Gradle para APKs leves; Python para preparar/validar dados; Rust apenas se o desempenho exigir.

## Estrutura e documentos

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): os erros reais cometidos e como não repeti-los.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): lista de verificação antes de entregar qualquer app.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): rota de compilação manual aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): rota Windows com Go, Release do GitHub e assinatura.

## Como se usa

1. Antes de construir, leia os princípios e o documento de erros: são os golpes já pagos, não teoria.
2. Escolha a rota segundo a peça: Android sem Gradle (`docs/android-sin-gradle.md`) ou Windows com Go (`docs/windows-go.md`).
3. Compile, abra o app em emulador ou aparelho real e percorra a tela principal antes de entregar qualquer coisa.
4. Feche com a lista de `docs/checklist-entrega-app.md` completa e evidência da verificação, não apenas hashes.

## Repos de apps

- `biblioteca-lucas-mateo`: catálogo de livros + fila, Android, v2.3 funcionando.
- `gembridge-companion-go`: companion MCP em Go, binário Windows por Release.

## Estado e privacidade

Método vigente desde 2026-12-13. Sem dados pessoais, chaves nem tokens. Autor: Lucas Mateo Tabares Franco. Licença MIT.


---

<!-- m374-mapa-visual -->
## 🗺️ Mapa visual do repositório

[![Last commit](https://img.shields.io/github/last-commit/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps/commits) [![Repo size](https://img.shields.io/github/repo-size/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![Top language](https://img.shields.io/github/languages/top/iglm/metodo-creacion-apps?style=flat-square)](https://github.com/iglm/metodo-creacion-apps) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)

Este mapa resume só o que o repositório contém de verdade hoje: 27 arquivos na árvore, linguagem principal — e licença MIT. Os selos acima são dinâmicos do GitHub (último commit, tamanho e linguagem), não números escritos à mão; se o repo mudar, o selo muda sozinho.

### Arquitetura e fluxo, num relance

```mermaid
flowchart LR
  M["Método e erros documentados"]
  CH["Checklist de entrega"]
  D["App entregue e verificado"]
  V["Verificação e evidência"]
  M --> CH
  CH --> D
  D --> V
```

| O que você quer | Onde está | Como usar / entrar |
|---|---|---|
| Documentação (docs/) | [`docs/`](docs/) | Abra a pasta ou arquivo ligado e siga o seu README ou guia. |

### Formas, plataformas e versões reais

| Forma / plataforma | Onde está | Nota honesta |
|---|---|---|
| Guías | [docs/](docs/) | Detalhe passo a passo nas seções acima deste README. |

Autor: **Lucas Mateo Tabares Franco** · Licença MIT · Repositório: [`iglm/metodo-creacion-apps`](https://github.com/iglm/metodo-creacion-apps)

<!-- donaciones-lucas-mateo -->
## Apoie este projeto

Este projeto é gratuito e de código aberto sob a sua licença, e continuará sendo. Se ele for útil para você e quiser apoiar o trabalho de Lucas Mateo Tabares Franco, pode fazer uma doação voluntária. Doar não é requisito para usá-lo, não compra recursos nem suporte, e não muda a licença.

- **Binance Pay ID (UID da Binance):** `73300140`

<details>
<summary>Doação com criptomoedas</summary>

- **USDT (rede BEP20 / BNB Smart Chain):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (rede Bitcoin):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (rede Tron / TRC20; depósito mínimo >0,99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

Use apenas a rede indicada para cada ativo; enviar por outra rede pode causar a perda dos fundos.
</details>
