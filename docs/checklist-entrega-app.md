# Checklist de entrega de una app

## Antes de compilar
- [ ] Datos publicos e internos separados; nada privado en assets del repo.
- [ ] Claves por entorno; `.gitignore` cubre keystores y `.env`.
- [ ] `versionCode` mayor que el de la version instalada.

## Compilacion
- [ ] JSON de assets validado.
- [ ] Sin red/disco/parseo grande en hilo UI.
- [ ] try/catch en assets, red (timeouts) y JSON; fallback local.
- [ ] Pantalla de error con stacktrace; nunca cierre silencioso.

## Verificacion del paquete
- [ ] `apksigner verify` v2+v3, 1 firmante esperado.
- [ ] `zipalign -c` OK; `aapt2 dump badging` paquete/version/permisos correctos.
- [ ] `classes.dex` presente; iconos en densidades necesarias.
- [ ] sha256 registrado.

## Prueba real (obligatoria)
- [ ] Abrir en emulador o celular; recorrer cada pestana/pantalla.
- [ ] Lista con datos reales: primera/ultima fila, busqueda, sin resultados.
- [ ] Sin conexion y con conexion.
- [ ] Actualizar encima de la version anterior (misma firma).

## Publicacion
- [ ] Escaneo de secretos y datos privados en todo el arbol.
- [ ] README completo: que hace, estado, estructura, como compilar, privacidad.
- [ ] Entrega por Release/enlace directo si el correo bloquea ejecutables.
