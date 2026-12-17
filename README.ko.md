# 앱 제작 방법 - Lucas Mateo Tabares Franco

**Idiomas / Languages:** [Español](README.md) · [English](README.en.md) · [中文（简体）](README.zh-CN.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [हिन्दी](README.hi.md)

집에서 Android 및 Windows 애플리케이션을 만드는 실용적이고 규율 있는 방법, Biblioteca Lucas(2026-12-13)에서 혹독하게 배웠습니다. 아이디어: 열리지 않는 앱을 전달하지 않으면서 빠르게 빌드하기.

## 원칙

1. **전달 전에 실행하기.** 빌드, 서명, 해시 검증은 앱이 열린다는 것을 증명하지 않습니다. 모든 전달물은 에뮬레이터나 실제 기기에서 최소 한 번 열리고 메인 화면을 살펴봅니다.
2. **고치기 전에 재현하기.** 스택트레이스나 재현이 없으면 모든 수정은 추측입니다. 첫 버전부터 기술 세부사항이 있는 오류 화면.
3. **스레드 분리.** 네트워크, 디스크, 큰 파싱은 UI 스레드 밖(`ExecutorService`); 인터페이스는 메인 스레드에서만(`runOnUiThread`).
4. **조용한 실패에 대한 방어.** assets, 네트워크, JSON에서 try/catch; 안전한 기본값; 오류를 표시하고 깨끗하게 닫는 `UncaughtExceptionHandler`.
5. **비밀은 저장소 밖에.** 서명 키는 환경이나 안전한 저장소로; `*.jks`, `*.keystore`, `.env`는 `.gitignore`에; 게시 전 스캔.
6. **공개 데이터와 내부 데이터 분리.** 공개 카탈로그는 저장소에; 대기열, 체크포인트, 개인 데이터는 로컬에서 생성되며 버전 관리되지 않습니다.
7. **부품에 따른 언어.** CLI, 서비스, 단일 파일 Windows 바이너리에는 Go; 가벼운 APK에는 Gradle 없는 순수 Java; 데이터 준비/검증에는 Python; 성능이 요구할 때만 Rust.

## 구조와 문서

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): 실제로 저지른 오류와 반복하지 않는 방법.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): 모든 앱을 전달하기 전 체크리스트.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): 수동 빌드 경로 aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): Go, GitHub Release, 서명을 이용한 Windows 경로.

## 사용 방법

1. 빌드하기 전에 원칙과 오류 문서를 읽으세요: 이미 치른 대가이지 이론이 아닙니다.
2. 부품에 따라 경로를 선택하세요: Gradle 없는 Android(`docs/android-sin-gradle.md`) 또는 Go를 이용한 Windows(`docs/windows-go.md`).
3. 빌드하고, 에뮬레이터나 실제 기기에서 앱을 열고, 무엇이든 전달하기 전에 메인 화면을 살펴보세요.
4. 완전한 `docs/checklist-entrega-app.md` 목록과 검증 증거로 마무리하세요, 해시만이 아닙니다.

## 앱 저장소

- `biblioteca-lucas-mateo`: 도서 카탈로그 + 대기열, Android, v2.3 작동 중.
- `gembridge-companion-go`: Go MCP companion, Release로 Windows 바이너리.

## 상태와 개인정보

2026-12-13부터 유효한 방법. 개인 데이터, 키, 토큰 없음. 작성자: Lucas Mateo Tabares Franco. MIT 라이선스.

<!-- donaciones-lucas-mateo -->
## 이 프로젝트 후원하기

이 프로젝트는 라이선스에 따라 무료 오픈 소스이며 앞으로도 그럴 것입니다. 유용하다고 느끼고 Lucas Mateo Tabares Franco의 작업을 후원하고 싶다면 자발적으로 기부할 수 있습니다. 기부는 사용 요건이 아니며, 기능이나 지원을 구매하지 않고, 라이선스를 변경하지 않습니다.

- **Binance Pay ID (Binance UID):** `73300140`

<details>
<summary>암호화폐 기부</summary>

- **USDT (BEP20 / BNB Smart Chain 네트워크):** `0x21a82b85832c9bd69f09481ade36322aff25d125`
- **BTC (Bitcoin 네트워크):** `16QGQmpUQBnkSLtwcQQk8oYvLP9Er6EJQT`
- **TRX (Tron / TRC20 네트워크; 최소 입금 >0.99 TRX):** `TT3zts896npdPcZgv8wTtJRQV7TJzSxaxv`

각 자산에 표시된 네트워크만 사용하세요. 다른 네트워크로 보내면 자금을 잃을 수 있습니다.
</details>
