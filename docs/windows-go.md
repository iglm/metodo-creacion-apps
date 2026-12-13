# Windows con Go

- Go compila binario unico Windows desde Linux: `GOOS=windows GOARCH=amd64 go build`.
- Entrega por Release de GitHub: Gmail bloquea ZIP con ejecutables.
- Cuenta de desarrollador Windows aprobada: firmar/publicar reduce bloqueos SmartScreen.
- Companion Go registrado como MCP local en GemBridge (`MCP Hub -> Add manually -> Paste JSON`); el control de archivos/terminal del PC lo da GemBridge principal local, no el companion solo.
- Futuros tags `v*` pueden publicar solos con GitHub Actions (vet + tests + build + Release).
