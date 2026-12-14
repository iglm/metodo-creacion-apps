# Metodo de creacion de apps - Lucas Mateo Tabares Franco

Metodo practico y disciplinado para crear aplicaciones Android y Windows en la casa, aprendido a golpes con Biblioteca Lucas (2026-12-13). La idea: compilar rapido sin entregar apps que no abren.

## Principios

1. **Ejecutar antes de entregar.** Compilar, firmar y verificar hashes no prueba que la app abra. Toda entrega se abre al menos una vez en emulador o aparato real y se recorre la pantalla principal.
2. **Reproducir antes de arreglar.** Sin stacktrace o reproduccion, cada arreglo es adivinanza. Pantalla de error con detalle tecnico desde la primera version.
3. **Hilos separados.** Red, disco y parseo grande fuera del hilo UI (`ExecutorService`); interfaz solo en el hilo principal (`runOnUiThread`).
4. **Defensa contra fallos silenciosos.** try/catch en assets, red y JSON; valores por defecto seguros; `UncaughtExceptionHandler` que muestra el error y cierra limpio.
5. **Secretos fuera del repo.** Claves de firma por entorno o almacen seguro; `*.jks`, `*.keystore`, `.env` en `.gitignore`; escaneo antes de publicar.
6. **Dato publico separado del interno.** Catalogos publicos en el repo; colas, checkpoints y datos personales se generan localmente y no se versionan.
7. **Lenguaje segun la pieza.** Go para CLIs, servicios y binarios Windows de un solo archivo; Java puro sin Gradle para APK livianas; Python para preparar/validar datos; Rust solo si el rendimiento lo exige.

## Estructura y documentos

- [docs/errores-biblioteca-lucas.md](docs/errores-biblioteca-lucas.md): los errores reales cometidos y como no repetirlos.
- [docs/checklist-entrega-app.md](docs/checklist-entrega-app.md): lista de verificacion antes de entregar cualquier app.
- [docs/android-sin-gradle.md](docs/android-sin-gradle.md): ruta de compilacion manual aapt2/javac/d8/zipalign/apksigner.
- [docs/windows-go.md](docs/windows-go.md): ruta Windows con Go, Release de GitHub y firma.

## Cómo se usa

1. Antes de construir, lee los principios y el documento de errores:
   son los golpes ya pagados, no teoría.
2. Elige la ruta según la pieza: Android sin Gradle
   (`docs/android-sin-gradle.md`) o Windows con Go (`docs/windows-go.md`).
3. Compila, abre la app en emulador o aparato real y recorre la
   pantalla principal antes de entregar nada.
4. Cierra con la lista de `docs/checklist-entrega-app.md` completa y
   evidencia de la verificación, no solo hashes.

## Repos de apps

- `biblioteca-lucas-mateo`: catalogo de libros + cola, Android, v2.3 funcionando.
- `gembridge-companion-go`: companion MCP en Go, binario Windows por Release.

## Estado y privacidad

Metodo vigente desde 2026-12-13. Sin datos personales, claves ni tokens. Autor: Lucas Mateo Tabares Franco. Licencia MIT.
